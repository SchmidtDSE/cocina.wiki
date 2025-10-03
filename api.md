# API Reference

License: CC-BY-4.0

Complete reference for all Project Kit classes and functions.

## Core Classes

### ConfigHandler

Unified configuration management using YAML files, constants, and environment variables.

```python
from project_kit.config_handler import ConfigHandler
```

#### Constructor

```python
ConfigHandler(env=None, package_name=None, config_dir=None)
```

**Parameters:**
- `env` (str, optional): Environment name. Defaults to `ENVIRONMENT` environment variable or "default"
- `package_name` (str, optional): Package containing constants.py. Auto-detected if not provided
- `config_dir` (str, optional): Configuration directory path. Defaults to "config"

**Usage:**
```python
# Basic usage
ch = ConfigHandler()

# Specific environment
ch = ConfigHandler(env="prod")

# Custom package
ch = ConfigHandler(package_name="myproject")
```

#### Methods

##### `get(key, default=None)`

Get configuration value with optional default.

**Parameters:**
- `key` (str): Configuration key (supports dot notation)
- `default` (Any): Default value if key not found

**Returns:** Configuration value or default

**Usage:**
```python
value = ch.get("database.host", "localhost")
timeout = ch.get("api.timeout", 30)
```

##### `__getitem__(key)`

Dictionary-style access to configuration.

**Parameters:**
- `key` (str): Configuration key

**Returns:** Configuration value

**Raises:** `KeyError` if key not found

**Usage:**
```python
host = ch["database"]["host"]
timeout = ch["api"]["timeout"]
```

##### `__getattr__(name)`

Attribute-style access to configuration.

**Parameters:**
- `name` (str): Configuration key

**Returns:** Configuration value

**Raises:** `AttributeError` if key not found

**Usage:**
```python
host = ch.DATABASE_HOST
timeout = ch.API_TIMEOUT
```

##### `__contains__(key)`

Check if configuration key exists.

**Parameters:**
- `key` (str): Configuration key

**Returns:** `bool` - True if key exists

**Usage:**
```python
if "database.host" in ch:
    host = ch.database.host
```

##### `items()`

Iterate over all configuration items.

**Returns:** Iterator of (key, value) tuples

**Usage:**
```python
for key, value in ch.items():
    print(f"{key}: {value}")
```

##### `keys()`

Get all configuration keys.

**Returns:** Iterator of configuration keys

**Usage:**
```python
all_keys = list(ch.keys())
```

##### `values()`

Get all configuration values.

**Returns:** Iterator of configuration values

**Usage:**
```python
all_values = list(ch.values())
```

---

### ConfigArgs

Job-specific configuration loading with structured argument access.

```python
from project_kit.config_handler import ConfigArgs
```

#### Constructor

```python
ConfigArgs(job_name, env=None, config_dir=None)
```

**Parameters:**
- `job_name` (str): Job name (e.g., "data_pipeline" or "etl.extract")
- `env` (str, optional): Environment name. Defaults to `ENVIRONMENT` environment variable
- `config_dir` (str, optional): Configuration directory path. Defaults to "config"

**Usage:**
```python
# Basic usage
ca = ConfigArgs("data_pipeline")

# Specific environment
ca = ConfigArgs("data_pipeline", env="prod")

# Grouped job
ca = ConfigArgs("etl.extract")
```

#### Argument Access

Each configuration section becomes an attribute with `.args` and `.kwargs` properties:

```python
# YAML: method_name: {args: [...], kwargs: {...}}
ca.method_name.args     # List of positional arguments
ca.method_name.kwargs   # Dictionary of keyword arguments

# Use in function calls
result = my_function(*ca.method_name.args, **ca.method_name.kwargs)
```

#### Parsing Rules

- **Dict with args/kwargs**: `{"args": [...], "kwargs": {...}}` → Extracts args and kwargs
- **Dict without special keys**: `{key: value, ...}` → `args=[]`, `kwargs=dict`
- **List/tuple**: `[item1, item2, ...]` → `args=list`, `kwargs={}`
- **Single value**: `value` → `args=[value]`, `kwargs={}`

---

### Printer

Professional output and logging with timestamps, headers, and optional file output.

```python
from project_kit.printer import Printer
```

#### Constructor

```python
Printer(header=None, log_dir=None, silent=False)
```

**Parameters:**
- `header` (str, optional): Header text for output sections
- `log_dir` (str, optional): Directory for log files. If None, no file logging
- `silent` (bool): If True, suppress console output but continue file logging

**Usage:**
```python
# Basic printer
printer = Printer()

# With header and logging
printer = Printer(header="DataPipeline", log_dir="logs")

# Silent mode (file logging only)
printer = Printer(log_dir="logs", silent=True)
```

#### Methods

##### `start(message="")`

Start a session with optional message.

**Parameters:**
- `message` (str, optional): Starting message

**Usage:**
```python
printer.start("Beginning data processing")
```

##### `stop(message="")`

Stop session and print duration.

**Parameters:**
- `message` (str, optional): Completion message

**Returns:** `float` - Session duration in seconds

**Usage:**
```python
duration = printer.stop("Processing complete")
```

##### `message(*args, div=None, vspace=0, **kwargs)`

Print formatted message with optional dividers and spacing.

**Parameters:**
- `*args`: Message components
- `div` (str, optional): Divider character (e.g., "=", "-", "*")
- `vspace` (int): Vertical spacing (blank lines)
- `**kwargs`: Additional key-value pairs to display

**Usage:**
```python
printer.message("Processing data")
printer.message("Status", "Complete", div="=")
printer.message("Results", count=100, status="success", vspace=1)
```

##### `line(char="-", length=50)`

Print a divider line.

**Parameters:**
- `char` (str): Character for line
- `length` (int): Line length

**Usage:**
```python
printer.line()
printer.line("=", 60)
```

##### `set_header(header)`

Change the header text.

**Parameters:**
- `header` (str): New header text

**Usage:**
```python
printer.set_header("New Process")
```

---

### Timer

Simple timing functionality with lap support and multiple output formats.

```python
from project_kit.utils import Timer
```

#### Constructor

```python
Timer()
```

**Usage:**
```python
timer = Timer()
```

#### Methods

##### `start()`

Start the timer.

**Usage:**
```python
timer.start()
```

##### `stop()`

Stop the timer and return duration.

**Returns:** `float` - Duration in seconds

**Usage:**
```python
duration = timer.stop()
print(f"Elapsed: {duration:.2f}s")
```

##### `start_lap()`

Start a lap timer for performance measurement.

**Returns:** None

##### `stop_lap()`

Stop the current lap timer and return duration.

**Returns:** `timedelta` or None - Lap duration as timedelta object, or None if no lap was started

**Usage:**
```python
timer.start()
# ... do work ...
timer.start_lap()
# ... do specific work ...
lap_duration = timer.stop_lap()
if lap_duration:
    print(f"Lap took: {lap_duration.total_seconds():.2f} seconds")
total = timer.stop()
```

##### `state()`

Get current elapsed time without stopping.

**Returns:** `float` - Current elapsed time in seconds

**Usage:**
```python
timer.start()
# ... do work ...
current = timer.state()
print(f"Currently elapsed: {current:.2f}s")
```

##### `delta(format="seconds")`

Get the last recorded duration in specified format.

**Parameters:**
- `format` (str): Output format - "seconds", "minutes", "hours", or "human"

**Returns:** `str` or `float` - Formatted duration

**Usage:**
```python
timer.start()
# ... do work ...
timer.stop()

print(timer.delta())    # "0:02:05.500000" (duration string)
```

#### Complete Timer Example

```python
from project_kit.utils import Timer

timer = Timer()

# Start timing
timer.start()
print(f"Started at: {timer.timestamp()}")

# Check current state
print(f"Current elapsed: {timer.state()}")

# Get current time
print(f"Current time: {timer.now()}")

# Stop and get duration
stop_time = timer.stop()
print(f"Stopped at: {stop_time}")
print(f"Total duration: {timer.delta()}")

# With lap timing
timer2 = Timer()
timer2.start()

timer2.start_lap()
# ... do work phase 1 ...
lap1_duration = timer2.stop_lap()
if lap1_duration:
    print(f"Phase 1: {lap1_duration.total_seconds():.2f}s")

timer2.start_lap()
# ... do work phase 2 ...
lap2_duration = timer2.stop_lap()
if lap2_duration:
    print(f"Phase 2: {lap2_duration.total_seconds():.2f}s")

timer2.stop()
print(f"Total: {timer2.delta()}")
```

## Utility Functions

### File System Utilities

#### `dir_search(start_dir, target_file)`

Search for a file in parent directories.

**Parameters:**
- `start_dir` (str): Starting directory
- `target_file` (str): Target filename

**Returns:** `str` or `None` - Path to directory containing target file

**Usage:**
```python
from project_kit.utils import dir_search

pkit_dir = dir_search(".", ".pkit")
if pkit_dir:
    print(f"Project root: {pkit_dir}")
```

#### `safe_join(*args)`

Safely join path components.

**Parameters:**
- `*args`: Path components

**Returns:** `str` - Joined path

**Usage:**
```python
from project_kit.utils import safe_join

path = safe_join("config", "args", "my_job.yaml")
```

### YAML Processing

#### `read_yaml(file_path, key_path=None, safe=True)`

Read and optionally extract from YAML file.

**Parameters:**
- `file_path` (str): Path to YAML file
- `key_path` (str, optional): Dot-notation path to extract (e.g., "database.host")
- `safe` (bool): Use safe YAML loading

**Returns:** `Any` - YAML content or extracted value

**Usage:**
```python
from project_kit.utils import read_yaml

# Load entire file
config = read_yaml("config/config.yaml")

# Extract specific value
host = read_yaml("config/config.yaml", "database.host")
```

### Module Utilities

#### `import_module_from_path(module_path)`

Dynamically import a module from dot-notation path.

**Parameters:**
- `module_path` (str): Module path (e.g., "jobs.data_pipeline")

**Returns:** `module` - Imported module

**Raises:** `ImportError` if module not found

**Usage:**
```python
from project_kit.utils import import_module_from_path

job_module = import_module_from_path("jobs.data_pipeline")
job_module.run(config_args, printer)
```

### Dictionary Processing

#### `replace_dictionary_values(data, lookup_dict, max_depth=10)`

Recursively replace string values in dictionary using lookup.

**Parameters:**
- `data` (dict): Dictionary to process
- `lookup_dict` (dict): Lookup dictionary for replacements
- `max_depth` (int): Maximum recursion depth

**Returns:** `dict` - Dictionary with replaced values

**Usage:**
```python
from project_kit.utils import replace_dictionary_values

config = {"host": "DATABASE_HOST", "port": 5432}
constants = {"DATABASE_HOST": "prod-db.example.com"}
resolved = replace_dictionary_values(config, constants)
# Result: {"host": "prod-db.example.com", "port": 5432}
```

## Exception Classes

### ConfigurationError

Raised when configuration loading or parsing fails.

```python
from project_kit.exceptions import ConfigurationError

try:
    ch = ConfigHandler(env="nonexistent")
except ConfigurationError as e:
    print(f"Configuration error: {e}")
```

### JobExecutionError

Raised when job execution fails.

```python
from project_kit.exceptions import JobExecutionError

try:
    result = run_job("failing_job", config_args)
except JobExecutionError as e:
    print(f"Job failed: {e}")
```

## Type Hints

Project Kit provides comprehensive type hints for better IDE support:

```python
from typing import Dict, List, Any, Optional, Union
from project_kit.config_handler import ConfigHandler, ConfigArgs
from project_kit.printer import Printer
from project_kit.utils import Timer

def my_function(
    config_handler: ConfigHandler,
    config_args: ConfigArgs,
    printer: Optional[Printer] = None
) -> Dict[str, Any]:
    """Example function with type hints."""
    pass
```

## Constants

### Default Values

```python
from project_kit.constants import (
    DEFAULT_CONFIG_DIR,      # "config"
    DEFAULT_CONFIG_FILE,     # "config.yaml"
    DEFAULT_ARGS_DIR,        # "args"
    DEFAULT_ENV_VAR,         # "ENVIRONMENT"
    LOG_FILE_EXT,           # ".log"
    PKIT_FILE               # ".pkit"
)
```

### Configuration Keys

```python
from project_kit.constants import (
    CONFIG_DIR_KEY,         # "config_dir"
    CONFIG_FILE_KEY,        # "config_filename"
    ARGS_DIR_KEY,          # "args_dir"
    ENV_VAR_KEY,           # "env_var"
    LOG_DIR_KEY,           # "log_dir"
    PACKAGE_NAME_KEY       # "constants_package_name"
)
```

## Advanced Usage Examples

### Custom Configuration Handler

```python
class MyConfigHandler(ConfigHandler):
    """Custom configuration handler with additional features."""

    def __init__(self, **kwargs):
        super().__init__(**kwargs)
        self._cache = {}

    def get_cached(self, key, default=None):
        """Get configuration value with caching."""
        if key not in self._cache:
            self._cache[key] = self.get(key, default)
        return self._cache[key]
```

### Printer with Custom Formatting

```python
class CustomPrinter(Printer):
    """Printer with custom formatting."""

    def success(self, message):
        """Print success message with green formatting."""
        self.message("✓", message, div="=", vspace=1)

    def error(self, message):
        """Print error message with red formatting."""
        self.message("✗", message, div="*", vspace=1)

    def warning(self, message):
        """Print warning message with yellow formatting."""
        self.message("⚠", message, div="-")
```

### Async Job Support

```python
import asyncio
from typing import Coroutine

async def async_run(config_args: ConfigArgs, printer: Optional[Printer] = None) -> Any:
    """Async job execution example."""
    if printer:
        printer.start("Starting async job")

    # Async operations
    result = await async_operation(*config_args.operation.args,
                                  **config_args.operation.kwargs)

    if printer:
        printer.stop("Async job completed")

    return result

# Run async job
def run(config_args: ConfigArgs, printer: Optional[Printer] = None) -> Any:
    """Wrapper for async job."""
    return asyncio.run(async_run(config_args, printer))
```