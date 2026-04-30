# CRS-Eraser

## Environment Setup

We recommend using a **Python 3.12** virtual environment to ensure compatibility and isolation of dependencies.

### 1. Create and Activate Virtual Environment

Using `venv`:

```bash
python -m venv venv

# Activate the environment (Linux/macOS)
source venv/bin/activate

# Or on Windows
venv\Scripts\activate
```

Using `conda`:

```bash
conda create -n <env_name> python=3.12
conda activate <env_name>
```

### 2. Install Dependencies

After activating the virtual environment, install all required packages via:

```bash
pip install -r requirements.txt
```

## Dataset Download

To run the partitioning or federated unlearning tasks, please download and extract the required datasets using the link below:

[Download link](https://drive.google.com/file/d/1VNWU6d1SRcrucAxQdDcFxRALmVQge2TJ/view)

After downloading and extracting the archive, the directory structure should be:

```
data/
├─ conceptnet/
├─ hredial/
├─ htgredial/
├─ opendialkg/
└─ durecdial/
```

* Place the extracted `data/` directory at the root of the project.
* All supported datasets (`opendialkg`, `durecdial`, `hredial`, `htgredial`) must exist in this structure for the pipeline to run correctly.
* The `conceptnet/` directory may be required for certain knowledge-grounded models or features.

## Usage

This script provides a unified entry point for two tasks: **data partitioning** and **federated unlearning**. Task selection and core configurations are determined by the provided YAML config file, while additional runtime parameters can be overridden via command-line arguments.

### Supported Datasets

* `opendialkg`
* `durecdial`
* `hredial`
* `htgredial`

### Basic Usage

```bash
python main.py --config path/to/config.yaml [additional arguments]
```

### Required Argument

* `--config`:
  Path to the YAML configuration file.
  *Type: `str`*

### Optional Arguments

| Argument           | Type    | Description                                                               |
| ------------------ | ------- | ------------------------------------------------------------------------- |
| `--model`          | `str`   | Model name to be used in the unlearning phase.                            |
| `--dataset`        | `str`   | Dataset name. Must be one of the supported datasets listed above.         |
| `--methon`         | `str`   | Unlearning sample selection method (note: 'methon' appears to be a typo). |
| `--n_client`       | `int`   | Number of clients for partitioning or federated learning.                 |
| `--embedding_dim`  | `int`   | Embedding dimension of the model (if applicable).                         |
| `--aggregate_rate` | `float` | Aggregation rate used during federated training.                          |

> Note: Boolean flags like `--unlearning` must be passed with a value (e.g., `--unlearning True`) due to Python's argparse behavior.

### Task Behavior

The script dispatches execution based on the `"task"` field specified in the YAML config file:

* `"partition"` → runs the data partitioning pipeline via `PartitionWorker`
* `"unlearning"` → runs the federated unlearning pipeline via `FedUnlWorker`

### Example Commands

**Partition Task Example**

```bash
python main.py --config config/partition_config.yaml --dataset opendialkg --n_client 10
```

**Unlearning Task Example**

```bash
python main.py --config config/unlearning_config.yaml \
  --model hycorec \
  --dataset opendialkg \
  --methon random \
  --n_client 8 \
  --embedding_dim 128 \
  --aggregate_rate 0.5
```
