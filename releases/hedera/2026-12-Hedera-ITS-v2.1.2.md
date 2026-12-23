# Hedera ITS v2.1.2

|                | **Owner**                         |
| -------------- | --------------------------------- |
| **Created By** | @dolfje <kosver@commonprefix.com> |
| **Deployment** | TBD                               |

| **Network**          | **Deployment Status** | **Date** |
| -------------------- | --------------------- | -------- |
| **Devnet Amplifier** | NA                    | NA       |
| **Testnet**          | -                     | TBD      |
| **Mainnet**          | -                     | TBD      |

## Background

New native interchain tokens on Hedera get a `delegatableContractId` supply key instead of `contractId`
([interchain-token-service#3](https://github.com/commonprefix/interchain-token-service/pull/3)).

Since Hedera 0.79, a `ContractID` key is rejected when HTS is reached from delegated code, which is how the token
manager mints and burns. 0.79.4 exempts tokens with a number below 10961496. Newer tokens need the new key type.

Lock/unlock token managers no longer use a finite HTS allowance to release tokens; they send their own balance
([interchain-token-service#2](https://github.com/commonprefix/interchain-token-service/pull/2)).

Registering a lock/unlock token manager for a token that does not exist still reverts, now with `TokenDoesNotExist`.

`InterchainTokenDeployer`, `TokenManager` and `TokenHandler` change. ITS stores their addresses as immutables, so it
needs a new implementation too. The `TokenManager` change also applies to existing token managers after the upgrade.
The HTS library is not redeployed. Existing tokens keep their current supply key.

Previous release: [v2.1.1](./2025-09-Hedera-ITS-v2.1.1.md), commit `c6fda1781dfb0a00d9e74e420cca7beba9bbcda8`.

## Pre-requisites

- Check out [0d34b555ef70a6eb42379fd9d13e7177ae44d984](https://github.com/commonprefix/interchain-token-service/commit/0d34b555ef70a6eb42379fd9d13e7177ae44d984) of `commonprefix/interchain-token-service` and run `npx hardhat compile`. <!-- skip-check -->
- Link that checkout as described in `hedera/README.md`, then run `npm i` in this repo.

## Deployment (testnet first, then mainnet)

ITS is owned by `AxelarServiceGovernance`, so the upgrade goes through a governance proposal instead of
`deploy-its.js --upgrade`. The minimum timelock is 5 minutes on testnet and 3 days on mainnet.

1. Deploy the implementations. The new salt is required.

    ```bash
    ts-node evm/deploy-its.js -s "v2.1.2" -m create2 --reuseProxy
    ```

    This also deploys a new factory implementation. The factory code is unchanged, so do not upgrade the factory,
    and keep its old `implementation` in the config.

2. Before proposing, check that the new ITS implementation returns the new `interchainTokenDeployer()` and that
   gateway, gas service, factory, WHBAR, hub address and chain name match the current implementation.

3. Schedule the upgrade.

    ```bash
    ts-node evm/governance.js schedule upgrade <activationTime> \
      -c AxelarServiceGovernance --targetContractName InterchainTokenService --implementation <newImplementation>
    ```

    `schedule-operator` skips the timelock after the vote, but the ASG operator key must then execute.

4. After the vote, follow `evm/docs/amplifier-governance.md`: construct the proof, submit it to the Hedera gateway,
   then `governance.js submit schedule upgrade <commandId> <activationTime> ...` with the same arguments as step 3.

5. After the ETA: `ts-node evm/governance.js execute -c AxelarServiceGovernance --proposal <payload>`

6. Commit the new addresses and salt to `testnet.json` / `mainnet.json`.

## Checklist

The following checks should be performed after the rollout.

- Run post-deployment checks.

```bash
ts-node evm/its.js checks -n $CHAIN -y
```

- Verify the token manager proxy contract once an ITS token is deployed on `<ChainName>` and then mark it as a proxy.

> Note: before transferring any tokens to an account on Hedera, that account must be associated with the token. Use the `associate-token.js` script to associate the token with the account, see `hedera/README.md` for more details. Use `gas-value` in in tinybars (8 decimals). 

- EVM Checklist

```bash
# Fund user with some WHBAR
ts-node hedera/fund-whbar.js [user-address] --amount 100 -n $CHAIN

# Approve factory to spend WHBAR
ts-node hedera/approve-factory-whbar.js -n $CHAIN

# Create a token on Hedera
ts-node evm/interchainTokenFactory.js deploy-interchain-token --name [name] --symbol [symbol] --decimals [decimals] --initialSupply [initial_supply] --minter [minter] --salt [some salt] -n $CHAIN 


# Record the newly created token id and address from the output.

# Associate with the token address
ts-node hedera/associate-token.js [token-address]

# Mint some tokens via the TokenManager
ts-node evm/its.js mint-token [token-id] [to] [amount]

# Record Token Manger Address

# Deploy token to a remote chain
ts-node evm/interchainTokenFactory.js deploy-remote-interchain-token [destination_chain] --salt [same salt as above] -n $CHAIN -y


# Approve token manager to spend tokens
ts-node evm/its.js approve [token-id] [spender] [amount] 

# Transfer token to remote chain
ts-node evm/its.js interchain-transfer --destinationChain [destination-chain] --tokenId [token-id] --destinationAddress [recipient] --amount 1 --gasValue [gas-value]

# Transfer token back from remote chain
ts-node evm/its.js interchain-transfer --destinationChain $CHAIN --tokenId [token-id] --destinationAddress [destination-address] --amount 1 --gasValue [gas-value] -n [destination-chain]
```

Additionally, to test the patch itself:

```bash
ts-node evm/interchainTokenFactory.js register-canonical-interchain-token [token_address] --chainNames $CHAIN
```

To find an appropriate token address, go to [HashScan](https://hashscan.io/), either testnet or mainnet, and look for a fungible token created with the `max supply` field set to a finite value (e.g. `1000000`).

On testnet, also do this with a finite `max supply` token of your own: register it, deploy it to a remote chain, then send
its full supply there and back, twice. Before this release the second return transfer failed.

Also check:

- `implementation()` and `interchainTokenDeployer()` on the ITS proxy return the new addresses.
- The supply key of the newly created token is a delegatable contract id.
- A token created before the upgrade (e.g. QNT on mainnet) can be sent to a remote chain and back.
- A lock/unlock token registered before the upgrade (e.g. AXEH on mainnet) can be sent to a remote chain and back.
