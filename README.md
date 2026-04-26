# Week 1 AI Teaching Repo

![Voyage](assets/voyage.jpg)

This repo is a focused Week 1 learning path for teaching core LLM engineering ideas in a simple, hands-on way. It keeps the existing package setup intact while trimming the material down to the notebooks, guides, and setup notes needed for the first week.

## What is in this repo

- `week1/` for the main labs, exercise, and helper code
- `guides/` for supporting notes on notebooks, git, APIs, debugging, and project setup
- `setup/` for environment setup and troubleshooting
- `requirements.txt`, `pyproject.toml`, `environment.yml`, and `uv.lock` for dependency management

## Prerequisites

Before you start, make sure you have:

- Git
- Python 3.11 or 3.12 recommended
- An editor such as Cursor or VS Code
- Optional: Ollama if you want to run a local model
- Optional: an OpenAI API key if you want to use hosted models

## 1. Download the repo

If this repo is hosted on GitHub, clone it with:

```bash
git clone <your-repo-url> teaching
cd teaching
```

If you already downloaded it as a zip, extract it and open a terminal in the project folder.

## 2. Install packages

The recommended path is `uv`.

First install `uv`:

https://docs.astral.sh/uv/getting-started/installation/

Then install the repo dependencies:

```bash
uv sync
```

This will create the local environment and install the packages from `pyproject.toml` and `uv.lock`.

### Fallback: pip and venv

If you do not want to use `uv`, you can use standard Python tools:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

On Windows PowerShell, activate with:

```powershell
.venv\\Scripts\\Activate.ps1
```

## 3. Optional environment variables

If you want to use hosted models, create a `.env` file in the project root:

```env
OPENAI_API_KEY=your_key_here
GOOGLE_API_KEY=your_key_here
ANTHROPIC_API_KEY=your_key_here
HF_TOKEN=your_token_here
```

You only need the keys for the providers you actually plan to use.

## 4. Optional local-model setup with Ollama

If you want a free local option:

1. Install Ollama from https://ollama.com
2. Run:

```bash
ollama run llama3.2
```

That gives you a local model path for the Week 1 labs.


## 5. Start with Week 1

Recommended order:

1. `week1/day1.ipynb`
2. `week1/day2.ipynb`
3. `week1/day4.ipynb`
4. `week1/day5.ipynb`
5. `week1/week1 EXERCISE.ipynb`

Run notebook cells from top to bottom.

## Repo structure

- `week1/day1.ipynb`: first summarization lab
- `week1/day2.ipynb`: follow-up lab
- `week1/day4.ipynb`: supporting lab
- `week1/day5.ipynb`: brochure/content-generation workflow
- `week1/week1 EXERCISE.ipynb`: end-of-week practice
- `week1/scraper.py`: helper functions for scraping
- `week1/solution.py`: local-model summarizer example

## Troubleshooting

If something is not working:

- Check that the notebook kernel is using the right environment
- Confirm your `.env` file is in the project root if you are using API keys
- Make sure Ollama is running if you are using the local-model path
- Use [setup/SETUP-new.md](setup/SETUP-new.md) for the full setup flow
- Use [setup/troubleshooting.ipynb](setup/troubleshooting.ipynb) and [setup/diagnostics.ipynb](setup/diagnostics.ipynb) for debugging

## Notes on cost

OpenAI is optional for Week 1. If you prefer not to use paid APIs, use Ollama where the notebooks mention a local-model option.

## Teaching intent

The goal here is to make the material easy to teach, remix, and explain in your own voice. Run the notebooks, change the examples, and adapt the exercises for your own audience.
