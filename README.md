# opencode-ollama-cloud-docker-sbx

A custom [Docker Sandbox](https://docs.docker.com/ai/sandboxes/) mixin kit that securely and easily runs [OpenCode](https://opencode.ai) with [Ollama Cloud](https://ollama.com) as the LLM provider.

## Prerequisites

- [Docker Sandbox](https://docs.docker.com/ai/sandboxes/) v0.51.0 or later installed
- An [Ollama Cloud](https://signin.ollama.com/) account

## Setup

#### 1. Store your Ollama Cloud API key (one-time)

Get your API key from [Ollama Cloud](https://ollama.com/settings/keys)
```shell
sbx secret set ollama-cloud
```
You'll be prompted to paste your API key interactively.
The key never touches your shell history or command line.
The key stays in your OS keychain; the sandbox proxy injects it into requests to `ollama.com`, so the key itself never enters the sandbox.

#### 2. Run the Agent

```shell
# Tip: Change Directory (cd) to the directory where you want to run the Agent prior to running the command below
sbx run opencode --kit docker.io/warfront1ococds/opencode-ollama-cloud-docker-sbx-mixin:latest
```
You'll be prompted once to approve the mixin's credential request. Approve it.
By default, the mixin configures Ollama Cloud as the only available provider, so OpenCode's model selector shows only Ollama Cloud models.

<details>
<summary>Optional: Change the default model or allow other providers</summary>

```shell
# Change the default Ollama Cloud model
sbx run opencode --kit docker.io/warfront1ococds/opencode-ollama-cloud-docker-sbx-mixin:latest --kit-arg model=ollama-cloud/glm-5.3

# Allow other providers in OpenCode's model selector
sbx run opencode --kit docker.io/warfront1ococds/opencode-ollama-cloud-docker-sbx-mixin:latest --kit-arg restrictProviders=false
```

</details>

## Want to contribute or modify this mixin?
See [DEVELOPERS.md](DEVELOPERS.md).