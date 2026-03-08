# Router Control — Ark Node Module

> Network control center — manage DNS, firewall, port forwarding, and device discovery

**Icon:** 🌐  
**Version:** 1.0.0  
**Author:** ArkNodeOS

## Installation

Install via the Ark Node dashboard or CLI:

```bash
ark install router
```

Or from the registry directly:

```bash
ark install https://github.com/ArkNodeOS/module-router
```

## What it does

Network control center — manage DNS, firewall, port forwarding, and device discovery.

This module integrates with the Ark Node platform to provide a self-hosted `router` service on your personal server.

## Permissions Required

```json
["network", "system"]
```

## API Routes

See `src/index.ts` for all available routes. All routes are served under `/modules/router/`.

## Development

```bash
# Clone ark-node-core for local dev
git clone https://github.com/ArkNodeOS/ark-node-core
cd ark-node-core
npm install

# Run tests for this module
node --experimental-strip-types --test tests/apps/router.test.ts
```

## Contributing

Open issues or PRs at [ArkNodeOS/module-router](https://github.com/ArkNodeOS/module-router).  
For platform issues, visit [ArkNodeOS/ark-node-core](https://github.com/ArkNodeOS/ark-node-core).

## License

MIT © ArkNodeOS
