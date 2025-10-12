# CLI Reference

License: CC-BY-4.0

Cocina provides a comprehensive command-line interface for project initialization and job execution. The CLI is designed to be intuitive while providing powerful features for configuration management and job orchestration.

## Installation and Setup

The CLI is available through Pixi after installing Cocina:

```bash
# Install Cocina and initialize
pixi run cocina --help
```

## Command Overview

Cocina CLI has two main commands:

- `cocina init` - Initialize a new project with Cocina
- `cocina job` - Execute jobs with configuration management

## cocina init

Initialize a new project with Cocina configuration.

### Usage

```bash
pixi run cocina init [OPTIONS]
```

### Options

| Option | Short | Type | Description | Default |
|--------|-------|------|-------------|---------|
| `--log_dir` | `-l` | TEXT | Directory for log files (relative to project root) | `null` |
| `--package` | `-p` | TEXT | Main package name containing constants.py | `null` |
| `--force` | `-f` | FLAG | Overwrite existing .cocina file | `false` |
| `--help` | | FLAG | Show help message and exit | |

### Examples

```bash
# Basic initialization
pixi run cocina init

# Initialize with logging directory
pixi run cocina init --log_dir logs

# Initialize with package name
pixi run cocina init --package myproject

# Full initialization
pixi run cocina init --log_dir logs --package myproject

# Force overwrite existing configuration
pixi run cocina init --log_dir logs --package myproject --force
```

### Generated .cocina File

The `init` command creates a `.cocina` file in your project root:

```yaml
# .cocina
log_dir: "logs"                    # If --log_dir specified
constants_package_name: "myproject" # If --package specified
config_dir: "config"
config_filename: "config.yaml"
args_dir: "args"
env_var: "ENVIRONMENT"
```

### Post-Initialization Setup

After running `cocina init`, you should create the basic directory structure:

```bash
mkdir -p config/args
mkdir -p jobs
mkdir -p myproject  # Your package directory

# Create basic configuration files
touch config/config.yaml
touch config/dev.yaml
touch config/prod.yaml
```

## cocina job

Execute jobs with sophisticated configuration management.

### Usage

```bash
pixi run cocina job [OPTIONS] [JOBS]...
```

### Arguments

| Argument | Type | Description |
|----------|------|-------------|
| `JOBS` | TEXT... | One or more job names to execute in sequence |

### Options

| Option | Short | Type | Description | Default |
|--------|-------|------|-------------|---------|
| `--env` | `-e` | TEXT | Environment configuration to use | `default` |
| `--verbose` | `-v` | FLAG | Enable verbose output | `false` |
| `--dry_run` | | FLAG | Validate configuration without executing | `false` |
| `--help` | | FLAG | Show help message and exit | |

### Examples

#### Basic Job Execution

```bash
# Run a single job
pixi run cocina job data_import

# Run multiple jobs in sequence
pixi run cocina job extract transform load

# Run grouped jobs
pixi run cocina job etl.extract etl.transform etl.load
```

#### Environment Management

```bash
# Run with development environment
pixi run cocina job data_import --env dev

# Run with production environment
pixi run cocina job data_import --env prod

# Set environment variable (alternative method)
export ENVIRONMENT=prod
pixi run cocina job data_import
```

#### Validation and Debugging

```bash
# Dry run - validate without executing
pixi run cocina job data_import --dry_run

# Verbose output for debugging
pixi run cocina job data_import --verbose

# Combine options
pixi run cocina job data_import --env dev --verbose --dry_run
```

#### Complex Workflows

```bash
# Data pipeline with error handling
pixi run cocina job validate_input extract transform validate_output load

# Machine learning workflow
pixi run cocina job ml.prepare_data ml.train_model ml.evaluate ml.deploy

# Maintenance tasks
pixi run cocina job maintenance.backup maintenance.cleanup maintenance.optimize
```

## Environment Variable Configuration

The CLI respects several environment variables:

### ENVIRONMENT

Controls which environment configuration to load:

```bash
# Set environment for session
export ENVIRONMENT=prod
pixi run cocina job my_job

# One-time environment setting
ENVIRONMENT=dev pixi run cocina job my_job
```

### cocina_LOG_LEVEL

Controls CLI logging verbosity:

```bash
export cocina_LOG_LEVEL=DEBUG
pixi run cocina job my_job --verbose
```

### Custom Environment Variables

You can define custom environment variables in your `.cocina` file:

```yaml
# .cocina
env_var: "MYAPP_ENV"  # Use MYAPP_ENV instead of ENVIRONMENT
```

```bash
export MYAPP_ENV=staging
pixi run cocina job my_job
```

## Job Resolution

The CLI resolves job names to Python modules using these rules:

### Simple Jobs

```bash
pixi run cocina job data_import
# Resolves to: jobs.data_import
# Looks for: jobs/data_import.py
```

### Grouped Jobs

```bash
pixi run cocina job etl.extract
# Resolves to: jobs.etl.extract
# Looks for: jobs/etl/extract.py
```

### Nested Groups

```bash
pixi run cocina job data.etl.extract
# Resolves to: jobs.data.etl.extract
# Looks for: jobs/data/etl/extract.py
```

## Configuration Resolution

The CLI loads configuration in this order:

1. **Project configuration** (`.cocina` file)
2. **Main configuration** (`config/config.yaml`)
3. **Environment configuration** (`config/{env}.yaml`)
4. **Job configuration** (`config/args/{job}.yaml`)

### Configuration Override Examples

```bash
# Use specific environment
pixi run cocina job my_job --env production

# Environment variable override
ENVIRONMENT=staging pixi run cocina job my_job

# Job-specific environment configuration
# config/args/my_job.yaml can override global settings
```

## Output and Logging

### Standard Output

```bash
# Normal output
$ pixi run cocina job hello_world
[2024-10-03 10:37:15] Starting job: hello_world
[2024-10-03 10:37:15] Hello, World!
[2024-10-03 10:37:15] Job completed: hello_world

# Verbose output
$ pixi run cocina job hello_world --verbose
[2024-10-03 10:37:15] Loading configuration for job: hello_world
[2024-10-03 10:37:15] Environment: default
[2024-10-03 10:37:15] Configuration loaded from: config/args/hello_world.yaml
[2024-10-03 10:37:15] Starting job: hello_world
[2024-10-03 10:37:15] Hello, World!
[2024-10-03 10:37:15] Job completed: hello_world
[2024-10-03 10:37:15] Total execution time: 0.1s
```

### Log Files

When `log_dir` is configured, logs are automatically written to files:

```bash
# With log_dir: "logs" in .cocina
$ pixi run cocina job data_import
# Creates: logs/20241003_103715_data_import.log
```

### Dry Run Output

```bash
$ pixi run cocina job data_import --dry_run
[DRY RUN] Would execute job: data_import
[DRY RUN] Configuration loaded from: config/args/data_import.yaml
[DRY RUN] Environment: default
[DRY RUN] Job method: run(config_args, printer)
[DRY RUN] Configuration validation: PASSED
[DRY RUN] Job would execute successfully
```

## Error Handling

### Configuration Errors

```bash
$ pixi run cocina job nonexistent_job
Error: Job configuration not found: config/args/nonexistent_job.yaml

$ pixi run cocina job my_job --env nonexistent
Error: Environment configuration not found: config/nonexistent.yaml
```

### Job Execution Errors

```bash
$ pixi run cocina job failing_job
[2024-10-03 10:37:15] Starting job: failing_job
[2024-10-03 10:37:16] ERROR: Job failed with exception: ValueError("Invalid input")
[2024-10-03 10:37:16] Job failed: failing_job
Exit code: 1
```

### Validation Errors

```bash
$ pixi run cocina job invalid_config --dry_run
[DRY RUN] Configuration validation: FAILED
Error: Required configuration key missing: database.host
```

## Advanced Usage

### Custom Configuration Directories

Override default configuration paths using environment variables:

```bash
export cocina_CONFIG_DIR=/custom/config
pixi run cocina job my_job
```

### Programmatic Usage

Use the CLI programmatically in Python:

```python
from cocina.cli import main
import sys

# Simulate CLI call
sys.argv = ["cocina", "job", "my_job", "--env", "prod"]
main()
```

### Integration with CI/CD

```yaml
# .github/workflows/data-pipeline.yml
name: Data Pipeline
on:
  schedule:
    - cron: '0 2 * * *'  # Daily at 2 AM

jobs:
  run-pipeline:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Setup Pixi
        uses: prefix-dev/setup-pixi@v0.3.0
      - name: Run data pipeline
        run: |
          export ENVIRONMENT=prod
          pixi run cocina job etl.extract etl.transform etl.load
```

### Parallel Job Execution

While the CLI executes jobs sequentially, you can run multiple CLI instances for parallel execution:

```bash
# Terminal 1
pixi run cocina job process_dataset_a --env prod &

# Terminal 2
pixi run cocina job process_dataset_b --env prod &

# Wait for both to complete
wait
```

## Configuration Examples

### Development Workflow

```bash
# Development configuration
# config/dev.yaml
debug: true
database:
  host: "localhost"
  name: "myapp_dev"

# Run development job
pixi run cocina job data_sync --env dev --verbose
```

### Production Deployment

```bash
# Production configuration
# config/prod.yaml
debug: false
database:
  host: "prod-db.company.com"
  name: "myapp_prod"
ssl_verify: true

# Run production job
export ENVIRONMENT=prod
pixi run cocina job data_sync
```

### Staging Environment

```bash
# Staging configuration
# config/staging.yaml
debug: false
database:
  host: "staging-db.company.com"
  name: "myapp_staging"

# Run staging job
pixi run cocina job data_sync --env staging --dry_run  # Validate first
pixi run cocina job data_sync --env staging            # Execute
```

## Troubleshooting

### Common CLI Issues

1. **Command not found**: Ensure Cocina is installed and you're using `pixi run`
2. **Configuration not loading**: Check `.cocina` file exists in project root
3. **Job not found**: Verify job file exists in `jobs/` directory
4. **Environment not found**: Check environment YAML file exists in `config/`

### Debug CLI Issues

```bash
# Enable debug logging
export cocina_LOG_LEVEL=DEBUG
pixi run cocina job my_job --verbose

# Check configuration loading
pixi run cocina job my_job --dry_run --verbose

# Verify job resolution
python -c "
import importlib
try:
    module = importlib.import_module('jobs.my_job')
    print('Job module found:', module)
    print('Available methods:', [m for m in dir(module) if not m.startswith('_')])
except ImportError as e:
    print('Job module not found:', e)
"
```

### Performance Monitoring

```bash
# Time job execution
time pixi run cocina job long_running_job

# Monitor with verbose output
pixi run cocina job data_pipeline --verbose 2>&1 | tee pipeline.log

# Profile memory usage
/usr/bin/time -v pixi run cocina job memory_intensive_job
```

## Best Practices

### 1. Environment Management

- Use descriptive environment names (`dev`, `staging`, `prod`)
- Set `ENVIRONMENT` variable in deployment scripts
- Test with `--dry_run` before production execution

### 2. Job Organization

- Use grouped jobs for related functionality
- Keep job names descriptive and consistent
- Document job dependencies and execution order

### 3. Error Handling

- Always test jobs with `--dry_run` first
- Use verbose output for debugging
- Monitor log files for production jobs

### 4. Configuration Management

- Keep environment configurations minimal (only overrides)
- Use version control for all configuration files
- Document configuration schema and requirements

### 5. CI/CD Integration

- Use environment variables for deployment-specific configuration
- Implement proper error handling in deployment scripts
- Use `--dry_run` for validation in pull request checks