<div class="docs-detail" markdown>

<div class="docs-detail__main" markdown>

<p class="docs-breadcrumb">PYTHON / CONFIGURATION / CONFIGMATE</p>

# ConfigMate

<p class="docs-byline">Maintained by <strong>Kairo Solutions</strong> <span aria-hidden="true">·</span> MIT licensed</p>

<p class="docs-tagline">Configuration that fits your Python application.</p>

<p class="docs-summary">Load settings from environment variables or files, work with nested keys, and validate values with a small Python API. Stellar applications can use <code>StellarConfig</code> to keep Horizon and Soroban RPC endpoints aligned with the selected network.</p>

[Read the configuration guide](configuration/usage.md){ .md-button .md-button--primary }
[Browse the API](api/config.md){ .md-button }

<div class="docs-facts">
<span>Python 3.7+</span>
<span>No required runtime dependencies</span>
<span>MIT license</span>
</div>

</div>

<aside class="docs-install-card" markdown>

**GET STARTED**

## Install ConfigMate

```bash
pip install kairo-configmate
```

The package uses the `kairo-configmate` name on PyPI.

[Open the setup guide](configuration/usage.md){ .md-button .md-button--primary }

</aside>
</div>

<div class="docs-quickstart" markdown>

<div class="docs-quickstart__intro" markdown>

**QUICK START**

## A small API. Predictable settings.

Set typed defaults, load environment overrides, then access values by key.

</div>

<div class="docs-quickstart__code" markdown>

```python
from configmate import Config

config = Config()
config.set_default("debug", False, bool)
config.load_from_env(prefix="APP_")

if config.get("debug"):
    print("Debug mode is enabled")
```

</div>
</div>

## A practical configuration toolkit

<div class="docs-capabilities" markdown>

<div markdown>

### Multiple sources

Load values from environment variables and JSON files. YAML support is
available as an optional extra.

</div>

<div markdown>

### Nested settings

Use dot notation such as `database.host` in your code and double underscores
such as `APP_DATABASE__HOST` in the environment.

</div>

<div markdown>

### Validation built in

Declare required keys, type hints, and custom validators, then collect
configuration errors with `validate_all()`.

</div>

</div>

## Find your next step

<div class="docs-paths" markdown>

<div markdown>

### Guides

Set up configuration from files or environment variables. Stellar Python
applications can use `StellarConfig` to select network-matched Horizon and
Soroban RPC defaults, or to supply explicit endpoint URLs for custom networks.

[Configuration guide](configuration/usage.md) ·
[Stellar configuration](configuration/stellar.md)

</div>

<div markdown>

### Reference and examples

Explore the public API and copy working examples into your project.

[API reference](api/config.md) ·
[Basic example](examples/basic.md) ·
[Stellar example](examples/stellar.md)

</div>

</div>

## Package options

The PyPI name `configmate` belongs to another project, so install this project
as `kairo-configmate`. For development from a source checkout, run
`pip install .`.

For YAML configuration files, install the optional extra:

```bash
pip install "kairo-configmate[yaml]"
```

Contributions are welcome; see the
[contributor guide](about/contributing.md).
