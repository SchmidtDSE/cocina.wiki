# Getting Started with Project Kit

License: CC-BY-4.0

Project Kit (PKIT) is a comprehensive collection of tools for building structured Python projects with sophisticated configuration management, job execution capabilities, and professional CLI interfaces.

## Installation

### Prerequisites

- [Pixi](https://pixi.sh/latest) installed on your system
- Python 3.11+

### Install Project Kit

1. Clone the repository:
   ```bash
   git clone https://github.com/SchmidtDSE/project_kit.git
   ```

2. Add to your project's `pyproject.toml`:
   ```toml
   [tool.pixi.pypi-dependencies]
   project_kit = { path = "path/to/project_kit", editable = true }
   ```

3. Initialize your project:
   ```bash
   pixi run pkit init --log_dir logs --package your_package_name
   ```

## Project Structure

After initialization, your project should have this structure:

```
your_project/
├── .pkit                    # Project Kit configuration (required)
├── config/                  # Configuration directory
│   ├── config.yaml         # Main configuration
│   ├── dev.yaml            # Development environment
│   ├── prod.yaml           # Production environment
│   └── args/               # Job-specific configurations
│       └── example_job.yaml
├── jobs/                    # Job implementations
│   └── example_job.py
└── your_package/            # Your main package
    ├── __init__.py
    └── constants.py         # Protected constants
```

## Your First Job

### 1. Create a Job Configuration

Create `config/args/hello_world.yaml`:

```yaml
greet_user:
  args: ["World"]
  kwargs:
    greeting: "Hello"
    enthusiastic: true

print_stats:
  count: 1
  timestamp: true
```

### 2. Create the Job Implementation

Create `jobs/hello_world.py`:

```python
from project_kit.config_handler import ConfigHandler

def greet_user(name, greeting="Hi", enthusiastic=False):
    punctuation = "!" if enthusiastic else "."
    return f"{greeting}, {name}{punctuation}"

def print_stats(message, count=1, timestamp=False):
    if timestamp:
        from datetime import datetime
        print(f"[{datetime.now()}] Message: {message}")
    print(f"Repeated {count} time(s)")

def run(config_args, printer=None):
    if printer:
        printer.start("Starting hello_world job")

    # Use configuration from YAML
    message = greet_user(*config_args.greet_user.args,
                        **config_args.greet_user.kwargs)
    print(message)

    print_stats(message, *config_args.print_stats.args,
                **config_args.print_stats.kwargs)

    if printer:
        printer.stop("Job completed")
```

### 3. Run Your Job

```bash
# Run with default environment
pixi run pkit job hello_world

# Run with development environment
pixi run pkit job hello_world --env dev

# Dry run to validate configuration
pixi run pkit job hello_world --dry_run
```

## Key Concepts

### Configuration Separation

Project Kit separates three types of configuration:

1. **Constants** (`constants.py`) - Values that never change
2. **Configuration** (`config.yaml`) - Values that can change between environments
3. **Job Arguments** (`config/args/`) - Run-specific parameters

### Argument Parsing Rules

ConfigArgs automatically parses YAML values:

- `{"args": [...], "kwargs": {...}}` → Extracts args and kwargs
- `{key: value, ...}` (dict) → `args=[]`, `kwargs=dict`
- `[item1, item2, ...]` (list) → `args=list`, `kwargs={}`
- `single_value` → `args=[value]`, `kwargs={}`

### Environment Overrides

Environment-specific files override main configuration:

```yaml
# config/config.yaml
database_url: "sqlite:///dev.db"
debug: true

# config/prod.yaml
database_url: "postgresql://prod-server/db"
debug: false
```

## Next Steps

- Learn about [Configuration Management](configuration.md)
- Explore the [Job System](jobs.md)
- Check out [Examples](examples.md)
- Review the [API Reference](api.md)

## Common Patterns

### Using Constants

Create `your_package/constants.py`:

```python
# Protected constants - cannot be overridden by configuration
MAX_RETRY_ATTEMPTS = 3
DEFAULT_TIMEOUT = 30
API_VERSION = "v1"
```

Access in your code:

```python
from project_kit.config_handler import ConfigHandler

ch = ConfigHandler()
print(ch.MAX_RETRY_ATTEMPTS)  # From constants.py
print(ch.DATABASE_URL)        # From config.yaml
```

### Professional Output

```python
from project_kit.printer import Printer

def run(config_args, printer=None):
    if printer is None:
        printer = Printer(header="MyJob")

    printer.start("Processing data")
    printer.message("Step 1", status="starting")
    # ... do work ...
    printer.message("Step 1", status="complete", duration="2.3s")
    printer.stop("All steps completed")
```

### Direct Usage in Notebooks

```python
from project_kit.config_handler import ConfigArgs

# Load job configuration directly
ca = ConfigArgs('data_processing')

# Use in notebook cells
data = load_data(*ca.load_data.args, **ca.load_data.kwargs)
result = process_data(data, *ca.process_data.args, **ca.process_data.kwargs)
```