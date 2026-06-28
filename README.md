# oracle-brownie-kit

A Python Brownie project for developing and testing decentralized oracle smart contracts on Ethereum. Includes implementations for on-chain price feeds, verifiable random number generation (VRF), and external API data requests via oracle network integration.

## Prerequisites

The following must be installed before getting started:

- Python 3.8 or higher
- Node.js and npm
- Brownie (Python Ethereum development framework)
- ganache-cli

## Installation

Install Brownie:

```bash
pip install eth-brownie
```

Install ganache-cli:

```bash
npm install -g ganache-cli
```

Clone the repository and enter the project directory:

```bash
git clone <repository-url>
cd oracle-brownie-kit
```

To deploy to testnets, set the following environment variables:

- `WEB3_INFURA_PROJECT_ID` - RPC provider project ID required by Brownie for testnet access
- `PRIVATE_KEY` - wallet private key for signing transactions

## Price Feeds

Deploy and read an ETH/USD price feed on Kovan testnet:

```bash
brownie run scripts/price_feed_scripts/deploy_price_consumer_v3.py --network kovan
brownie run scripts/price_feed_scripts/read_price_feed.py --network kovan
```

To test with a mainnet fork in a local environment:

```bash
brownie console --network mainnet-fork
>>> price_feed = PriceFeed.deploy('0x5d62e9518bc50aa17060b8281f876b5216d8c00f', {'from': accounts[0]})
>>> latest_price = price_feed.getLatestPrice()
>>> latest_price
```

## Verifiable Random Function (VRF)

Deploy a VRF consumer and request an on-chain random number:

```bash
brownie run scripts/vrf_scripts/deploy_vrf.py --network kovan
brownie run scripts/vrf_scripts/fund_vrf.py --network kovan
brownie run scripts/vrf_scripts/request_randomness.py --network kovan
brownie run scripts/vrf_scripts/read_random_number.py --network kovan
```

## API Consumer

Deploy a contract that fetches external API data via an oracle:

```bash
brownie run scripts/chainlink_api_scripts/deploy_api_consumer.py --network kovan
brownie run scripts/chainlink_api_scripts/fund_chainlink_api.py --network kovan
brownie run scripts/chainlink_api_scripts/request_api.py --network kovan
brownie run scripts/chainlink_api_scripts/read_data.py --network kovan
```

## Testing

Run the full test suite against the local development network:

```bash
brownie test
```

Run tests against a mainnet fork:

```bash
brownie test --network mainnet-fork
```

Run tests on a testnet (Kovan or Rinkeby are supported):

```bash
brownie test --network kovan
```

Tests use mock contracts for local development and connect to live oracle infrastructure when running on testnets. The `tests/test_unnecessary` directory contains in-depth tests for oracle contract internals.

## Adding Networks

For any EVM-compatible chain, register a new network:

```bash
brownie networks add Ethereum custom-chain host=http://your-rpc-endpoint chainid=<chain-id>
```

For a forked development environment:

```bash
brownie networks add development custom-fork cmd=ganache-cli host=http://127.0.0.1 fork=http://your-rpc-endpoint accounts=10 mnemonic=brownie port=8545
```

## License

This project is licensed under the MIT license.
