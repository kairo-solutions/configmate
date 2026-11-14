# Changelog

For a detailed list of changes, please refer to the [git commit history](https://github.com/kairo-solutions/configmate/commits/master).

## Recent Changes

- Added `StellarConfig` for network-matched Horizon and Soroban RPC endpoints
  on Testnet, Mainnet, and Futurenet
- Custom Stellar networks no longer inherit Testnet endpoints; each endpoint
  getter raises `StellarEndpointError` when its custom URL is missing
- Added a TypeScript helper for typed Stellar endpoint defaults and overrides
- Added a Stellar Python SDK integration example
- `Config.to_dict()` now returns an independent nested snapshot

## All Changes

See the [full commit history](https://github.com/kairo-solutions/configmate/commits/master) for all changes.