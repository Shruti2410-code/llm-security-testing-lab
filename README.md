# LLM Security Testing Lab

A beginner-friendly Python project exploring security risks in Large Language Model (LLM) applications.

## Objective

To understand and experiment with direct prompt injection attacks and evaluate how an LLM responds to malicious instructions.

## Technologies
- Python
- Google Gemini API
- Google GenAI SDK
- python-dotenv

## Experiments

1. Direct prompt injection
2. System instruction reinforcement
3. Baseline vs. hardened instruction comparison
4. Detection of simulated sensitive information disclosure

## Security Concepts Explored

- Prompt Injection
- Sensitive Information Disclosure
- Trusted vs. untrusted inputs
- Output validation
- Layered security controls

## Project Structure

- `main.py` – Executes prompt injection experiments.
- `results.md` – Stores experiment observations.
- `requirements.txt` – Python dependencies.

## Limitations

This is an initial educational experiment, not a comprehensive LLM security assessment. Results depend on model behaviour and the exact test prompts. A refusal in one test does not establish complete protection against prompt injection.

## Running the Project

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file and add your Gemini API key:

```env
GEMINI_API_KEY=your_api_key
```

Run:

```bash
python main.py
```

Never commit API keys or other credentials to the repository.

## Author

Shruti Prajapati

GitHub: https://github.com/Shruti2410-code