# Orbis

Orbis is a free AI agent you can watch think. Give it a task: it writes a plan, searches the web, calculates, runs small code in a sandbox and checks its own answer, step by step, in front of you. By swayam.lab, a small independent project from Bangalore, India.

- **Try it in your browser:** https://orbis-coder.pages.dev (free, no account needed: 20 answers a day each from a shared free pool, then a smaller model can answer on your device)
- **Android app (beta):** get `Orbis.apk` from the [latest release](https://github.com/owel-ai/orbis/releases/latest). It is a sideloaded app, so Android will ask you to allow installs from your browser or file manager. The app is a thin wrapper around the web app.
- **Run our model on your own computer:** `ollama run hf.co/owel-ai/orbis-coder-1.5b-GGUF:Q4_K_M`

## What it does

- **Answers with sources.** Web research is built in, and answers link the pages they used, so you can check them.
- **Agent mode.** Orbis writes a plan, uses its tools, checks the result and reports back. You watch every step.
- **Exact tools in chat.** Ask "45*12" and a calculator on your device answers exactly. Ask about the weather and get live data. Share a photo and Orbis tells you what is in it.
- **Your own models.** Point it at an Ollama on your computer and chat through that instead. Your messages then never touch our servers.

## What it cannot do yet

- Send emails or messages for you
- Spend money or use your other accounts
- Fully autonomous work: Agent mode runs in short, visible steps, a few tool calls per question

## Privacy

Chats are saved in this browser unless you sign in, when they are saved to your account. We never train models on your chats, and there is no training opt-in. Visit counts use cookieless Cloudflare Web Analytics. Full policy: https://orbis-coder.pages.dev/privacy

## The model

Orbis Coder 1.5B is a fine-tune of Qwen2.5-Coder-1.5B-Instruct (Apache-2.0). On our own small harness (greedy decoding, same prompts) it scores 57.3% on HumanEval and 55.3% on MBPP, vs 50.6% and 48.7% for the base model. These runs are self-run, once, and not independently verified. Weights and model cards are on Hugging Face under [`owel-ai`](https://huggingface.co/owel-ai).

## Honest limits

The hosted assistant runs on a small free model and can be wrong. The on-device model is experimental. This is a limited beta: expect bugs.

## Feedback and reviews

Real feedback only. Use [Discussions](https://github.com/owel-ai/orbis/discussions) for reviews, ideas and questions, and [Issues](https://github.com/owel-ai/orbis/issues) for bugs.

## License

The Android wrapper and this repository are Apache-2.0. The base model is Apache-2.0 by Alibaba Cloud.
