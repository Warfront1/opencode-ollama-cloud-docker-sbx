# For Developers of opencode-ollama-cloud-sbx

## Developer Setup

- [Docker Desktop](https://www.docker.com/get-started/) installed
- [Docker Sandbox](https://docs.docker.com/ai/sandboxes/) v0.51.0 or later installed
- An [Ollama Cloud](https://signin.ollama.com/) account

## Setup

Reset and configure your sandbox environment:
```shell
# The following will delete/reset practically everything related to your Docker Sandboxes.
# Warning: Read the warning message closely before entering `y` to continue with the reset!
sbx reset
# The following command will interactively prompt you for your Ollama Cloud API key
sbx secret set ollama-cloud
```
Build and test the mixin
```shell
# Test the mixin straight from the local source directory — no image build or template load needed
sbx run opencode --kit ./opencode-ollama-cloud-docker-sbx-mixin/
```