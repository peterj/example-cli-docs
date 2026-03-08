# Commands

## `cloudctl init`

Initialize a new project in the current directory.

```bash
cloudctl init [project-name]
```

**Arguments:**

| Argument | Default | Description |
|----------|---------|-------------|
| `project-name` | `my-project` | Name for the new project |

**What it does:**

- Creates a `cloudctl.yaml` configuration file with default settings
- Creates a `.cloudctl/` directory for local state

**Example:**

```bash
cloudctl init my-api
```

---

## `cloudctl deploy`

Deploy the current project to a target environment.

```bash
cloudctl deploy [environment]
```

**Arguments:**

| Argument | Default | Description |
|----------|---------|-------------|
| `environment` | `staging` | Target environment |

**Valid environments:**

- `dev` — Development environment
- `staging` — Staging environment (default)
- `production` — Production environment

**Example:**

```bash
cloudctl deploy production
```

---

## `cloudctl status`

Show the current deployment status.

```bash
cloudctl status
```

Displays:

- Project name
- Current environment
- Deployment status (running, stopped, deploying)
- Deployed version
- Uptime
- Instance health

---

## `cloudctl config`

Manage project configuration.

### `cloudctl config list`

List all configuration values.

```bash
cloudctl config list
```

### `cloudctl config get`

Get a specific configuration value.

```bash
cloudctl config get <key>
```

### `cloudctl config set`

Set a configuration value.

```bash
cloudctl config set <key> <value>
```

**Available configuration keys:**

| Key | Default | Description |
|-----|---------|-------------|
| `region` | `us-east-1` | Deployment region |
| `instance.type` | `t3.medium` | Instance type |
| `instance.count` | `3` | Number of instances |
| `log.level` | `info` | Log verbosity (debug, info, warn, error) |
| `deploy.timeout` | `300` | Deployment timeout in seconds |

---

## `cloudctl logs`

View deployment logs.

```bash
cloudctl logs [environment]
```

**Arguments:**

| Argument | Default | Description |
|----------|---------|-------------|
| `environment` | `staging` | Environment to fetch logs from |

**Example:**

```bash
cloudctl logs production
```

---

## `cloudctl test`

Run tests for the current project.

```bash
cloudctl test
```

---

## Global Options

These options are available for all commands:

| Option | Description |
|--------|-------------|
| `--help` | Show help information |
| `--version` | Show cloudctl version |
