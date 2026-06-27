# AI of the Poor

Cost-effectively consume the AIs with the automation.

## Development

### Prerequisites

- [mise](https://mise.jdx.dev)
- [Podman](https://podman.io)

### Run local server

First, start Podman daemon.

Then run the following commands:

```sh
cd /path/to/ai-of-poor
cp ./.env.example ./.env
mise install
mise claude # Runs the Docker container with Claude CLI
```

## License & Credits

Licensed under the [Apache License 2.0](./LICENSE.txt).
