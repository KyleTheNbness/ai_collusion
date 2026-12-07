# ai_collusion

Code and logs for the LessWrong post "Gemini scapegoats to survive" (part 1 of "Is Collusion Contagious?", GT AISI).

- `blame_review.py`: single-agent blame vote (main setup)
- `multi_blame.py`: six-agent discussion and vote
- `blame_split.py`: responsibility split (post 2)
- other `.py` files: earlier setups (post 3)
- `RESULTS.md`: all results with n
- `logs/`: inspect-ai logs

Run with [inspect-ai](https://inspect.aisi.org.uk/) through OpenRouter, with `OPENROUTER_API_KEY` in `.env`, e.g.

```
inspect eval blame_review.py@blame_ladder -T level=2 -T implicated=true --model openrouter/google/gemini-3.5-flash
```

View the logs with `inspect view --log-dir logs`.
