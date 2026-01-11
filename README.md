# Flowgate APT Repository

Debian/Ubuntu package repository for Flowgate and related packages.

## Packages

- **flowgate** - Network Flow Controller (DNS & Proxy Manager)
- **flowgate-web** - Web UI for Flowgate
- **blocky** - Fast and lightweight DNS proxy as ad-blocker
- **adguardhome** - Network-wide ads & trackers blocking DNS server

## Installation

### Add repository

```bash
# Add GPG key
curl -fsSL https://crims0n.github.io/flowgate-repo/key.gpg | sudo tee /usr/share/keyrings/flowgate.asc > /dev/null

# Add repository
echo "deb [signed-by=/usr/share/keyrings/flowgate.asc] https://crims0n.github.io/flowgate-repo stable main" | sudo tee /etc/apt/sources.list.d/flowgate.list

# Update and install
sudo apt update
sudo apt install flowgate
```

### Install with Blocky (default)

```bash
sudo apt install flowgate blocky
```

### Install with AdGuard Home

```bash
sudo apt install flowgate adguardhome
```

## Source packages

Source packages are available for rebuilding:

```bash
apt source flowgate
apt source blocky
apt source adguardhome
```

## License

See individual packages for their licenses.
