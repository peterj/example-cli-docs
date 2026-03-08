# Troubleshooting

## Common issues

### "Unknown command" error

```
Unknown command: depoly
Run 'cloudctl --help' for usage.
```

**Cause:** Typo in the command name.

**Fix:** Check the spelling and run `cloudctl --help` to see available commands.

---

### Deploy times out

```
Error: Deployment timed out after 300 seconds
```

**Cause:** The deployment is taking longer than the configured timeout.

**Fix:** Increase the timeout:

```bash
cloudctl config set deploy.timeout 600
```

---

### "Invalid environment" error

```
Invalid environment: prod
Valid environments: staging, production, dev
```

**Cause:** The environment name must be one of the supported values.

**Fix:** Use the full environment name: `dev`, `staging`, or `production`.

---

### Configuration file not found

```
Error: cloudctl.yaml not found. Run 'cloudctl init' first.
```

**Cause:** You're running a command outside of an initialized project directory.

**Fix:** Either `cd` into your project directory or run `cloudctl init` to create a new project.

---

## Getting help

- Run `cloudctl --help` for general usage
- Run `cloudctl <command> --help` for command-specific help
- File an issue at [github.com/peterj/example-cli/issues](https://github.com/peterj/example-cli/issues)
