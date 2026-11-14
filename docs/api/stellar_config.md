# `StellarConfig`

`StellarConfig` extends `Config` with a network name and Horizon and Soroban
RPC endpoint settings for Stellar applications. It configures values only; it
does not make network requests or replace the Stellar SDK.

## API Reference

For the full API, see the [source code](https://github.com/kairo-solutions/configmate/blob/master/configmate/stellar.py).

## Defaults and environment

The default network is `testnet`. The built-in endpoint pairs are:

| Network | Horizon | Soroban RPC |
| --- | --- | --- |
| `testnet` | `https://horizon-testnet.stellar.org` | `https://soroban-testnet.stellar.org` |
| `mainnet` | `https://horizon.stellar.org` | `https://soroban-rpc.stellar.org` |
| `futurenet` | `https://horizon-futurenet.stellar.org` | `https://rpc-futurenet.stellar.org` |

`load_from_env()` reads `STELLAR_NETWORK`, `STELLAR_HORIZON_URL`, and
`STELLAR_SOROBAN_RPC_URL` by default. Endpoint overrides are independent and
remain in effect if the network changes. Custom network names are accepted,
but have no built-in endpoints; provide both endpoint URLs for a custom
network.

## Methods

### `__init__()`

Initialize with Testnet defaults for the network, Horizon, and Soroban RPC.

### `load_from_env(prefix='STELLAR_', lowercase_keys=True, separator='__')`

Load configuration from environment variables with a Stellar prefix.

### `get_horizon_url()`

Get the configured Horizon URL.

Returns the Horizon URL from configuration, or its built-in default.

### `get_soroban_rpc_url()`

Get the configured Soroban RPC URL.

Returns the Soroban RPC URL from configuration, or its built-in default.

### `is_known_network()`

Check if the current network is one of the built-in networks (Testnet,
Mainnet, or Futurenet).

Returns True if the network is known, False otherwise.

## Example

```python
from configmate import StellarConfig

# Create a Stellar configuration instance
stellar_config = StellarConfig()

# Load from environment variables with STELLAR_ prefix
# e.g., STELLAR_NETWORK=mainnet STELLAR_HORIZON_URL=https://custom.horizon.example
stellar_config.load_from_env()

# Get both endpoints for the current network
horizon_url = stellar_config.get_horizon_url()
soroban_rpc_url = stellar_config.get_soroban_rpc_url()

# Check if using a known network
if stellar_config.is_known_network():
    print(f"Using known network: {stellar_config.get('stellar.network')}")
else:
    print(f"Using custom network: {stellar_config.get('stellar.network')}")

# Access other configuration values as usual
network = stellar_config.get('stellar.network')
```