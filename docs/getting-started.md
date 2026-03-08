# Getting Started

## Installation

Install cloudctl globally via npm:

```bash
npm install -g cloudctl
```

Or use it directly with npx:

```bash
npx cloudctl <command>
```

## Quick start

1. **Initialize a project:**

   ```bash
   cloudctl init my-app
   ```

   This creates a `cloudctl.yaml` configuration file and a `.cloudctl/` directory in your project root.

2. **Configure your deployment:**

   ```bash
   cloudctl config set region us-west-2
   cloudctl config set instance.count 2
   ```

3. **Deploy to staging:**

   ```bash
   cloudctl deploy staging
   ```

4. **Check status:**

   ```bash
   cloudctl status
   ```

## Requirements

- Node.js 18 or later
- An active cloud account (see [Configuration](./configuration.md) for setup)
