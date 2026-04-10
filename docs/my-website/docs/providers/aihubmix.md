# AIHubMix

## Overview

| Property | Details |
|-------|-------|
| Description | AIHubMix is an OpenAI-compatible AI model aggregation gateway, providing access to models from OpenAI, Anthropic, Google, and more through a unified API. |
| Provider Route on LiteLLM | `aihubmix/` |
| Link to Provider Doc | [AIHubMix Docs ↗](https://docs.aihubmix.com) |
| Base URL | `https://aihubmix.com/v1` |
| Supported Operations | [`/chat/completions`](#sample-usage) |

<br />

## Required Variables

```python showLineNumbers title="Environment Variables"
os.environ["AIHUBMIX_API_KEY"] = ""  # your AIHubMix API key
```

Get your API key from [aihubmix.com](https://console.aihubmix.com/token).

## Usage - LiteLLM Python SDK

### Non-streaming

```python showLineNumbers title="AIHubMix Non-streaming Completion"
import os
import litellm

os.environ["AIHUBMIX_API_KEY"] = ""  # your AIHubMix API key

response = litellm.completion(
    model="aihubmix/gpt-5.2",
    messages=[{"role": "user", "content": "Hello!"}]
)

print(response)
```

### Streaming

```python showLineNumbers title="AIHubMix Streaming Completion"
import os
import litellm

os.environ["AIHUBMIX_API_KEY"] = ""  # your AIHubMix API key

response = litellm.completion(
    model="aihubmix/claude-sonnet-4-5",
    messages=[{"role": "user", "content": "Hello!"}],
    stream=True
)

for chunk in response:
    print(chunk)
```

## Usage - LiteLLM Proxy Server

### 1. Save key in your environment

```bash
export AIHUBMIX_API_KEY=""
```

### 2. Start the proxy

```yaml
model_list:
  - model_name: gpt-5.2
    litellm_params:
      model: aihubmix/gpt-5.2
      api_key: os.environ/AIHUBMIX_API_KEY
  - model_name: claude-sonnet-4-5
    litellm_params:
      model: aihubmix/claude-sonnet-4-5
      api_key: os.environ/AIHUBMIX_API_KEY
```

## Additional Resources

- [AIHubMix Website](https://aihubmix.com)
- [AIHubMix Documentation](https://docs.aihubmix.com)
