# Quickstart — Local Mode (Cursor)

Local Mode runs Hyperloom inside a Docker container on an AMD GPU machine. You clone the repo on the host, bind-mount it into the container, then work inside the container either by attaching Cursor or by running commands over `docker exec`.

There are two ways to get a GPU environment:

- **[Your own GPU machine](#quickstart--your-own-gpu-machine)** — the primary, fully self-serve path.
- **[Primus-SaFE platform](#optional-quickstart--primus-safe-platform)** — an optional path for AMD-internal users on the Primus-SaFE Authoring platform.

---

## Quickstart — Your own GPU machine

**Prerequisites:**

- An AMD GPU machine supporting **MI300X / MI308X / MI325X / MI355X** (MI308X and MI325X run with the MI300X runner scripts).
- Access to an LLM gateway. By default Hyperloom's orchestration runs on a Claude/Anthropic model, so you set `ANTHROPIC_API_KEY` + `ANTHROPIC_BASE_URL` and a `CLAUDE_MODEL` (see [Step 4](#4-configure-credentials)). Other layouts — a single OpenAI-compatible gateway, split entrypoints, or the AMD Primus-SaFE gateway — are covered in [LLM gateway credentials (detailed)](#llm-gateway-credentials-detailed).

### 1. Clone Hyperloom on the host

On the GPU host, clone the repo. You will bind-mount this checkout into the
container in the next step, so the same source is editable from both the host
and inside the container:

```bash
git clone https://github.com/AMD-AGI/Hyperloom.git
cd Hyperloom
```

> Prefer everything inside the container instead? You can skip this step and
> clone Hyperloom from within the container after step 3 — just drop the `-v`
> bind mount below. Cloning on the host is recommended so your source survives
> container recreation and is editable from the host.

### 2. Start the container

Use any ROCm image that provides your serving framework (SGLang or vLLM) and matches your GPU. If you do not have a preferred image, the following are **recommended** starting points (browse all tags at **[hub.docker.com/r/primussafe/sglang/tags](https://hub.docker.com/r/primussafe/sglang/tags)**):

- SGLang MI300X: `docker.io/primussafe/sglang:v0.5.12-rocm720-mi30x-profilerfix`
- SGLang MI355X: `docker.io/primussafe/sglang:v0.5.12-rocm720-mi35x-profilerfix`
- vLLM MI300X: `docker.io/primussafe/vllm-openai-rocm:v0.21.0-rocm720-profilerfix`
- vLLM MI355X: `docker.io/primussafe/vllm-openai-rocm:v0.21.0-rocm720-profilerfix`

From inside the cloned `Hyperloom` directory, start a long-running container
that can access the GPU and bind-mounts the checkout at `/workspace/Hyperloom`:

```bash
docker run -d \
  --name hyperloom-local \
  --shm-size 64g \
  --device /dev/kfd \
  --device /dev/dri \
  --group-add video \
  -v "$(pwd)":/workspace/Hyperloom \
  docker.io/primussafe/sglang:v0.5.12-rocm720-mi30x-profilerfix \
  tail -f /dev/null
```

> **Notes:** The `-v "$(pwd)":/workspace/Hyperloom` flag mounts the host checkout into the container. You also need a model available inside the container — download one later (e.g. `huggingface-cli download ...`), or reuse a host model by adding another `-v /path/to/models:/models`. The `-profilerfix` images patch rocprofiler so it captures kernels launched under HipGraphLaunch ([SGLang issue #352](https://github.com/sgl-project/sglang/issues/352)).

### 3. Enter the container

You can work inside the container two ways. Pick whichever fits your workflow —
both land you in the same running container.

**Option A — Attach with Cursor (Dev Containers).** Best if you want the full
Cursor IDE + Chat experience inside the container.

With Cursor already connected to your remote GPU host and the container running, attach to it using the **Dev Containers** extension. Open the command palette (`Ctrl+Shift+P`) and run **Dev Containers: Attach to Running Container...**:

> If you do not have the Dev Containers extension yet, install it from the [Dev Containers extension page](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) (make sure it is installed in the remote environment).

<img src="../images/cursor_dev_containers_attach.png" alt="Cursor command palette: Dev Containers: Attach to Running Container" width="700" />

Select the container you started (`hyperloom-local`):

<img src="../images/cursor_select_container.png" alt="Selecting the hyperloom-local container to attach to" width="700" />

Cursor opens a new window attached to the running container. Use **Open Folder** to open `/workspace/Hyperloom`, then run the remaining steps in Cursor's integrated terminal.

**Option B — Run commands over `docker exec`.** Best if you just want a shell
and prefer to drive everything from the host terminal:

```bash
docker exec -it hyperloom-local bash
cd /workspace/Hyperloom
```

> Because the checkout was cloned on the host but the container runs as `root`, git may warn about "dubious ownership". Clear it once inside the container:
>
> ```bash
> git config --global --add safe.directory /workspace/Hyperloom
> ```

### 4. Configure credentials

Run the remaining steps inside the container, from `/workspace/Hyperloom`.
Seed a `.env` (optional; you can also just `export` values per shell):

```bash
cd /workspace/Hyperloom
cp .env.template .env
```

Hyperloom's orchestration runs on a Claude/Anthropic model, so for the default
setup you only need the Anthropic entrypoint plus one Claude model:

```bash
export ANTHROPIC_API_KEY=sk-your-gateway-key
export ANTHROPIC_BASE_URL=https://your-gateway.example.com
export CLAUDE_MODEL=your-claude-model
export INFERENCE_OPTIMIZER_ALLOW_CUSTOM_ORCH_MODEL=1
```

The OpenAI side (`OPENAI_API_KEY` / `CODEX_MODEL`) is not required here — see
[why Anthropic is the default](#llm-gateway-credentials-detailed) below.

`INFERENCE_OPTIMIZER_ALLOW_CUSTOM_ORCH_MODEL=1` opts out of the AMD-only
orchestration model gate so preflight validates `CLAUDE_MODEL` against your
gateway's `/models` catalog instead of hard-gating to AMD model IDs.

Shell exports are enough for one session. To persist them, put the same values
in `.env` (shell exports still win over `.env`). For other gateway layouts —
single OpenAI-compatible gateway, split Anthropic + OpenAI, or the AMD
Primus-SaFE gateway — see [LLM gateway credentials (detailed)](#llm-gateway-credentials-detailed) at the bottom of this page.

### 5. Install runtime dependencies

Run `install.sh` after credentials are available:

```bash
export USER_DATA_PATH=/workspace/hyperloom && mkdir -p "$USER_DATA_PATH"
bash src/hyperloom/inference_optimizer/assets/install.sh
source "$USER_DATA_PATH/runtime/kernel-agent.env.sh"
```

- LLM gateway credentials — the API key, base URL, and Claude model you exported in [Step 4](#4-configure-credentials) (`ANTHROPIC_API_KEY` + `ANTHROPIC_BASE_URL` + `CLAUDE_MODEL`). Exporting them in the shell is enough; to persist them instead, use the `.env` appendix below. For other gateway layouts, see [LLM gateway credentials (detailed)](#llm-gateway-credentials-detailed).
- `USER_DATA_PATH` — Hyperloom's runtime directory for dependency code, logs, state, and results (**not** the source directory, so keep it off the bind-mounted checkout). Use an absolute path pointing at any location with enough space.

When it finishes, source `kernel-agent.env.sh` before launching.

If you explicitly run the forge kernel backend, prepare KernelForge before
`install.sh`:

```bash
export KERNEL_OPT_BACKEND_ORDER=forge
bash src/hyperloom/inference_optimizer/assets/local_setup.sh --no-next-steps
source "$USER_DATA_PATH/runtime/local-setup.env.sh"
bash src/hyperloom/inference_optimizer/assets/install.sh
source "$USER_DATA_PATH/runtime/kernel-agent.env.sh"
```

Only the forge backend requires KernelForge access. The standard LLM/runtime
setup still happens through `install.sh`.

---

## Optional Quickstart — Primus-SaFE platform

AMD-internal users can run Local Mode on the **Primus-SaFE Authoring** platform instead of their own machine:

1. Create an Authoring Pod on Primus-SaFE Authoring and select an SGLang or vLLM image. On this platform, use the Harbor mirror prefix `harbor.<datacenter_name>.example-internal-host.invalid/proxy/primussafe/<image>:<tag>` (the internal mirror of the Docker Hub images above) — for example `.../proxy/primussafe/sglang:<tag>` or `.../proxy/primussafe/vllm-openai-rocm:<tag>`.
2. When the Pod is ready, connect to it with Cursor Remote SSH (follow the connection instructions shown in the Primus-SaFE Authoring UI).
3. Inside the Pod, clone Hyperloom (`git clone https://github.com/AMD-AGI/Hyperloom.git && cd Hyperloom`), then follow [Configure credentials](#4-configure-credentials) and [Install runtime dependencies](#5-install-runtime-dependencies) above. (The Pod already gives you a shell, so the host-clone + `docker exec` steps do not apply.)

---

## Next Step

After setup, open the Hyperloom checkout in Cursor. Then follow
[Run a Hyperloom optimization](../how-to/optimize.md) to launch, monitor, or
resume a run.

For the optional AMD Quark quantization prelude, see [Quantization with AMD Quark](../how-to/quantization-quark.md).

## LLM gateway credentials (detailed)

Hyperloom needs at least one upstream **base URL** and one **API key**. The
orchestration LLM runs on a Claude/Anthropic model; the kernel (Codex/GPT) side
is optional today because GEAK does not yet support Codex, so `OPENAI_API_KEY` /
`CODEX_MODEL` are not required for the default setup. Pick one of the layouts
below — do not mix blocks unless you intend a split entrypoint. Shell `export`s
always win over `.env`; see [Credential precedence](../reference/authentication.md#credential-precedence).

### Anthropic-only (default)

The [Step 4](#4-configure-credentials) setup. One Anthropic-compatible endpoint
serves the orchestration model:

```bash
export ANTHROPIC_API_KEY=sk-your-gateway-key
export ANTHROPIC_BASE_URL=https://your-gateway.example.com
export CLAUDE_MODEL=your-claude-model
export INFERENCE_OPTIMIZER_ALLOW_CUSTOM_ORCH_MODEL=1
```

**Why Anthropic is the default:** because GEAK does not currently support
Codex, the OpenAI side (`OPENAI_API_KEY` / `CODEX_MODEL`) is not the primary
setting. The orchestration LLM runs on the Anthropic entrypoint, so a single
`ANTHROPIC_API_KEY` + `ANTHROPIC_BASE_URL` + `CLAUDE_MODEL` is enough to get
running; you only need the OpenAI-side variables for the layouts below.

`INFERENCE_OPTIMIZER_ALLOW_CUSTOM_ORCH_MODEL=1` opts out of the AMD-only
orchestration model gate so preflight validates `CLAUDE_MODEL` against your
gateway's `/models` catalog instead of hard-gating to AMD model IDs. Leave it
unset only if your gateway serves the AMD default model IDs.

### Single OpenAI-compatible gateway

One OpenAI-compatible `/v1` proxy (any LiteLLM-style gateway) serves both the
orchestration and kernel models. Set the key, base URL, and pin the model IDs
your gateway serves:

```bash
export OPENAI_API_KEY=sk-your-gateway-key
export OPENAI_BASE_URL=https://your-gateway.example.com/v1
export CLAUDE_MODEL=your-orchestration-model
export CODEX_MODEL=your-kernel-model
export INFERENCE_OPTIMIZER_ALLOW_CUSTOM_ORCH_MODEL=1
```

### Split Anthropic + OpenAI entrypoints

Use this when Claude and GPT live on different upstream providers or gateways.
Each side is resolved independently:

```bash
export ANTHROPIC_BASE_URL=https://api.anthropic.com
export ANTHROPIC_API_KEY=sk-ant-...
export OPENAI_BASE_URL=https://api.openai.com/v1
export OPENAI_API_KEY=sk-...
export CLAUDE_MODEL=your-orchestration-model
export CODEX_MODEL=your-kernel-model
export INFERENCE_OPTIMIZER_ALLOW_CUSTOM_ORCH_MODEL=1
```

### AMD Primus-SaFE gateway (optional)

On the AMD network, the Primus-SaFE LiteLLM gateway is a ready-made single
gateway. Get your key from the [LLM Gateway](https://your-openai-compatible-gateway.example.com/litellm-gateway)
and set `SAFE_API_KEY` — all downstream tooling (GEAK, orchestration, and the
Anthropic/OpenAI provider aliases) is derived from it, and the AMD default
model IDs work as-is, so you can skip the model-ID overrides and the
custom-model gate:

```bash
export SAFE_API_KEY=ak-your-safe-apikey
export OPENAI_BASE_URL=https://your-openai-compatible-gateway.example.com/v1
```

For credential precedence, provider aliasing, endpoint overrides, and Cursor
keys, see [Authentication and credentials](../reference/authentication.md).

## Appendix — Environment configuration (.env)

<details>
<summary><strong>Basic <code>.env</code> recipe and advanced options</strong></summary>

To persist gateway credentials between shells instead of exporting them each session:

```bash
cp .env.template .env
```

Edit `.env`:

```text
ANTHROPIC_API_KEY=sk-your-gateway-key
ANTHROPIC_BASE_URL=https://your-gateway.example.com
CLAUDE_MODEL=your-claude-model
INFERENCE_OPTIMIZER_ALLOW_CUSTOM_ORCH_MODEL=1
```

For the AMD Primus-SaFE gateway, use `SAFE_API_KEY` instead:

```text
SAFE_API_KEY=ak-your-safe-apikey
OPENAI_BASE_URL=https://your-openai-compatible-gateway.example.com/v1
```

Shell `export` always wins over `.env` — see [Credential precedence](../reference/authentication.md#credential-precedence).

For setups beyond the single-gateway default above, see [Authentication and credentials](../reference/authentication.md):

- **Split Anthropic + OpenAI entrypoints** — [Split entrypoints](../reference/authentication.md#split-entrypoints-native-anthropic-openai)
- **Non-AMD / self-hosted gateway + custom models** — [Non-AMD / self-hosted gateway](../reference/authentication.md#non-amd-self-hosted-gateway)
- **Optional `TRACELENS_INTERNAL_ROOT`** — [Dependency checkout variables](../reference/authentication.md#dependency-checkout-variables)

</details>

## Troubleshooting

For TLS or certificate verification failures against the LLM gateway, see
[TLS or certificate errors against the LLM gateway](../reference/troubleshooting.md#tls-or-certificate-errors-against-the-llm-gateway).
