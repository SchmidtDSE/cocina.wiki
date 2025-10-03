# Configuration Management

License: CC-BY-4.0

Project Kit provides a sophisticated configuration system that separates constants, environment-specific settings, and job-specific parameters into a clear, maintainable hierarchy.

## Configuration Hierarchy

### 1. Project Configuration (.pkit)

The `.pkit` file **must** be in your project root and defines:

```yaml
# .pkit
log_dir: "logs"                    # Optional: directory for log files
constants_package_name: "mypackage" # Optional: package containing constants.py
config_dir: "config"               # Directory containing configuration files
config_filename: "config.yaml"     # Main configuration file name
args_dir: "args"                   # Subdirectory for job configurations
env_var: "ENVIRONMENT"             # Environment variable name
```

### 2. Constants (constants.py)

Protected values that never change:

```python
# mypackage/constants.py
"""
Constants for MyPackage

Protected values that cannot be overridden by configuration files.

License: CC-BY-4.0
"""

# API Configuration
API_VERSION = "v2"
MAX_RETRY_ATTEMPTS = 3
DEFAULT_TIMEOUT = 30

# Data Processing
BATCH_SIZE = 1000
MAX_SCALE = 10000
VALID_FORMATS = ["json", "csv", "parquet"]

# File System
TEMP_DIR = "/tmp/myapp"
LOG_FORMAT = "%(asctime)s - %(name)s - %(levelname)s - %(message)s"
```

### 3. Main Configuration (config.yaml)

Shared configuration across all environments:

```yaml
# config/config.yaml
database:
  host: "localhost"
  port: 5432
  name: "myapp"

api:
  base_url: "https://api.example.com"
  version: "v1"  # Can reference constants
  timeout: 30

processing:
  batch_size: 500
  parallel: true
  max_workers: 4

output:
  format: "json"
  compression: false
  backup: true
```

### 4. Environment Configuration

Environment-specific overrides:

```yaml
# config/dev.yaml
database:
  host: "dev-db.local"
  name: "myapp_dev"

api:
  base_url: "https://dev-api.example.com"

processing:
  parallel: false  # Easier debugging
  max_workers: 1

debug: true
log_level: "DEBUG"
```

```yaml
# config/prod.yaml
database:
  host: "prod-db.company.com"
  name: "myapp_prod"

api:
  base_url: "https://api.company.com"

processing:
  max_workers: 8

debug: false
log_level: "INFO"
ssl_verify: true
```

### 5. Job Configuration

Job-specific parameters and arguments:

```yaml
# config/args/data_pipeline.yaml

# Optional: Override global config for this job
config:
  processing:
    batch_size: 2000

# Optional: Environment-specific job config
env:
  prod:
    extract_data:
      parallel: true
  dev:
    extract_data:
      parallel: false

# Job method configurations
extract_data:
  args: ["source_table", "target_table"]
  kwargs:
    limit: 10000
    where_clause: "active = true"
    parallel: true

transform_data:
  method: "standardize"
  apply_filters: true
  validation: true

save_data:
  format: "parquet"
  compression: "snappy"
  partition_by: ["year", "month"]

cleanup:
  - "temp_files"
  - "cache"
```

## ConfigHandler Class

### Basic Usage

```python
from project_kit import ConfigHandler

# Initialize with automatic environment detection
ch = ConfigHandler()

# Initialize with specific environment
ch = ConfigHandler(env="prod")

# Initialize with custom package
ch = ConfigHandler(package_name="mypackage")
```

### Access Patterns

```python
# Attribute access (recommended)
database_url = ch.DATABASE_URL
api_timeout = ch.API_TIMEOUT

# Dictionary-style access
database_url = ch["DATABASE_URL"]
api_timeout = ch["api"]["timeout"]

# Get with defaults
max_retries = ch.get("MAX_RETRIES", 3)
debug_mode = ch.get("debug", False)

# Check if key exists
if "SPECIAL_CONFIG" in ch:
    special_value = ch.SPECIAL_CONFIG
```

### Configuration Resolution

Values are resolved in this priority order:

1. **Constants** (highest priority)
2. **Environment-specific configuration**
3. **Main configuration**
4. **Default values** (lowest priority)

```python
# Example resolution
ch = ConfigHandler(env="prod")

# These access the same value through different paths:
print(ch.MAX_SCALE)           # From constants.py: 10000
print(ch.database.host)       # From prod.yaml: "prod-db.company.com"
print(ch.get("timeout", 30))  # Default: 30 (if not in config)
```

## ConfigArgs Class

### Basic Usage

```python
from project_kit import ConfigArgs

# Load job configuration
ca = ConfigArgs("data_pipeline")

# Load with specific environment
ca = ConfigArgs("data_pipeline", env="prod")

# Load with custom config directory
ca = ConfigArgs("data_pipeline", config_dir="custom_config")
```

### Argument Access

```python
# Access parsed arguments
args = ca.extract_data.args       # ["source_table", "target_table"]
kwargs = ca.extract_data.kwargs   # {"limit": 10000, "where_clause": "active = true"}

# Use in function calls
data = extract_data(*ca.extract_data.args, **ca.extract_data.kwargs)

# Access different argument types
transform_method = ca.transform_data.args[0]  # "standardize"
transform_opts = ca.transform_data.kwargs     # {"apply_filters": true, ...}

cleanup_items = ca.cleanup.args              # ["temp_files", "cache"]
```

### Parsing Rules in Detail

ConfigArgs automatically parses YAML values according to these rules:

#### 1. Explicit Args/Kwargs Dictionary

```yaml
method_name:
  args: ["arg1", "arg2"]
  kwargs:
    param1: "value1"
    param2: 42
```

Results in:
- `ca.method_name.args = ["arg1", "arg2"]`
- `ca.method_name.kwargs = {"param1": "value1", "param2": 42}`

#### 2. Dictionary (No Args/Kwargs Keys)

```yaml
method_name:
  param1: "value1"
  param2: 42
  param3: true
```

Results in:
- `ca.method_name.args = []`
- `ca.method_name.kwargs = {"param1": "value1", "param2": 42, "param3": true}`

#### 3. List or Tuple

```yaml
method_name:
  - "arg1"
  - "arg2"
  - 42
```

Results in:
- `ca.method_name.args = ["arg1", "arg2", 42]`
- `ca.method_name.kwargs = {}`

#### 4. Single Value

```yaml
method_name: "single_value"
# or
method_name: 42
# or
method_name: true
```

Results in:
- `ca.method_name.args = ["single_value"]` (or `[42]`, `[true]`)
- `ca.method_name.kwargs = {}`

## Advanced Configuration Features

### Value References

Reference other configuration values using string keys:

```yaml
# config/config.yaml
database:
  host: "db.example.com"
  port: 5432

# config/args/backup_job.yaml
backup_database:
  host: "database.host"      # References config.database.host
  port: "database.port"      # References config.database.port
  backup_dir: "/backups"
```

### Environment-Specific Job Configuration

```yaml
# config/args/data_sync.yaml
config:
  # Job-specific config overrides
  api:
    timeout: 60

env:
  dev:
    sync_data:
      batch_size: 100
      dry_run: true
  prod:
    sync_data:
      batch_size: 1000
      dry_run: false

sync_data:
  source: "primary_db"
  target: "replica_db"
  batch_size: 500  # Default, overridden by env
```

### Job Redirection

Redirect a configuration file to use a different job module:

```yaml
# config/args/legacy_import.yaml
job: "modern_import"  # Use jobs/modern_import.py instead

# Rest of configuration...
extract_data:
  args: ["legacy_table"]
```

### Complex Argument Patterns

```yaml
# Mixing different argument types
process_files:
  args: ["input_dir"]
  kwargs:
    output_dir: "processed"
    filters: ["*.txt", "*.csv"]
    options:
      recursive: true
      follow_links: false

# Nested configurations
database_operations:
  connections:
    primary:
      host: "primary.db"
      port: 5432
    replica:
      host: "replica.db"
      port: 5433
  operations:
    - "sync"
    - "validate"
    - "backup"
```

## Error Handling

ConfigHandler and ConfigArgs provide clear error messages:

```python
try:
    ch = ConfigHandler(env="nonexistent")
except FileNotFoundError as e:
    print(f"Environment config not found: {e}")

try:
    ca = ConfigArgs("missing_job")
except FileNotFoundError as e:
    print(f"Job config not found: {e}")

try:
    value = ch.NONEXISTENT_CONSTANT
except AttributeError as e:
    print(f"Configuration key not found: {e}")
```

## Best Practices

### 1. Configuration Organization

- Keep constants in a dedicated `constants.py` file
- Use descriptive names for environment files (`dev.yaml`, `prod.yaml`, `staging.yaml`)
- Group related job configurations in subdirectories (`config/args/etl/`, `config/args/ml/`)

### 2. Environment Management

```bash
# Set environment variable
export ENVIRONMENT=prod

# Or use CLI flag
pixi run pkit job my_job --env prod
```

### 3. Configuration Validation

```python
def run(config_args, printer=None):
    # Validate required configuration
    required_keys = ["database.host", "api.key"]
    ch = ConfigHandler()

    for key in required_keys:
        if not ch.get(key):
            raise ValueError(f"Required configuration missing: {key}")

    # Continue with job...
```

### 4. Documentation

Document your configuration schema:

```yaml
# config/config.yaml
# Configuration Schema Documentation
#
# database:
#   host: string - Database hostname or IP
#   port: int - Database port (default: 5432)
#   name: string - Database name
#
# api:
#   base_url: string - API base URL
#   timeout: int - Request timeout in seconds
#   retries: int - Number of retry attempts

database:
  host: "localhost"
  port: 5432
  name: "myapp"
```

## Troubleshooting

### Common Issues

1. **Configuration not found**: Check `.pkit` file exists in project root
2. **Environment not loading**: Verify environment file exists and `ENVIRONMENT` variable is set
3. **Constants not accessible**: Ensure constants package is specified in `.pkit` or initialization
4. **Job config not parsing**: Check YAML syntax and argument structure

### Debug Configuration

```python
# Print all configuration values
ch = ConfigHandler()
print("All configuration:")
for key, value in ch.items():
    print(f"  {key}: {value}")

# Print specific job configuration
ca = ConfigArgs("my_job")
print(f"Job config for my_job:")
print(f"  Args: {ca.method_name.args}")
print(f"  Kwargs: {ca.method_name.kwargs}")
```