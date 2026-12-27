# I2DS 26/27

The repository holds the exercises of Introduction to Data Science for the
2026/27 academic year, together with the environment they run in. The
environment is defined by `pyproject.toml` and `uv.lock`, and every exercise has
been run on exactly the package versions that `uv.lock` pins.

## Setup

The setup takes a few minutes and is done once. It needs internet access, and
so does the first run of an exercise that downloads its data. The exercises
otherwise run offline.

1. Clone the repository and enter it.

   ```sh
   git clone https://github.com/peshevskidimitar/I2DS-26-27.git
   cd I2DS-26-27
   ```

2. Install [uv](https://docs.astral.sh/uv/), which installs Python and the
   packages. On macOS and Linux, run this command in a terminal:

   ```sh
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```

   On Windows, run this command in PowerShell:

   ```powershell
   powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
   ```

   Open a new terminal afterwards, so that the `uv` command is found.

3. On macOS, install the Xcode command line tools and the OpenMP runtime. On
   Windows and Linux, skip this step.

   On macOS, `uv sync` compiles llama-cpp-python from its source, and the
   compiler comes with the Xcode command line tools. The command below opens a
   window that asks for confirmation, or reports that the tools are already
   installed.

   ```sh
   xcode-select --install
   ```

   LightGBM and XGBoost need the OpenMP runtime, which
   [Homebrew](https://brew.sh) installs. Install Homebrew first if the `brew`
   command is not found.

   ```sh
   brew install libomp
   ```

4. Create the environment in the repository root. The command downloads Python
   3.12 if the machine does not have it, and it installs the packages into a
   `.venv` directory inside the repository.

   ```sh
   uv sync
   ```

5. Install the browser that the exercises drive.

   ```sh
   uv run playwright install chromium
   ```

   On Linux, Chromium also needs system libraries. If the browser check below
   reports a missing library, run `uv run playwright install-deps chromium`,
   which asks for an administrator password.

6. Check the setup by running `environment/verify.ipynb` from top to bottom, as
   described below. Every cell prints what it confirmed, and the machine is
   ready when all of them pass.

7. Download the four pretrained models that Exercise 10 loads. The exercise
   reads them from the Hugging Face cache of the machine and does not download
   them itself. No account is needed.

   ```sh
   uv run hf download distilbert/distilbert-base-uncased --include "*.json" --include "*.txt" --include "*.safetensors"
   uv run hf download distilbert/distilgpt2 --include "*.json" --include "*.txt" --include "*.safetensors"
   uv run hf download google-t5/t5-small --include "*.json" --include "*.model" --include "*.safetensors"
   uv run hf download sentence-transformers/all-MiniLM-L6-v2 --include "*.json" --include "*.txt" --include "*.safetensors"
   ```

## Opening the Notebooks

An exercise notebook reads its data from the `data` directory beside it, so open
it in place rather than copying it elsewhere.

- **JupyterLab.** Run `uv run jupyter lab` in the repository root and open a
  notebook from the file browser.
- **Visual Studio Code.** Open the repository folder, open a notebook, choose
  Select Kernel, and pick the Python environment in `.venv`.

## Exercises

Each auditory exercise has a folder under `auditory` that holds its notebook,
its deck, and the data both of them use.

| Exercise | Notebook | Deck |
| --- | --- | --- |
| 1. Data Gathering and Exploratory Analysis | [notebook.ipynb](auditory/01-data-gathering-and-exploratory-analysis/notebook.ipynb) | [slides.pdf](auditory/01-data-gathering-and-exploratory-analysis/slides.pdf) |
| 2. Statistical Inference | [notebook.ipynb](auditory/02-statistical-inference/notebook.ipynb) | [slides.pdf](auditory/02-statistical-inference/slides.pdf) |
| 3. Data Preparation | [notebook.ipynb](auditory/03-data-preparation/notebook.ipynb) | [slides.pdf](auditory/03-data-preparation/slides.pdf) |
| 4. Regression, Regularization and Baselines | [notebook.ipynb](auditory/04-regression-regularization-and-baselines/notebook.ipynb) | [slides.pdf](auditory/04-regression-regularization-and-baselines/slides.pdf) |
| 5. Classification, Evaluation and Pipelines | [notebook.ipynb](auditory/05-classification-evaluation-and-pipelines/notebook.ipynb) | [slides.pdf](auditory/05-classification-evaluation-and-pipelines/slides.pdf) |
| 6. Trees and Ensembles | [notebook.ipynb](auditory/06-trees-and-ensembles/notebook.ipynb) | [slides.pdf](auditory/06-trees-and-ensembles/slides.pdf) |
| 7. Neural Networks in PyTorch | [notebook.ipynb](auditory/07-neural-networks-in-pytorch/notebook.ipynb) | [slides.pdf](auditory/07-neural-networks-in-pytorch/slides.pdf) |
| 8. Convolutional Networks and Forecasting | [notebook.ipynb](auditory/08-convolutional-networks-and-forecasting/notebook.ipynb) | [slides.pdf](auditory/08-convolutional-networks-and-forecasting/slides.pdf) |
| 9. Unsupervised Learning | [notebook.ipynb](auditory/09-unsupervised-learning/notebook.ipynb) | [slides.pdf](auditory/09-unsupervised-learning/slides.pdf) |
| 10. NLP With Transformers | [notebook.ipynb](auditory/10-nlp-with-transformers/notebook.ipynb) | [slides.pdf](auditory/10-nlp-with-transformers/slides.pdf) |

## Updating

New exercises are added during the semester. Run `git pull` to receive them,
and then run `uv sync` again, because an exercise may add a package.
