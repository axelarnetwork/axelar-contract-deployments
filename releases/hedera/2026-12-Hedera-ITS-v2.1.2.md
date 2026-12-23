# Hedera ITS v2.1.2

|                | **Owner**                         |
| -------------- | --------------------------------- |
| **Created By** | @dolfje <kosver@commonprefix.com> |
| **Deployment** | TBD                               |

| **Network**          | **Deployment Status** | **Date**   |
| -------------------- | --------------------- | ---------- |
| **Devnet Amplifier** | NA                    | NA         |
| **Testnet**          | Deployed              | 2026-12-23 |
| **Mainnet**          | -                     | TBD        |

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
- Fund the wallets. Any wallet can deploy: it gets no rights and the ITS address doesn't change.

| Network     | Deployer (`PRIVATE_KEY`)                     | Governance proposer (`MNEMONIC`)                | Expedited deposit |
| ----------- | -------------------------------------------- | ----------------------------------------------- | ----------------- |
| **Testnet** | `0xBF6d81aDCfCa1D7Bea60E23C1da5483F84E4A668` | `axelar1wz8vvty9g56g43yrzgapv6ue5gsm4ggrxvhww3` | 3,000 AXL         |
| **Mainnet** | TBD                                          | `axelar1ykl3n6xjh00nyynknr4yzxvhtwwkd5vhcwrxye` | 400,000 AXL       |

Set up `.env` as described in `hedera/README.md`, plus `MNEMONIC`, `ENV=<testnet|mainnet>` and `CHAINS=hedera`.

## Deployment (testnet first, then mainnet)

ITS is owned by `AxelarServiceGovernance`, so the upgrade goes through a governance proposal instead of
`deploy-its.js --upgrade`. The minimum timelock is 5 minutes on testnet and 3 days on mainnet.

1. Deploy the implementations. The new salt is required.

    ```bash
    ts-node evm/deploy-its.js -s "v2.1.2" -m create2 --reuseProxy
    ```

    This also deploys a new factory implementation. The factory code is unchanged, so do not upgrade the factory,
    and restore its old entry in the config.

2. Before proposing, check that the new ITS implementation returns the new `interchainTokenDeployer()`, `tokenManager()`
   and `tokenHandler()`, and that gateway, gas service, factory, WHBAR, hub address and chain name match the current
   implementation.

3. Schedule the upgrade. The activation time is in UTC and has to leave room for the vote and the timelock.

    ```bash
    ts-node evm/governance.js schedule upgrade <activationTime> \
      -c AxelarServiceGovernance --targetContractName InterchainTokenService --implementation <newImplementation> \
      --title "Upgrade Hedera ITS to v2.1.2"
    ```

    Check that the governance target is the ITS proxy, and save the governance calldata for step 6.

4. Vote. An expedited proposal is open for 5 minutes on testnet and 1 day on mainnet, so have the validators ready
   before submitting it.

    ```bash
    axelard tx gov vote <proposalId> yes --from validator
    ```

5. Relay the proposal by hand once it has passed. `governance.js relay` does not support Hedera.

    - Find the message id in the `wasm-contract_called` event of the block that executed the proposal.
    - Construct the proof on the Hedera `MultisigProver`, with `axelard` (`evm/docs/amplifier-governance.md`) or with
      the script in `evm/docs/amplifier-its-trusted-chains.md`.
    - Submit the proof and take the `commandId` from the `MessageApproved` event. Then schedule the upgrade, with the
      same arguments as in step 3.

    ```bash
    ts-node evm/gateway.js --action submitProof --multisigSessionId <multisigSessionId>

    ts-node evm/governance.js submit schedule upgrade <commandId> <activationTime> \
      -c AxelarServiceGovernance --targetContractName InterchainTokenService --implementation <newImplementation>
    ```

6. Execute the upgrade after the activation time. Anyone can do this.

    ```bash
    ts-node evm/governance.js execute -c AxelarServiceGovernance --target <InterchainTokenService> --calldata <calldata>
    ```

7. Commit the new addresses and salt to `testnet.json` / `mainnet.json`.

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

# Create a token on Hedera. The initial supply must be 0
ts-node evm/interchainTokenFactory.js deploy-interchain-token --name [name] --symbol [symbol] --decimals [decimals] --initialSupply [initial_supply] --minter [minter] --salt [some salt] -n $CHAIN 


# Record the newly created token id and address from the output.

# Associate with the token address
ts-node hedera/associate-token.js [token-address]

# Mint some tokens via the TokenManager
ts-node evm/its.js mint-token [token-id] [to] [amount]

# Record Token Manger Address

# Deploy token to a remote chain
ts-node evm/interchainTokenFactory.js deploy-remote-interchain-token [destination_chain] --salt [same salt as above] -n $CHAIN -y


# Approve token manager to spend tokens. For a lock/unlock token, approve InterchainTokenService instead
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
