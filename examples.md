# Examples

License: CC-BY-4.0

Comprehensive examples demonstrating Project Kit usage patterns and best practices.

## Quick Examples

### Basic Data Processing Job

```python
# jobs/process_data.py
def run(config_args, printer=None):
    if printer:
        printer.start("Processing data")

    data = load_data(*config_args.load_data.args, **config_args.load_data.kwargs)
    result = process(*config_args.process.args, **config_args.process.kwargs)
    save_data(result, *config_args.save_data.args, **config_args.save_data.kwargs)

    if printer:
        printer.stop(f"Processed {len(result)} records")
```

```yaml
# config/args/process_data.yaml
load_data:
  args: ["input.csv"]
  kwargs:
    encoding: "utf-8"

process:
  method: "clean"
  remove_duplicates: true

save_data:
  args: ["output.csv"]
```

### Configuration with Environment Overrides

```yaml
# config/config.yaml
database:
  host: "localhost"
  port: 5432
  name: "myapp"

# config/prod.yaml
database:
  host: "prod-db.company.com"
  name: "myapp_prod"
```

```python
# Usage
from project_kit.config_handler import ConfigHandler

ch = ConfigHandler(env="prod")
print(ch.database.host)  # "prod-db.company.com"
```

## Complete Examples

### Data Pipeline with Error Handling

```python
# jobs/data_pipeline.py
"""
Robust Data Pipeline

Processes data with comprehensive error handling and logging.

License: CC-BY-4.0
"""

import logging
from pathlib import Path
from typing import Optional, Dict, Any

def validate_input(file_path: str) -> bool:
    """Validate input file exists and is readable."""
    path = Path(file_path)
    return path.exists() and path.is_file()

def extract_data(source_file: str, **kwargs) -> Dict[str, Any]:
    """Extract data from source file."""
    if not validate_input(source_file):
        raise FileNotFoundError(f"Source file not found: {source_file}")

    # Extraction logic here
    return {"data": [], "metadata": {"rows": 0, "columns": []}}

def transform_data(data: Dict[str, Any], rules_file: str = None, **kwargs) -> Dict[str, Any]:
    """Transform data according to rules."""
    # Transformation logic here
    return {"data": [], "metadata": {"transformed_rows": 0}}

def load_data(data: Dict[str, Any], target_file: str, **kwargs) -> bool:
    """Load transformed data to target."""
    # Loading logic here
    return True

def run(config_args, printer: Optional = None) -> bool:
    """
    Execute complete data pipeline.

    Returns:
        bool: True if successful, False if failed
    """
    logger = logging.getLogger(__name__)

    if printer:
        printer.start("Data Pipeline Execution")

    try:
        # Extract
        if printer:
            printer.message("Step 1: Extracting data")

        extracted = extract_data(*config_args.extract.args, **config_args.extract.kwargs)

        if printer:
            printer.message("Extraction complete", rows=extracted["metadata"]["rows"])

        # Transform
        if printer:
            printer.message("Step 2: Transforming data")

        transformed = transform_data(extracted, *config_args.transform.args, **config_args.transform.kwargs)

        if printer:
            printer.message("Transformation complete",
                           transformed_rows=transformed["metadata"]["transformed_rows"])

        # Load
        if printer:
            printer.message("Step 3: Loading data")

        success = load_data(transformed, *config_args.load.args, **config_args.load.kwargs)

        if success and printer:
            printer.stop("Pipeline completed successfully")

        return success

    except Exception as e:
        logger.error(f"Pipeline failed: {str(e)}")

        if printer:
            printer.message("ERROR", error=str(e), div="*")
            printer.stop("Pipeline failed")

        return False
```

```yaml
# config/args/data_pipeline.yaml
extract:
  args: ["data/input.csv"]
  kwargs:
    encoding: "utf-8"
    delimiter: ","

transform:
  kwargs:
    rules_file: "config/transform_rules.yaml"
    apply_validation: true

load:
  args: ["data/output.parquet"]
  kwargs:
    compression: "snappy"
    index: false
```

### Machine Learning Workflow

```python
# jobs/ml/train_model.py
"""
Machine Learning Model Training

Train and evaluate ML models with configurable parameters.

License: CC-BY-4.0
"""

import joblib
from pathlib import Path
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import classification_report

def load_training_data(data_path: str, target_column: str = "target"):
    """Load training data from file."""
    # Data loading logic
    return X, y

def prepare_features(X, feature_config: dict):
    """Prepare features according to configuration."""
    # Feature preparation logic
    return X_prepared

def train_model(X, y, model_config: dict):
    """Train model with given configuration."""
    model = RandomForestClassifier(**model_config)
    model.fit(X, y)
    return model

def evaluate_model(model, X_test, y_test):
    """Evaluate trained model."""
    y_pred = model.predict(X_test)
    return classification_report(y_test, y_pred)

def save_model(model, model_path: str, metadata: dict = None):
    """Save trained model and metadata."""
    joblib.dump(model, model_path)

    if metadata:
        metadata_path = Path(model_path).with_suffix('.json')
        import json
        with open(metadata_path, 'w') as f:
            json.dump(metadata, f, indent=2)

def run(config_args, printer=None):
    """Execute ML training pipeline."""
    if printer:
        printer.start("ML Model Training")

    # Load data
    if printer:
        printer.message("Loading training data")

    X, y = load_training_data(*config_args.load_data.args, **config_args.load_data.kwargs)

    # Prepare features
    if printer:
        printer.message("Preparing features", samples=len(X))

    X_prepared = prepare_features(X, config_args.feature_config.kwargs)

    # Split data
    X_train, X_test, y_train, y_test = train_test_split(
        X_prepared, y, *config_args.data_split.args, **config_args.data_split.kwargs
    )

    # Train model
    if printer:
        printer.message("Training model", training_samples=len(X_train))

    model = train_model(X_train, y_train, config_args.model_config.kwargs)

    # Evaluate
    if printer:
        printer.message("Evaluating model", test_samples=len(X_test))

    report = evaluate_model(model, X_test, y_test)

    # Save model
    save_model(model, *config_args.save_model.args,
               metadata={"evaluation": report, "features": X_prepared.columns.tolist()})

    if printer:
        printer.message("Model saved", path=config_args.save_model.args[0])
        printer.stop("Training completed")
```

```yaml
# config/args/ml/train_model.yaml
load_data:
  args: ["data/training.csv"]
  kwargs:
    target_column: "label"

feature_config:
  scaling: "standard"
  selection: "best"
  n_features: 100

data_split:
  kwargs:
    test_size: 0.2
    random_state: 42
    stratify: true

model_config:
  n_estimators: 100
  max_depth: 10
  random_state: 42

save_model:
  args: ["models/classifier.joblib"]
```

### Notebook Integration Example

```python
# notebooks/data_analysis.ipynb
"""
Data Analysis Notebook

Example of using Project Kit in Jupyter notebooks.
"""

# Cell 1: Setup
from project_kit.config_handler import ConfigArgs, ConfigHandler
from project_kit.printer import Printer
import pandas as pd
import matplotlib.pyplot as plt

# Load configuration
ch = ConfigHandler(env="dev")
ca = ConfigArgs("data_analysis")

# Setup printer for notebook output
printer = Printer(header="Data Analysis")
printer.start("Beginning analysis")

# Cell 2: Load Data
data_file = ch.get("data.input_file", "data/default.csv")
df = pd.read_csv(data_file, *ca.load_data.args, **ca.load_data.kwargs)

printer.message("Data loaded", rows=len(df), columns=len(df.columns))

# Cell 3: Analysis
analysis_config = ca.analysis.kwargs
results = {}

if analysis_config.get("compute_stats", True):
    results["stats"] = df.describe()

if analysis_config.get("correlation_analysis", False):
    results["correlation"] = df.corr()

printer.message("Analysis complete", analyses=len(results))

# Cell 4: Visualization
plot_config = ca.plotting.kwargs
fig, axes = plt.subplots(figsize=plot_config.get("figsize", (12, 8)))

# Create plots based on configuration
for plot_type in plot_config.get("plot_types", ["histogram"]):
    if plot_type == "histogram":
        df.hist(ax=axes)
    elif plot_type == "scatter":
        df.plot.scatter(x=plot_config["x_col"], y=plot_config["y_col"], ax=axes)

plt.tight_layout()
plt.show()

printer.stop("Analysis notebook completed")
```

```yaml
# config/args/data_analysis.yaml
load_data:
  kwargs:
    index_col: 0
    parse_dates: true

analysis:
  compute_stats: true
  correlation_analysis: true
  outlier_detection: false

plotting:
  figsize: [15, 10]
  plot_types: ["histogram", "scatter"]
  x_col: "feature1"
  y_col: "target"
```

## Integration Examples

### CI/CD Pipeline Integration

```yaml
# .github/workflows/data-pipeline.yml
name: Data Pipeline

on:
  schedule:
    - cron: '0 2 * * *'  # Daily at 2 AM
  workflow_dispatch:

jobs:
  run-etl:
    runs-on: ubuntu-latest
    environment: production

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Setup Pixi
        uses: prefix-dev/setup-pixi@v0.3.0

      - name: Validate configuration
        run: |
          export ENVIRONMENT=prod
          pixi run pkit job etl_pipeline --dry_run

      - name: Run ETL pipeline
        run: |
          export ENVIRONMENT=prod
          pixi run pkit job extract transform load validate

      - name: Run data quality checks
        run: |
          export ENVIRONMENT=prod
          pixi run pkit job data_quality_check

      - name: Notify on failure
        if: failure()
        run: |
          pixi run pkit job send_alert --env prod
```

### Docker Integration

```dockerfile
# Dockerfile
FROM condaforge/mambaforge:latest

WORKDIR /app

# Copy project files
COPY . .

# Install pixi
RUN curl -fsSL https://pixi.sh/install.sh | bash
ENV PATH="/root/.pixi/bin:$PATH"

# Install dependencies
RUN pixi install

# Default command
CMD ["pixi", "run", "pkit", "job", "default_pipeline"]
```

```yaml
# docker-compose.yml
version: '3.8'

services:
  data-pipeline:
    build: .
    environment:
      - ENVIRONMENT=prod
    volumes:
      - ./data:/app/data
      - ./logs:/app/logs
    command: pixi run pkit job daily_pipeline

  model-training:
    build: .
    environment:
      - ENVIRONMENT=prod
    volumes:
      - ./data:/app/data
      - ./models:/app/models
    command: pixi run pkit job ml.train_model
```

### Flask Web Application Integration

```python
# app.py
from flask import Flask, request, jsonify
from project_kit.config_handler import ConfigHandler, ConfigArgs
import threading
import queue

app = Flask(__name__)
ch = ConfigHandler(env="prod")

# Job execution queue
job_queue = queue.Queue()
results = {}

def job_worker():
    """Background worker for job execution."""
    while True:
        job_id, job_name = job_queue.get()
        try:
            ca = ConfigArgs(job_name)
            # Execute job (simplified)
            results[job_id] = {"status": "completed", "result": "success"}
        except Exception as e:
            results[job_id] = {"status": "failed", "error": str(e)}
        job_queue.task_done()

# Start background worker
threading.Thread(target=job_worker, daemon=True).start()

@app.route('/jobs', methods=['POST'])
def submit_job():
    """Submit a job for execution."""
    data = request.json
    job_name = data.get('job_name')
    job_id = data.get('job_id', f"job_{len(results)}")

    job_queue.put((job_id, job_name))
    return jsonify({"job_id": job_id, "status": "submitted"})

@app.route('/jobs/<job_id>', methods=['GET'])
def get_job_status(job_id):
    """Get job execution status."""
    return jsonify(results.get(job_id, {"status": "not_found"}))

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=ch.get('web.port', 5000))
```

## Testing Examples

### Unit Testing Jobs

```python
# tests/test_data_pipeline.py
import unittest
from unittest.mock import Mock, patch
from project_kit.config_handler import ConfigArgs
from jobs.data_pipeline import run, extract_data, transform_data

class TestDataPipeline(unittest.TestCase):

    def setUp(self):
        """Set up test fixtures."""
        self.mock_config_args = Mock()
        self.mock_config_args.extract.args = ["test_input.csv"]
        self.mock_config_args.extract.kwargs = {"encoding": "utf-8"}
        self.mock_config_args.transform.args = []
        self.mock_config_args.transform.kwargs = {"method": "test"}
        self.mock_config_args.load.args = ["test_output.csv"]
        self.mock_config_args.load.kwargs = {}

        self.mock_printer = Mock()

    def test_extract_data_success(self):
        """Test successful data extraction."""
        with patch('jobs.data_pipeline.validate_input', return_value=True):
            result = extract_data("test_file.csv")
            self.assertIn("data", result)
            self.assertIn("metadata", result)

    def test_extract_data_file_not_found(self):
        """Test extraction with missing file."""
        with patch('jobs.data_pipeline.validate_input', return_value=False):
            with self.assertRaises(FileNotFoundError):
                extract_data("missing_file.csv")

    def test_full_pipeline_success(self):
        """Test complete pipeline execution."""
        with patch('jobs.data_pipeline.extract_data') as mock_extract, \
             patch('jobs.data_pipeline.transform_data') as mock_transform, \
             patch('jobs.data_pipeline.load_data', return_value=True) as mock_load:

            mock_extract.return_value = {"data": [], "metadata": {"rows": 100}}
            mock_transform.return_value = {"data": [], "metadata": {"transformed_rows": 95}}

            result = run(self.mock_config_args, self.mock_printer)

            self.assertTrue(result)
            mock_extract.assert_called_once()
            mock_transform.assert_called_once()
            mock_load.assert_called_once()
```

### Integration Testing

```python
# tests/test_integration.py
import tempfile
import os
from pathlib import Path
from project_kit.config_handler import ConfigArgs, ConfigHandler

class TestIntegration(unittest.TestCase):

    def setUp(self):
        """Create temporary configuration for testing."""
        self.temp_dir = tempfile.mkdtemp()
        self.config_dir = Path(self.temp_dir) / "config"
        self.config_dir.mkdir()

        # Create test configuration files
        (self.config_dir / "config.yaml").write_text("""
        database:
          host: "test-db"
          port: 5432
        """)

        (self.config_dir / "test.yaml").write_text("""
        database:
          name: "test_db"
        """)

        args_dir = self.config_dir / "args"
        args_dir.mkdir()

        (args_dir / "test_job.yaml").write_text("""
        process_data:
          args: ["input.csv"]
          kwargs:
            output: "output.csv"
        """)

    def test_config_handler_integration(self):
        """Test ConfigHandler with test configuration."""
        ch = ConfigHandler(env="test", config_dir=str(self.config_dir))

        self.assertEqual(ch.database.host, "test-db")
        self.assertEqual(ch.database.name, "test_db")

    def test_config_args_integration(self):
        """Test ConfigArgs with test configuration."""
        ca = ConfigArgs("test_job", env="test", config_dir=str(self.config_dir))

        self.assertEqual(ca.process_data.args, ["input.csv"])
        self.assertEqual(ca.process_data.kwargs["output"], "output.csv")

    def tearDown(self):
        """Clean up temporary files."""
        import shutil
        shutil.rmtree(self.temp_dir)
```

## Best Practices Examples

### Modular Job Design

```python
# jobs/etl/base.py
"""
Base ETL Components

Reusable components for ETL jobs.

License: CC-BY-4.0
"""

from abc import ABC, abstractmethod
from typing import Any, Dict, Optional

class ETLStep(ABC):
    """Base class for ETL steps."""

    def __init__(self, config: Dict[str, Any], printer: Optional = None):
        self.config = config
        self.printer = printer

    @abstractmethod
    def execute(self) -> Any:
        """Execute the ETL step."""
        pass

    def log(self, message: str, **kwargs):
        """Log message if printer available."""
        if self.printer:
            self.printer.message(message, **kwargs)

class Extractor(ETLStep):
    """Base extractor class."""

    def execute(self) -> Dict[str, Any]:
        self.log("Starting extraction")
        data = self._extract()
        self.log("Extraction complete", records=len(data))
        return data

    @abstractmethod
    def _extract(self) -> Dict[str, Any]:
        pass

class CSVExtractor(Extractor):
    """CSV file extractor."""

    def _extract(self) -> Dict[str, Any]:
        import pandas as pd
        df = pd.read_csv(self.config["file_path"], **self.config.get("options", {}))
        return {"data": df, "metadata": {"rows": len(df), "columns": list(df.columns)}}
```

```python
# jobs/etl/extract.py
from jobs.etl.base import CSVExtractor

def run(config_args, printer=None):
    """Modular extraction job."""
    extractor = CSVExtractor(config_args.extract.kwargs, printer)
    result = extractor.execute()

    # Save extraction metadata
    if hasattr(config_args, 'save_metadata'):
        import json
        with open(config_args.save_metadata.args[0], 'w') as f:
            json.dump(result["metadata"], f)

    return result
```

This completes the comprehensive documentation for Project Kit!