# Advanced Topics

License: CC-BY-4.0

Advanced configuration patterns, custom implementations, and extended functionality for Project Kit.

## Advanced Configuration Patterns

### Multi-Environment Configuration Inheritance

```yaml
# config/base.yaml
database:
  pool_size: 5
  timeout: 30

# config/staging.yaml
# Inherits from base.yaml
database:
  host: "staging-db.company.com"
  name: "myapp_staging"

# config/prod.yaml
database:
  host: "prod-db.company.com"
  name: "myapp_prod"
  pool_size: 20  # Override base setting
```

### Dynamic Configuration Resolution

```python
from project_kit import ConfigHandler

class DynamicConfigHandler(ConfigHandler):
    """Configuration handler with dynamic value resolution."""

    def get(self, key, default=None):
        value = super().get(key, default)

        # Resolve environment variables
        if isinstance(value, str) and value.startswith("$"):
            import os
            return os.getenv(value[1:], default)

        # Resolve callable configurations
        if callable(value):
            return value()

        return value
```

### Configuration Validation

```python
from pydantic import BaseModel, validator
from typing import Optional

class DatabaseConfig(BaseModel):
    host: str
    port: int = 5432
    name: str
    username: Optional[str] = None

    @validator('port')
    def port_must_be_valid(cls, v):
        if not 1 <= v <= 65535:
            raise ValueError('Port must be between 1 and 65535')
        return v

def validate_config(config_handler):
    """Validate configuration using Pydantic models."""
    db_config = DatabaseConfig(**config_handler.database)
    return db_config
```

## Custom Job Patterns

### Async Job Support

```python
import asyncio
from typing import Coroutine, Any

async def async_data_processor(data_source: str, **kwargs) -> dict:
    """Async data processing function."""
    # Simulate async operation
    await asyncio.sleep(1)
    return {"processed": True, "source": data_source}

async def async_run(config_args, printer=None) -> Any:
    """Async job implementation."""
    if printer:
        printer.start("Starting async job")

    tasks = []
    for source in config_args.data_sources.args:
        task = async_data_processor(source, **config_args.processing.kwargs)
        tasks.append(task)

    results = await asyncio.gather(*tasks)

    if printer:
        printer.stop(f"Processed {len(results)} sources")

    return results

def run(config_args, printer=None):
    """Sync wrapper for async job."""
    return asyncio.run(async_run(config_args, printer))
```

### Job Factories

```python
from typing import Type, Dict, Any

class JobFactory:
    """Factory for creating job instances."""

    _job_types: Dict[str, Type] = {}

    @classmethod
    def register(cls, name: str, job_class: Type):
        """Register a job type."""
        cls._job_types[name] = job_class

    @classmethod
    def create(cls, job_type: str, config_args, printer=None):
        """Create job instance."""
        if job_type not in cls._job_types:
            raise ValueError(f"Unknown job type: {job_type}")

        job_class = cls._job_types[job_type]
        return job_class(config_args, printer)

# Usage
class DataImportJob:
    def __init__(self, config_args, printer=None):
        self.config_args = config_args
        self.printer = printer

    def run(self):
        # Job implementation
        pass

JobFactory.register("data_import", DataImportJob)

def run(config_args, printer=None):
    """Factory-based job execution."""
    job_type = config_args.job_config.kwargs.get("type", "default")
    job = JobFactory.create(job_type, config_args, printer)
    return job.run()
```

## Plugin System

### Plugin Architecture

```python
from abc import ABC, abstractmethod
import importlib
from typing import List, Dict, Any

class Plugin(ABC):
    """Base plugin interface."""

    @abstractmethod
    def name(self) -> str:
        """Plugin name."""
        pass

    @abstractmethod
    def execute(self, data: Any, **kwargs) -> Any:
        """Execute plugin functionality."""
        pass

class PluginManager:
    """Manage and execute plugins."""

    def __init__(self):
        self._plugins: Dict[str, Plugin] = {}

    def register(self, plugin: Plugin):
        """Register a plugin."""
        self._plugins[plugin.name()] = plugin

    def execute_plugin(self, name: str, data: Any, **kwargs) -> Any:
        """Execute a specific plugin."""
        if name not in self._plugins:
            raise ValueError(f"Plugin not found: {name}")

        return self._plugins[name].execute(data, **kwargs)

    def load_plugins_from_config(self, plugin_config: Dict[str, str]):
        """Load plugins from configuration."""
        for name, module_path in plugin_config.items():
            module = importlib.import_module(module_path)
            plugin = module.create_plugin()
            self.register(plugin)

# Example plugin implementation
class DataValidationPlugin(Plugin):
    def name(self) -> str:
        return "data_validation"

    def execute(self, data: Any, **kwargs) -> Any:
        # Validation logic
        return {"valid": True, "errors": []}

def create_plugin():
    """Plugin factory function."""
    return DataValidationPlugin()
```

### Extensible Job System

```python
class ExtensibleJob:
    """Job with plugin support."""

    def __init__(self, config_args, printer=None):
        self.config_args = config_args
        self.printer = printer
        self.plugin_manager = PluginManager()

        # Load plugins from configuration
        if hasattr(config_args, 'plugins'):
            self.plugin_manager.load_plugins_from_config(
                config_args.plugins.kwargs
            )

    def run(self):
        """Execute job with plugin support."""
        data = self.load_data()

        # Execute plugins
        for plugin_name in self.config_args.pipeline.args:
            if self.printer:
                self.printer.message(f"Executing plugin: {plugin_name}")

            data = self.plugin_manager.execute_plugin(
                plugin_name, data, **self.config_args.plugin_config.kwargs
            )

        return data
```

## Custom CLI Commands

### Extending the CLI

```python
import click
from project_kit.cli import cli

@cli.command()
@click.argument('job_name')
@click.option('--schedule', help='Cron schedule expression')
@click.option('--env', default='default', help='Environment')
def schedule(job_name: str, schedule: str, env: str):
    """Schedule a job for recurring execution."""
    from crontab import CronTab

    cron = CronTab(user=True)
    job = cron.new(
        command=f'cd {os.getcwd()} && pixi run pkit job {job_name} --env {env}'
    )
    job.setall(schedule)
    cron.write()

    click.echo(f"Scheduled job '{job_name}' with schedule '{schedule}'")

@cli.command()
@click.argument('pattern')
def search_jobs(pattern: str):
    """Search for jobs matching pattern."""
    import glob
    import os

    job_files = glob.glob(f"jobs/**/*{pattern}*.py", recursive=True)

    click.echo(f"Jobs matching '{pattern}':")
    for job_file in job_files:
        job_name = os.path.splitext(job_file)[0].replace(os.sep, '.').replace('jobs.', '')
        click.echo(f"  {job_name}")
```

## Performance Optimization

### Caching Configuration

```python
import functools
from typing import Dict, Any

class CachedConfigHandler(ConfigHandler):
    """Configuration handler with caching."""

    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self._cache: Dict[str, Any] = {}

    @functools.lru_cache(maxsize=128)
    def get(self, key: str, default=None):
        """Cached configuration access."""
        return super().get(key, default)

    def invalidate_cache(self):
        """Clear configuration cache."""
        self.get.cache_clear()
        self._cache.clear()
```

### Parallel Job Execution

```python
import concurrent.futures
from typing import List, Dict, Any

class ParallelJobExecutor:
    """Execute multiple jobs in parallel."""

    def __init__(self, max_workers: int = 4):
        self.max_workers = max_workers

    def execute_jobs(self, job_configs: List[Dict[str, Any]]) -> List[Any]:
        """Execute jobs in parallel."""
        with concurrent.futures.ThreadPoolExecutor(max_workers=self.max_workers) as executor:
            futures = []

            for job_config in job_configs:
                future = executor.submit(self._execute_single_job, job_config)
                futures.append(future)

            results = []
            for future in concurrent.futures.as_completed(futures):
                result = future.result()
                results.append(result)

            return results

    def _execute_single_job(self, job_config: Dict[str, Any]) -> Any:
        """Execute a single job."""
        from project_kit.cli import run_job

        job_name = job_config['name']
        config_args = ConfigArgs(job_name, env=job_config.get('env'))

        return run_job(f"jobs.{job_name}", config_args)
```

## Monitoring and Observability

### Job Metrics Collection

```python
import time
import psutil
from typing import Dict, Any

class JobMetrics:
    """Collect job execution metrics."""

    def __init__(self):
        self.metrics: Dict[str, Any] = {}

    def start_job(self, job_name: str):
        """Start metrics collection for job."""
        self.metrics[job_name] = {
            'start_time': time.time(),
            'start_memory': psutil.virtual_memory().used,
            'start_cpu': psutil.cpu_percent()
        }

    def end_job(self, job_name: str, success: bool = True):
        """End metrics collection for job."""
        if job_name not in self.metrics:
            return

        metrics = self.metrics[job_name]
        metrics.update({
            'end_time': time.time(),
            'end_memory': psutil.virtual_memory().used,
            'end_cpu': psutil.cpu_percent(),
            'success': success
        })

        # Calculate derived metrics
        metrics['duration'] = metrics['end_time'] - metrics['start_time']
        metrics['memory_delta'] = metrics['end_memory'] - metrics['start_memory']

    def get_metrics(self, job_name: str) -> Dict[str, Any]:
        """Get metrics for job."""
        return self.metrics.get(job_name, {})

# Integration with jobs
def monitored_run(config_args, printer=None):
    """Run job with metrics collection."""
    metrics = JobMetrics()
    job_name = "example_job"

    metrics.start_job(job_name)

    try:
        # Your job logic here
        result = execute_job_logic(config_args, printer)
        metrics.end_job(job_name, success=True)
        return result

    except Exception as e:
        metrics.end_job(job_name, success=False)

        if printer:
            job_metrics = metrics.get_metrics(job_name)
            printer.message("Job Metrics",
                          duration=f"{job_metrics['duration']:.2f}s",
                          memory_used=f"{job_metrics['memory_delta']/1024/1024:.1f}MB")
        raise
```

### Distributed Job Execution

```python
import redis
import json
from typing import Any, Dict

class DistributedJobQueue:
    """Redis-based distributed job queue."""

    def __init__(self, redis_url: str = "redis://localhost:6379"):
        self.redis_client = redis.from_url(redis_url)
        self.queue_name = "pkit_jobs"

    def enqueue_job(self, job_name: str, config: Dict[str, Any], env: str = "default"):
        """Add job to queue."""
        job_data = {
            'job_name': job_name,
            'config': config,
            'env': env,
            'timestamp': time.time()
        }

        self.redis_client.lpush(self.queue_name, json.dumps(job_data))

    def dequeue_job(self, timeout: int = 10) -> Dict[str, Any]:
        """Get job from queue."""
        result = self.redis_client.brpop(self.queue_name, timeout=timeout)

        if result:
            _, job_data = result
            return json.loads(job_data)

        return None

    def worker_loop(self):
        """Worker loop for processing jobs."""
        while True:
            job_data = self.dequeue_job()

            if job_data:
                try:
                    self._execute_job(job_data)
                except Exception as e:
                    print(f"Job failed: {e}")

    def _execute_job(self, job_data: Dict[str, Any]):
        """Execute a job from queue."""
        from project_kit.cli import run_job

        job_name = job_data['job_name']
        env = job_data['env']

        config_args = ConfigArgs(job_name, env=env)
        run_job(f"jobs.{job_name}", config_args)
```

## Security Considerations

### Secure Configuration Management

```python
import os
from cryptography.fernet import Fernet

class SecureConfigHandler(ConfigHandler):
    """Configuration handler with encryption support."""

    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.encryption_key = os.getenv('PKIT_ENCRYPTION_KEY')
        if self.encryption_key:
            self.cipher = Fernet(self.encryption_key.encode())

    def get(self, key: str, default=None):
        """Get configuration with automatic decryption."""
        value = super().get(key, default)

        # Decrypt if value is encrypted
        if isinstance(value, str) and value.startswith('encrypted:'):
            if not self.encryption_key:
                raise ValueError("Encryption key not provided")

            encrypted_value = value[10:]  # Remove 'encrypted:' prefix
            decrypted = self.cipher.decrypt(encrypted_value.encode())
            return decrypted.decode()

        return value

    def encrypt_value(self, value: str) -> str:
        """Encrypt a configuration value."""
        if not self.encryption_key:
            raise ValueError("Encryption key not provided")

        encrypted = self.cipher.encrypt(value.encode())
        return f"encrypted:{encrypted.decode()}"
```

### Access Control

```python
import functools
from typing import List, Callable

def require_permissions(required_permissions: List[str]):
    """Decorator to enforce job permissions."""
    def decorator(func: Callable):
        @functools.wraps(func)
        def wrapper(config_args, printer=None):
            # Check user permissions
            user_permissions = get_user_permissions()

            for permission in required_permissions:
                if permission not in user_permissions:
                    raise PermissionError(f"Missing required permission: {permission}")

            return func(config_args, printer)
        return wrapper
    return decorator

def get_user_permissions() -> List[str]:
    """Get current user permissions."""
    # Implementation depends on your auth system
    return ["data_read", "data_write", "model_train"]

# Usage
@require_permissions(["data_write", "model_train"])
def run(config_args, printer=None):
    """Secure job requiring specific permissions."""
    # Job implementation
    pass
```

This completes the comprehensive advanced topics documentation for Project Kit.