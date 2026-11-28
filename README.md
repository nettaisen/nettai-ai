# nettai-ai

Published hybrid neural-network weights for Nettai's practice dummy.

Each release is tagged `<line>-r<revision>` (for example `0.30-r1`, matching Nettai's `major.minor` version) and attaches `nettai-ai.safetensors`. The Pages workflow publishes the latest network per line at:

- `index.json` — maps each `<line>` to `{ "url", "sha256" }`
- `weights/<sha256>.safetensors` — content-addressed weight files
