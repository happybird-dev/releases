# HappyBird Client Releases

Pre-compiled binaries for the [HappyBird](https://happybird.dev) AI Developer client.

## Quick Install

```sh
curl -fsSL https://happybird.dev/install.sh | sh
```

This installs the `happybird-client` binary to `~/.happybird/bin/`.

## Manual Download

Download the binary for your platform from the [latest release](https://github.com/happybird-dev/releases/releases/latest):

| Platform | Binary |
|----------|--------|
| Linux x86_64 | `happybird-client-linux-x86_64` |
| Linux ARM64 | `happybird-client-linux-aarch64` |
| macOS x86_64 | `happybird-client-darwin-x86_64` |
| macOS ARM64 (Apple Silicon) | `happybird-client-darwin-aarch64` |

```sh
# Example: download and install manually
curl -fsSL https://github.com/happybird-dev/releases/releases/latest/download/happybird-client-darwin-aarch64 \
  -o ~/.happybird/bin/happybird-client
chmod +x ~/.happybird/bin/happybird-client
```

Each binary has a corresponding `.sha256` checksum file for verification.

## Setup

1. Get a machine key from the [HappyBird dashboard](https://happybird.dev) under **AI Developers**
2. Configure your key:
   ```sh
   echo 'MACHINE_KEY=<your-key>' > ~/.happybird/.env
   ```
3. Install as a background service:
   ```sh
   happybird-client service install
   ```
   Or run directly:
   ```sh
   happybird-client
   ```

## Service Management

```sh
happybird-client service install    # Install and start as a system service
happybird-client service status     # Check service status
happybird-client service uninstall  # Remove the system service
```

Supports systemd (Linux) and launchd (macOS).

## Auto-Updates

The client checks for updates hourly and applies them automatically when no jobs are running. The service manager restarts the client after an update.

## Docker

For containerized deployments, use the Docker image instead:

```sh
docker run -d \
  --name happybird-client \
  --memory=1g \
  -e MACHINE_KEY="<your-key>" \
  ghcr.io/happybird-dev/client:latest
```

## Links

- [HappyBird Dashboard](https://happybird.dev)
- [Documentation](https://happybird.dev/docs)
