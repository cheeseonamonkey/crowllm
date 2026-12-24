# crowllm

CrowLLM provider for A0 Lite, running on [a0-llm-wiring](https://github.com/cheeseonamonkey/a0-llm-wiring) — installing this brings the wiring along.

CrowLLM's prices are ratios against a quota scale in a separate status document, not per-token rates on the model list. The plugin joins roster, pricing and status by exact ID before anything is sent. A model that's gone or can't be priced is refused, not guessed at.

Needs A0 Lite 0.19 or newer.

```sh
a0lite plugins install -y cheeseonamonkey/crowllm
```

Set `CROWLLM_API_KEY`, then pick the `crowllm` provider and a model. `/reload` if a session is already running.

![](https://cheeseonamonkey.goatcounter.com/count?p=/readme/crowllm)
