# Job System

License: CC-BY-4.0

Project Kit's job system provides a standardized way to create, configure, and execute Python scripts with sophisticated configuration management and professional output.

## Job Structure

### Job Module Requirements

A job module must be located in the `jobs/` directory and implement one of these methods (in priority order):

1. `run(config_args, printer)` - Full featured job with configuration and logging
2. `run(config_args)` - Job with configuration but no logging
3. `main()` - Legacy job without configuration

### Basic Job Template

```python
"""
Data Processing Job

Processes data from source to destination with configurable parameters.

License: CC-BY-4.0
"""

from project_kit.config_handler import ConfigHandler

def extract_data(source_table, limit=None, where_clause=None):
    """Extract data from source table."""
    # Implementation here
    return data

def transform_data(data, method="standardize", apply_filters=True):
    """Transform extracted data."""
    # Implementation here
    return transformed_data

def save_data(data, target_table, format="parquet"):
    """Save transformed data to target."""
    # Implementation here
    pass

def run(config_args, printer=None):
    """
    Main job execution function.

    Args:
        config_args: ConfigArgs instance with job configuration
        printer: Optional Printer instance for logging
    """
    if printer:
        printer.start("Starting data processing job")

    # Extract data using configuration
    if printer:
        printer.message("Extracting data")
    data = extract_data(*config_args.extract_data.args,
                       **config_args.extract_data.kwargs)

    # Transform data
    if printer:
        printer.message("Transforming data", rows=len(data))
    transformed = transform_data(data, *config_args.transform_data.args,
                                **config_args.transform_data.kwargs)

    # Save results
    if printer:
        printer.message("Saving results")
    save_data(transformed, *config_args.save_data.args,
              **config_args.save_data.kwargs)

    if printer:
        printer.stop("Job completed successfully")
```

### Corresponding Configuration

```yaml
# config/args/data_processing.yaml
extract_data:
  args: ["source_table"]
  kwargs:
    limit: 10000
    where_clause: "active = true"

transform_data:
  method: "standardize"
  apply_filters: true

save_data:
  args: ["target_table"]
  kwargs:
    format: "parquet"
```

## Job Organization

### Single Jobs

Simple jobs with their own configuration files:

```
jobs/
├── data_import.py
├── data_export.py
└── cleanup.py

config/args/
├── data_import.yaml
├── data_export.yaml
└── cleanup.yaml
```

### Grouped Jobs

Related jobs organized in subdirectories:

```
jobs/
├── etl/
│   ├── extract.py
│   ├── transform.py
│   └── load.py
├── ml/
│   ├── train_model.py
│   ├── evaluate_model.py
│   └── predict.py
└── maintenance/
    ├── backup.py
    └── cleanup.py

config/args/
├── etl/
│   ├── extract.yaml
│   ├── transform.yaml
│   └── load.yaml
├── ml/
│   ├── train_model.yaml
│   ├── evaluate_model.yaml
│   └── predict.yaml
└── maintenance/
    ├── backup.yaml
    └── cleanup.yaml
```

## Running Jobs

### Command Line Execution

```bash
# Run single job
pixi run pkit job data_processing

# Run with specific environment
pixi run pkit job data_processing --env prod

# Run multiple jobs in sequence
pixi run pkit job extract transform load

# Run grouped jobs
pixi run pkit job etl.extract etl.transform etl.load

# Dry run (validate without executing)
pixi run pkit job data_processing --dry_run

# Verbose output
pixi run pkit job data_processing --verbose
```

### Programmatic Execution

```python
from project_kit.config_handler import ConfigArgs
from project_kit.cli import run_job

# Load configuration and run job
config_args = ConfigArgs("data_processing")
result = run_job("jobs.data_processing", config_args)

# Run with custom printer
from project_kit.printer import Printer
printer = Printer(header="DataPipeline")
result = run_job("jobs.data_processing", config_args, printer)
```

## Advanced Job Patterns

### Job with Error Handling

```python
import logging
from typing import Optional, Any

def run(config_args, printer=None) -> bool:
    """
    Job with comprehensive error handling.

    Returns:
        bool: True if successful, False if failed
    """
    if printer:
        printer.start("Starting robust job")

    try:
        # Setup logging
        logger = logging.getLogger(__name__)

        # Validate configuration
        required_configs = ["input_source", "output_target"]
        for config in required_configs:
            if not hasattr(config_args, config):
                raise ValueError(f"Required configuration missing: {config}")

        # Main processing
        if printer:
            printer.message("Processing data")

        result = process_data(*config_args.process_data.args,
                            **config_args.process_data.kwargs)

        if printer:
            printer.message("Success", records=len(result))
            printer.stop("Job completed successfully")

        return True

    except Exception as e:
        error_msg = f"Job failed: {str(e)}"
        logger.error(error_msg)

        if printer:
            printer.message("ERROR", error=str(e), div="*")
            printer.stop("Job failed")

        return False
```

### Job with Progress Tracking

```python
from tqdm import tqdm

def run(config_args, printer=None):
    """Job with progress tracking."""
    if printer:
        printer.start("Processing large dataset")

    # Get data to process
    items = get_items(*config_args.get_items.args,
                     **config_args.get_items.kwargs)

    # Process with progress bar
    results = []
    for item in tqdm(items, desc="Processing items"):
        result = process_item(item, *config_args.process_item.args,
                             **config_args.process_item.kwargs)
        results.append(result)

        # Update printer periodically
        if printer and len(results) % 100 == 0:
            printer.message("Progress", processed=len(results),
                           total=len(items))

    # Save results
    save_results(results, *config_args.save_results.args,
                **config_args.save_results.kwargs)

    if printer:
        printer.stop(f"Processed {len(results)} items")
```

### Job with Timing and Profiling

```python
from project_kit.utils import Timer
import functools

def timed_step(step_name):
    """Decorator to time job steps."""
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            timer = Timer()
            timer.start()
            result = func(*args, **kwargs)
            duration = timer.stop()
            print(f"{step_name} completed in {duration}")
            return result
        return wrapper
    return decorator

@timed_step("Data Extraction")
def extract_data(source, limit=None):
    # Implementation
    return data

@timed_step("Data Transformation")
def transform_data(data, method="default"):
    # Implementation
    return transformed_data

def run(config_args, printer=None):
    """Job with detailed timing."""
    overall_timer = Timer()
    overall_timer.start()

    if printer:
        printer.start("Starting timed job")

    # Each step is automatically timed
    data = extract_data(*config_args.extract_data.args,
                       **config_args.extract_data.kwargs)

    transformed = transform_data(data, *config_args.transform_data.args,
                               **config_args.transform_data.kwargs)

    overall_duration = overall_timer.stop()

    if printer:
        printer.message("Timing Summary", total_duration=overall_duration)
        printer.stop("Job completed")
```

## Job Configuration Patterns

### Environment-Specific Jobs

```yaml
# config/args/data_sync.yaml

# Global configuration for this job
config:
  batch_size: 1000
  timeout: 30

# Environment-specific overrides
env:
  dev:
    sync_data:
      dry_run: true
      batch_size: 100
    validate_data:
      strict: false

  prod:
    sync_data:
      dry_run: false
      batch_size: 5000
    validate_data:
      strict: true

  test:
    sync_data:
      dry_run: true
      batch_size: 10

# Default job configuration
sync_data:
  source: "primary"
  target: "backup"
  dry_run: false

validate_data:
  strict: true
  report: true
```

### Multi-Step Job Configuration

```yaml
# config/args/etl_pipeline.yaml

# Step 1: Extract
extract:
  args: ["source_database", "target_staging"]
  kwargs:
    tables: ["users", "orders", "products"]
    batch_size: 10000
    parallel: true

# Step 2: Transform
transform:
  rules_file: "transform_rules.yaml"
  apply_validations: true
  drop_duplicates: true

# Step 3: Load
load:
  args: ["target_warehouse"]
  kwargs:
    mode: "append"
    partition_by: ["date"]
    format: "parquet"

# Step 4: Validate
validate:
  checks:
    - "row_count"
    - "data_quality"
    - "referential_integrity"
  threshold: 0.95

# Step 5: Cleanup
cleanup:
  - "staging_tables"
  - "temp_files"
  - "cache"
```

### Conditional Job Configuration

```yaml
# config/args/conditional_processing.yaml

# Main processing configuration
process_data:
  input_path: "data/input"
  output_path: "data/output"

# Conditional steps based on configuration
conditional_steps:
  enable_validation: true
  enable_backup: true
  enable_notification: false

# Validation (only if enabled)
validate_data:
  args: ["data/output"]
  kwargs:
    strict: true

# Backup (only if enabled)
backup_data:
  args: ["data/output", "backups/"]
  kwargs:
    compress: true

# Notification (only if enabled)
send_notification:
  email: "admin@company.com"
  subject: "Data processing completed"
```

```python
def run(config_args, printer=None):
    """Job with conditional steps."""
    # Main processing (always runs)
    process_data(*config_args.process_data.args,
                **config_args.process_data.kwargs)

    # Conditional steps
    steps = config_args.conditional_steps.kwargs

    if steps.get("enable_validation", False):
        if printer:
            printer.message("Running validation")
        validate_data(*config_args.validate_data.args,
                     **config_args.validate_data.kwargs)

    if steps.get("enable_backup", False):
        if printer:
            printer.message("Creating backup")
        backup_data(*config_args.backup_data.args,
                   **config_args.backup_data.kwargs)

    if steps.get("enable_notification", False):
        if printer:
            printer.message("Sending notification")
        send_notification(*config_args.send_notification.args,
                         **config_args.send_notification.kwargs)
```

## Legacy Job Support

### Converting Existing Scripts

**Before (traditional script):**

```python
# scripts/old_script.py
import argparse

def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--input", required=True)
    parser.add_argument("--output", required=True)
    parser.add_argument("--batch-size", type=int, default=1000)
    args = parser.parse_args()

    process_data(args.input, args.output, args.batch_size)

if __name__ == "__main__":
    main()
```

**After (Project Kit job):**

```python
# jobs/data_processor.py
def run(config_args, printer=None):
    """Converted script using Project Kit configuration."""
    if printer:
        printer.start("Processing data")

    process_data(*config_args.process_data.args,
                **config_args.process_data.kwargs)

    if printer:
        printer.stop("Processing complete")

# Legacy support - if no configuration exists
def main():
    """Fallback for scripts without configuration."""
    process_data("default_input", "default_output", 1000)
```

```yaml
# config/args/data_processor.yaml
process_data:
  args: ["data/input.csv", "data/output.csv"]
  kwargs:
    batch_size: 1000
```

### Migration Strategy

1. **Phase 1**: Add `main()` method to existing scripts
2. **Phase 2**: Create basic YAML configurations
3. **Phase 3**: Add `run(config_args)` method
4. **Phase 4**: Add `printer` parameter and logging
5. **Phase 5**: Remove `main()` method

## Best Practices

### 1. Job Design

- Keep jobs focused on a single responsibility
- Use clear, descriptive function names
- Implement proper error handling
- Add progress tracking for long-running jobs

### 2. Configuration Management

- Use environment-specific configurations for different deployment targets
- Group related configurations in subdirectories
- Document configuration schemas in comments
- Validate required configurations at job start

### 3. Logging and Output

- Always accept a `printer` parameter
- Use structured logging with meaningful messages
- Include timing information for performance monitoring
- Provide progress updates for long-running operations

### 4. Error Handling

- Return boolean success/failure indicators
- Log errors with sufficient context
- Implement graceful degradation where possible
- Use appropriate exception types

### 5. Testing

- Create test configurations with small datasets
- Use dry-run mode for validation
- Implement unit tests for individual job functions
- Test with different environment configurations

## Troubleshooting

### Common Issues

1. **Job not found**: Check job file exists in `jobs/` directory
2. **Configuration not loading**: Verify YAML syntax and file location
3. **Method not callable**: Ensure job implements required method signature
4. **Import errors**: Check Python path and module structure

### Debug Job Execution

```python
# Enable verbose logging
import logging
logging.basicConfig(level=logging.DEBUG)

# Test job configuration
from project_kit.config_handler import ConfigArgs
ca = ConfigArgs("my_job")
print("Job configuration loaded:")
for attr in dir(ca):
    if not attr.startswith('_'):
        print(f"  {attr}: {getattr(ca, attr)}")

# Test job import
import importlib
job_module = importlib.import_module("jobs.my_job")
print("Available methods:", [m for m in dir(job_module) if not m.startswith('_')])
```