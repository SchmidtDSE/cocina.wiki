# Cocina Documentation

License: CC-BY-4.0

This directory contains comprehensive documentation for Cocina (cocina).

## Documentation Structure

- **[Getting Started](getting-started)** - Installation, initialization, and first steps
- **[Configuration Guide](configuration)** - Complete configuration management reference
- **[Job System](jobs)** - Job creation, execution, and management
- **[CLI Reference](cli)** - Command-line interface documentation
- **[API Reference](api)** - Complete class and method documentation
- **[Examples](examples)** - Detailed usage examples and patterns
- **[Advanced Topics](advanced)** - Complex configurations and use cases

## Quick Reference

### Core Classes

- **ConfigHandler** - Main configuration and constants management
- **ConfigArgs** - Job-specific configuration loading
- **Printer** - Professional output and logging
- **Timer** - Timing utilities

### Key Files

- `.cocina` - Project configuration file (required at project root)
- `config/config.yaml` - Main configuration
- `config/{env}.yaml` - Environment-specific overrides
- `config/args/{job}.yaml` - Job-specific configurations
- `{package}/constants.py` - Protected constants

### Common Commands

```bash
# Initialize project
pixi run cocina init --log_dir logs --package your_package

# Run jobs
pixi run cocina job job_name
pixi run cocina job job_name --env prod
pixi run cocina job job1 job2 job3
```

## Support

- See [cocina_example/](../cocina_example/) for working examples
- Check [CLAUDE.md](../claude/CLAUDE.md) for development guidelines
- Review session logs in [claude/session_logs/](../claude/session_logs/) for implementation history