# LLM Engineering

Day 1 notebook for learning LLM APIs using the Groq free API with an OpenAI-compatible client.

## Setup

```powershell
uv sync
```

Create a `.env` file in the project root:

```env
GROQ_API_KEY=gsk_your_groq_api_key_here
```

Open `week1/day1.ipynb`, select the project `.venv` kernel, then run the notebook from the top.

## Notes

- The real `.env` file is ignored by Git so API keys are not uploaded.
- The notebook uses `base_url="https://api.groq.com/openai/v1"` with the `openai` Python package.
- Comments are written in English plus Roman Urdu for easier learning.
