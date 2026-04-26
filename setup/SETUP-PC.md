# Setup for Windows

This is a Windows-focused setup path for the Week 1 repo.

## Recommended path

Use [SETUP-new.md](SETUP-new.md) if possible. It is the simplest and most reliable approach.

## Legacy local environment option

If you prefer a manual environment:

1. Open PowerShell.
2. Go to the project root:

`cd C:\path\to\teaching`

3. Create a virtual environment:

`python -m venv llms`

4. Activate it:

`llms\Scripts\activate`

5. Install dependencies:

`python -m pip install --upgrade pip`

`pip install -r requirements.txt`

6. Start Jupyter Lab:

`jupyter lab`

7. Open `week1/day1.ipynb`.

## Optional API keys

Create a `.env` file in the project root if you want to use hosted models:

```env
OPENAI_API_KEY=your_key_here
GOOGLE_API_KEY=your_key_here
```

## Optional Ollama setup

Install Ollama from https://ollama.com and run:

`ollama run llama3.2`

That gives you a local model option for Week 1 without paid APIs.
