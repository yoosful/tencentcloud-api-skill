# Installing TCCLI

**Prerequisite**: Python 2.7+ and pip installed. TCCLI depends on the TencentCloudApi Python SDK; dependencies are handled automatically during installation.

**Installation options**:

```sh
# Option 1: pip (recommended, works on Windows / macOS / Linux)
pip install tccli

# If upgrading from a version below 3.0.252.3, uninstall first, then reinstall:
# pip uninstall tccli jmespath && pip install tccli

# Option 2: macOS Homebrew
brew tap tencentcloud/tccli
brew install tccli
# Upgrade: brew upgrade tccli

# Option 3: from source
# git clone https://github.com/TencentCloud/tencentcloud-cli.git && cd tencentcloud-cli && python setup.py install
```

Verify the installation:

```sh
tccli --version
```
