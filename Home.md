# Project Kit Documentation

License: CC-BY-4.0

This directory contains comprehensive documentation for Project Kit (PKIT).

## Documentation Structure

- **[Getting Started](getting-started.md)** - Installation, initialization, and first steps
- **[Configuration Guide](configuration.md)** - Complete configuration management reference
- **[Job System](jobs.md)** - Job creation, execution, and management
- **[CLI Reference](cli.md)** - Command-line interface documentation
- **[API Reference](api.md)** - Complete class and method documentation
- **[Examples](examples.md)** - Detailed usage examples and patterns
- **[Advanced Topics](advanced.md)** - Complex configurations and use cases

## Quick Reference

### Core Classes

- **ConfigHandler** - Main configuration and constants management
- **ConfigArgs** - Job-specific configuration loading
- **Printer** - Professional output and logging
- **Timer** - Timing utilities

### Key Files

- `.pkit` - Project configuration file (required at project root)
- `config/config.yaml` - Main configuration
- `config/{env}.yaml` - Environment-specific overrides
- `config/args/{job}.yaml` - Job-specific configurations
- `{package}/constants.py` - Protected constants

### Common Commands

```bash
# Initialize project
pixi run pkit init --log_dir logs --package your_package

# Run jobs
pixi run pkit job job_name
pixi run pkit job job_name --env prod
pixi run pkit job job1 job2 job3
```

## Support

- See [pkit_example/](../pkit_example/) for working examples
- Check [CLAUDE.md](../claude/CLAUDE.md) for development guidelines
- Review session logs in [claude/session_logs/](../claude/session_logs/) for implementation history