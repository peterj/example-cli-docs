# Configuration

## Configuration file

When you run `cloudctl init`, a `cloudctl.yaml` file is created in your project root. This file contains all project-level settings.

**Example `cloudctl.yaml`:**

```yaml
project: my-app
version: 1

deployment:
  region: us-east-1
  instance_type: t3.medium
  instance_count: 3
  timeout: 300

logging:
  level: info
```

## Configuration keys

All settings can be viewed and modified using the `cloudctl config` command.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `region` | string | `us-east-1` | AWS region for deployments |
| `instance.type` | string | `t3.medium` | EC2 instance type |
| `instance.count` | number | `3` | Number of running instances |
| `log.level` | string | `info` | Logging verbosity |
| `deploy.timeout` | number | `300` | Timeout in seconds before a deploy is considered failed |

## Environments

cloudctl supports three deployment environments:

### `dev`

- Used for local development and testing
- Single instance by default
- Verbose logging enabled

### `staging`

- Pre-production environment
- Mirrors production configuration
- Default target for `cloudctl deploy`

### `production`

- Live user-facing environment
- Requires explicit `cloudctl deploy production`
- Recommended: use `instance.count` of 3 or more

## Precedence

Configuration values are resolved in this order (highest to lowest priority):

1. Command-line flags (e.g. `--region us-west-2`)
2. Environment variables (e.g. `CLOUDCTL_REGION=us-west-2`)
3. Project `cloudctl.yaml`
4. Default values
