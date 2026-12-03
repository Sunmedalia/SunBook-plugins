# SunBook Plugins

Official GitHub-hosted plugin catalog and installation packages for [SunBook](https://github.com/Sunmedalia/SunBook).

In SunBook, open **Plugins → Store…**, or **F1 → Plugins: Browse Store…**. Select a plugin, inspect its details, then install. Downloads are checked against the SHA-256 catalog and remain disabled until you review and enable them.

| Plugin | Version | Runtime |
| --- | --- | --- |
| AI Explain | 1.3.2 | Python 3.9+ |
| Markdown Tools | 1.2.4 | Python 3.9+ |
| Send to Terminal | 1.1.0 | Python 3.9+ |
| System Monitor | 1.0.0 | Python 3.9+ |
| Text Tools | 1.0.4 | Python 3.9+ |

Catalog: [index.json](index.json). Every ZIP in [packages/](packages/) contains complete source, plugin.json, README and Python SDK. The catalog is the trust source; checksums are not publisher signatures.

Development sources and packaging script live in the main SunBook repository (`examples/`, `scripts/package_plugins.py`). Increment the plugin version before publishing changes; retain older package versions. Publish the new ZIP and updated catalog in the same commit.
