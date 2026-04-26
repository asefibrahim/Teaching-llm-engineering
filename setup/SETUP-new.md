# Setup Instructions

These are the recommended setup steps for this Week 1 repo on PC, Mac, and Linux using `uv` and Cursor or VS Code.

## Step 1: Get the project locally

1. Install Git if needed:
   - Windows: https://git-scm.com/download/win
   - Mac: `git --version` usually prompts you if missing
   - Linux: install from your distro package manager
2. Clone your repo:

`git clone <your-repo-url> teaching`

3. Move into the project:

`cd teaching`

## Step 2: Install `uv`

Install `uv` using the official guide:

https://docs.astral.sh/uv/getting-started/installation/

Then confirm it works:

`uv --version`

## Step 3: Install dependencies

From the project root, run:

`uv sync`

This keeps the package set aligned with `pyproject.toml` and `uv.lock`.

## Step 4: Optional `.env` file

If you plan to use OpenAI or Gemini in Week 1, create a `.env` file in the project root:

```env
OPENAI_API_KEY=your_key_here
GOOGLE_API_KEY=your_key_here
ANTHROPIC_API_KEY=your_key_here
HF_TOKEN=your_token_here
```

You only need the keys for the providers you actually use.

## Step 5: Open the notebooks

1. Open the `teaching` folder in Cursor, VS Code, or Jupyter Lab.
2. Open `week1/day1.ipynb`.
3. Select the `.venv` kernel created by `uv sync`.

## Optional local-model setup with Ollama

If you want a free local option for the first labs:

1. Install Ollama from https://ollama.com
2. Run `ollama run llama3.2`
3. Follow the Ollama notes in the Week 1 notebooks and guides

## Troubleshooting

- If imports fail, make sure the notebook kernel points at the repo `.venv`.
- If API calls fail, confirm your `.env` file is saved in the project root.
- If setup still feels off, use [troubleshooting.ipynb](troubleshooting.ipynb) and [diagnostics.ipynb](diagnostics.ipynb).
