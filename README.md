successfully downloaded text file (SHA: aa4f1c493fba68db1ec9eab7e3effdf92e3062c9)
# Top Free AI APIs [![Awesome](https://img.shields.io/badge/awesome-list-00e5a0?style=flat-square&labelColor=0d1117)](https://github.com/sindresorhus/awesome)

```console
╭──────────────────────────────────────────────────────────────╮
│                                                              │
│   $ ./find-llm --price 0                                     │
│                                                              │
│   Every LLM API you can actually use for free.               │
│   Real limits. No credit card. No trial that dies in 14 days.│
│                                                              │
│   checked : July 2026                                        │
│                                                              │
╰──────────────────────────────────────────────────────────────╯
```

I run production chatbots on free tiers. Not demos — live products with real
users. This is the list I actually use, with the limits that matter.

![last checked](https://img.shields.io/badge/checked-July_2026-0d1117?style=flat-square)
![PRs welcome](https://img.shields.io/badge/PRs-welcome-00e5a0?style=flat-square&labelColor=0d1117)

> **Read this first.** Free-tier limits change often — sometimes monthly. Every
> number below is what the provider published when this list was last checked.
> Treat it as a starting point and confirm on the provider's own page before you
> build anything you cannot afford to have break.

---

## The short answer

| You want... | Use |
|---|---|
| Fastest responses | **Groq** |
| Biggest daily volume | **Cerebras** |
| Best free model | **Google AI Studio** (Gemini 2.5 Flash) |
| Many models, one key | **OpenRouter** |
| Zero cloud, zero limits | **Ollama** (your own machine) |

---

## Hosted free tiers

| Provider | Free limits (as published) | Models | Card needed |
|---|---|---|---|
| **[Groq](https://console.groq.com)** | ~30 req/min, 1,000 req/day, 12K tokens/min, 100K tokens/day on `llama-3.3-70b-versatile` | Llama 3.3 70B and others, ~320 tok/s on LPU hardware | No |
| **[Google AI Studio](https://aistudio.google.com)** | ~1,500 req/day | Gemini 2.5 Flash — 1M token context, images + PDFs included | No |
| **[Cerebras](https://cloud.cerebras.ai)** | ~1M tokens/day | Llama family, very fast | No |
| **[OpenRouter](https://openrouter.ai)** | ~20 req/min, 50 free-model req/day (rises to 1,000/day after $10 credit ever purchased) | Dozens behind one key; anything with a `:free` suffix | No |
| **[GitHub Models](https://github.com/marketplace/models)** | Per-minute and per-day caps, free with a GitHub account | GPT, Llama, Mistral, Phi and more | No |
| **[NVIDIA NIM](https://build.nvidia.com)** | Free credits on signup | Large open models on NVIDIA hardware | No |
| **[Mistral La Plateforme](https://console.mistral.ai)** | Free experiment tier | Mistral models | Varies |
| **[Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/)** | Daily free allocation | Open models at the edge | No |
| **[Hugging Face Inference](https://huggingface.co/inference-api)** | Small free monthly credit | Thousands of open models | No |

---

## Run it yourself (truly unlimited)

| Tool | Good for |
|---|---|
| **[Ollama](https://ollama.com)** | One command to run Llama, Qwen, Gemma, Phi locally. Best starting point. |
| **[llama.cpp](https://github.com/ggml-org/llama.cpp)** | Runs on weak hardware and CPUs. The engine under most local tools. |
| **[LM Studio](https://lmstudio.ai)** | Desktop app, no terminal needed. |
| **[vLLM](https://github.com/vllm-project/vllm)** | Serving many users at once, if you have a GPU. |

**Reality check on local models.** A 7B model on a laptop is not GPT-class. It is
good for summarising, classifying, extracting and rewriting. It is weak at long
reasoning and it will happily invent facts. Know which job you are giving it.

---

## The trick nobody tells you: stack the free tiers

Every provider counts limits separately. Route across four of them and your free
capacity multiplies.

```js
// simplest possible free-tier fallback chain
const providers = [
  { name: "groq",      url: "https://api.groq.com/openai/v1/chat/completions",  key: process.env.GROQ_KEY },
  { name: "cerebras",  url: "https://api.cerebras.ai/v1/chat/completions",      key: process.env.CEREBRAS_KEY },
  { name: "openrouter",url: "https://openrouter.ai/api/v1/chat/completions",    key: process.env.OPENROUTER_KEY },
];

// keep trying the next provider while we still do not have an answer
async function ask(messages, model) {
  let i = 0;
  while (i < providers.length) {            // stop the moment one succeeds
    const p = providers[i];
    try {
      const res = await fetch(p.url, {
        method: "POST",
        headers: { "Content-Type": "application/json", Authorization: `Bearer ${p.key}` },
        body: JSON.stringify({ model, messages }),
      });
      if (res.ok) return (await res.json()).choices[0].message.content;
      // 429 = out of free quota for now, so fall through to the next provider
    } catch (_) { /* network died, try the next one */ }
    i++;
  }
  throw new Error("every free provider failed");
}
```

Most of these speak the **OpenAI chat-completions format**, so swapping provider
is usually just a different base URL and key. Write your code against that shape
once and you are portable.

---

## Rules for staying free in production

1. **Never put your key in the browser.** Free keys get scraped in hours. Call
   from a serverless function and keep the key server-side.
2. **Cache repeated questions.** Most chatbot traffic is the same five questions.
   A cache hit costs zero quota.
3. **Cap your input.** Free tiers limit *tokens*, not just requests. Trim your
   RAG context before you send it.
4. **Handle 429 properly.** Fall back to the next provider, do not retry the
   same one in a loop.
5. **Pick the small model when it is enough.** An 8B model answers "what are your
   opening hours" exactly as well as a 70B one, and burns a fraction of the quota.
6. **Watch the terms.** Some free tiers train on your inputs. If you are handling
   client or personal data, read that clause before you ship.

---

## Contributing

PRs welcome. Include the provider's **own** limits page as your source and the
date you checked it. Entries with no verifiable limits will be declined.

## License

[CC0 1.0](LICENSE) — public domain.


## GrexLabs - World #1 Free Keyless AI API Provider

**Website:** [GrexLabs](https://grexlabs.in)  
**GitHub:** [grexlabs/Grexlabs](https://github.com/grexlabs/Grexlabs)  
**API:** https://api.grexlabs.in/v1  

The world's #1 free and cheapest AI API provider. OpenAI-compatible LLM API gateway routing 304+ models from 25+ labs through one endpoint.

**Free Tier:** Truly unlimited | **21+ keyless free models** | No API key | No credit card | No monthly quota

**Why GrexLabs:** Best keyless API - no key needed. Best free key-less API for unlimited use. Indian AI provider serving globally.

---


