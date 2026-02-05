# ObjectiveAI Index

**Score everything. Rank everything. Simulate anyone.**

ObjectiveAI is a REST API platform for scoring, ranking, and simulating preferences using ensembles of LLMs. Instead of asking one model for an answer, it uses multiple LLMs with explicit weights to produce structured numeric outputs.

**API:** https://api.objective-ai.io

---

## Repository Structure

```
objectiveai/
├── objectiveai-rs/                 # Rust SDK (core crate: data structures, validation, compilation)
├── objectiveai-api/                # API server (self-hostable, or import as library)
├── objectiveai-rs-wasm-js/         # WASM bindings for browser/Node.js
├── objectiveai-js/                 # TypeScript SDK (npm: objectiveai)
├── objectiveai-web/                # Next.js web interface
├── objectiveai-function-agent-js/  # Function Agent SDK for Claude Code
└── objectiveai-github-discord-notifier/  # GitHub/Discord notification service
```

---

## Core Concepts

### 1. Ensemble LLM

A fully-specified configuration of a single upstream LLM:
- Model identity (e.g., `openai/gpt-4o`, `google/gemini-3.0-pro`)
- Prompt structure (prefix/suffix messages)
- Decoding parameters (temperature, top_p, etc.)
- Output mode (`instruction`, `json_schema`, `tool_call`)
- Provider preferences, reasoning settings
- Synthetic reasoning and logprobs for probabilistic voting

**Content-addressed:** IDs are computed deterministically from the definition using XXHash3-128. Identical definitions always produce identical IDs.

### 2. Ensemble

A collection of Ensemble LLMs used together for voting. Key properties:
- **Immutable** - any change produces a new ID
- **Does NOT contain weights** - weights are execution-time parameters
- Can be defined inline or referenced by pre-computed ID

### 3. Weights (Profiles)

Execution-time parameters controlling each LLM's influence:
- External to Ensembles (same Ensemble can behave differently with different weights)
- Learnable via training (Profiles)
- Never baked into definitions

### 4. Vector Completions

The core primitive. Produces **scores**, not text:

1. Takes a prompt and possible **responses** (text, images, videos, files, audio)
2. Runs Chat Completions across all LLMs in an Ensemble
3. Each LLM **votes** for one of the responses
4. Votes are combined using **weights** to produce **scores**
5. Returns a vector of scores that sums to 1

**Probabilistic Voting via Logprobs:**
- LLMs are inherently probabilistic - the sampler makes the final discrete choice
- ObjectiveAI bypasses the sampler using **logprobs** to capture the model's full preference distribution
- The prefix tree (`pfx.rs`) structures responses around logprobs limits
- Tree width matches the number of logprobs returned (typically 20)

### 5. Functions

Composable scoring pipelines. **Data in -> Score(s) out.**

Functions execute a list of **tasks**, where each task is either:
- A Vector Completion
- Another Function (scalar or vector)

Functions produce either:
- **Scalar**: Single score in [0, 1]
- **Vector**: Array of scores that sum ~= 1

**GitHub-Hosted:** Functions are hosted as `function.json` at repository root. Reference by `owner/repo`.

### 6. Profiles

Learned weights for Functions. ObjectiveAI doesn't fine-tune LLMs - it learns optimal **weights** over fixed models.

Training provides:
- Dataset of inputs with expected outputs
- ObjectiveAI executes repeatedly, computes loss, adjusts weights
- Produces a Profile (learned weight configuration)

**GitHub-hosted:** Profiles are stored as `profile.json`.

---

## Expression System

Functions use **expressions** for dynamic behavior. Two languages are supported:

### JMESPath
```json
{"$jmespath": "input.items"}
```
JSON query language for data extraction.

### Starlark
```json
{"$starlark": "input['categories']"}
```
Python-like configuration language (not Turing-complete).

### Task Expressions

Each task can have:
- **`skip`**: Boolean expression - if true, task is skipped
- **`map`**: Index into `input_maps` - creates multiple task instances
- **`input`**: Expression defining task input from function input and map context
- **`output`**: Expression transforming raw task result into a FunctionOutput

---

## Key Files Index

### Root Configuration
| File | Description |
|------|-------------|
| [objectiveai/CLAUDE.md](objectiveai/CLAUDE.md) | Comprehensive documentation for Claude agents |
| [objectiveai/README.md](objectiveai/README.md) | Main repository README |
| [objectiveai/Cargo.toml](objectiveai/Cargo.toml) | Rust workspace configuration |
| [objectiveai/package.json](objectiveai/package.json) | npm workspace configuration |

### objectiveai-rs (Rust SDK)
| File | Description |
|------|-------------|
| [objectiveai-rs/Cargo.toml](objectiveai/objectiveai-rs/Cargo.toml) | Crate configuration (v0.1.5) |
| [objectiveai-rs/README.md](objectiveai/objectiveai-rs/README.md) | SDK documentation |
| [objectiveai-rs/src/lib.rs](objectiveai/objectiveai-rs/src/lib.rs) | Library entry point |
| [objectiveai-rs/src/auth/](objectiveai/objectiveai-rs/src/auth/) | API key authentication |
| [objectiveai-rs/src/chat/completions/](objectiveai/objectiveai-rs/src/chat/completions/) | Chat request/response types |
| [objectiveai-rs/src/vector/](objectiveai/objectiveai-rs/src/vector/) | Vector completion types, votes, scores |
| [objectiveai-rs/src/ensemble/](objectiveai/objectiveai-rs/src/ensemble/) | Ensemble validation and ID computation |
| [objectiveai-rs/src/ensemble_llm/](objectiveai/objectiveai-rs/src/ensemble_llm/) | Ensemble LLM configuration |
| [objectiveai-rs/src/functions/](objectiveai/objectiveai-rs/src/functions/) | Function definitions, tasks, profiles, expressions |
| [objectiveai-rs/src/functions/expression/](objectiveai/objectiveai-rs/src/functions/expression/) | JMESPath and Starlark runtime |

### objectiveai-api (API Server)
| File | Description |
|------|-------------|
| [objectiveai-api/Cargo.toml](objectiveai/objectiveai-api/Cargo.toml) | Crate configuration (v0.1.5) |
| [objectiveai-api/README.md](objectiveai/objectiveai-api/README.md) | Server documentation |
| [objectiveai-api/src/lib.rs](objectiveai/objectiveai-api/src/lib.rs) | Library entry point |
| [objectiveai-api/src/main.rs](objectiveai/objectiveai-api/src/main.rs) | Server executable |
| [objectiveai-api/src/auth/](objectiveai/objectiveai-api/src/auth/) | Authentication client |
| [objectiveai-api/src/chat/completions/](objectiveai/objectiveai-api/src/chat/completions/) | Chat completions with backoff and streaming |
| [objectiveai-api/src/vector/completions/](objectiveai/objectiveai-api/src/vector/completions/) | Vector completions orchestration |
| [objectiveai-api/src/vector/completions/pfx.rs](objectiveai/objectiveai-api/src/vector/completions/pfx.rs) | Prefix tree for logprobs-based voting |
| [objectiveai-api/src/functions/](objectiveai/objectiveai-api/src/functions/) | Function execution, flattening, Profiles |
| [objectiveai-api/src/functions/flat_task_profile.rs](objectiveai/objectiveai-api/src/functions/flat_task_profile.rs) | Flattens nested Function + Profile trees |
| [objectiveai-api/src/ctx/](objectiveai/objectiveai-api/src/ctx/) | Request context for dependency injection |
| [objectiveai-api/src/ensemble/](objectiveai/objectiveai-api/src/ensemble/) | Ensemble fetching and caching |
| [objectiveai-api/src/ensemble_llm/](objectiveai/objectiveai-api/src/ensemble_llm/) | Ensemble LLM fetching and caching |

### objectiveai-js (TypeScript SDK)
| File | Description |
|------|-------------|
| [objectiveai-js/package.json](objectiveai/objectiveai-js/package.json) | Package configuration (v1.4.0) |
| [objectiveai-js/README.md](objectiveai/objectiveai-js/README.md) | SDK documentation |
| [objectiveai-js/src/index.ts](objectiveai/objectiveai-js/src/index.ts) | Library entry point |
| [objectiveai-js/src/client.ts](objectiveai/objectiveai-js/src/client.ts) | HTTP client |
| [objectiveai-js/src/ensemble/](objectiveai/objectiveai-js/src/ensemble/) | Ensemble types and validation |
| [objectiveai-js/src/ensemble_llm/](objectiveai/objectiveai-js/src/ensemble_llm/) | Ensemble LLM types |
| [objectiveai-js/src/functions/](objectiveai/objectiveai-js/src/functions/) | Function and task definitions |
| [objectiveai-js/src/functions/function.ts](objectiveai/objectiveai-js/src/functions/function.ts) | Function Zod schemas |
| [objectiveai-js/src/functions/task.ts](objectiveai/objectiveai-js/src/functions/task.ts) | Task expression schemas |
| [objectiveai-js/src/functions/expression/](objectiveai/objectiveai-js/src/functions/expression/) | Expression system types |
| [objectiveai-js/src/vector/](objectiveai/objectiveai-js/src/vector/) | Vector completion types |

### objectiveai-rs-wasm-js (WASM Bindings)
| File | Description |
|------|-------------|
| [objectiveai-rs-wasm-js/Cargo.toml](objectiveai/objectiveai-rs-wasm-js/Cargo.toml) | Crate configuration (v0.1.5) |
| [objectiveai-rs-wasm-js/README.md](objectiveai/objectiveai-rs-wasm-js/README.md) | WASM documentation |
| [objectiveai-rs-wasm-js/src/lib.rs](objectiveai/objectiveai-rs-wasm-js/src/lib.rs) | WASM bindings implementation |

### objectiveai-function-agent-js (Function Agent)
| File | Description |
|------|-------------|
| [objectiveai-function-agent-js/package.json](objectiveai/objectiveai-function-agent-js/package.json) | Package configuration |
| [objectiveai-function-agent-js/src/](objectiveai/objectiveai-function-agent-js/src/) | Agent implementation |

### objectiveai-web (Web Interface)
| File | Description |
|------|-------------|
| [objectiveai-web/package.json](objectiveai/objectiveai-web/package.json) | Next.js package |
| [objectiveai-web/README.md](objectiveai/objectiveai-web/README.md) | Web interface docs |
| [objectiveai-web/src/](objectiveai/objectiveai-web/src/) | Next.js application |

---

## API Endpoints

### Chat Completions
- `POST /chat/completions` - Create chat completion

### Vector Completions
- `POST /vector/completions` - Create vector completion
- `POST /vector/completions/{id}` - Get completion votes
- `POST /vector/completions/cache` - Get cached vote

### Functions
- `GET /functions` - List functions
- `GET /functions/{owner}/{repo}` - Get function
- `POST /functions/{owner}/{repo}` - Execute remote function with inline profile

### Profiles
- `GET /functions/profiles` - List profiles
- `GET /functions/profiles/{owner}/{repo}` - Get profile
- `POST /functions/{owner}/{repo}/profiles/{owner}/{repo}` - Execute with remote profile
- `POST /functions/profiles/compute` - Train a profile

### Ensembles
- `GET /ensembles` - List ensembles
- `GET /ensembles/{id}` - Get ensemble

---

## WASM Exports

| Function | Description |
|----------|-------------|
| `validateEnsembleLlm(llm)` | Validate and compute Ensemble LLM ID |
| `validateEnsemble(ensemble)` | Validate and compute Ensemble ID |
| `compileFunctionTasks(function, input)` | Compile tasks client-side |
| `compileFunctionInputMaps(function, input)` | Compile input maps |
| `compileFunctionOutputLength(function, input)` | Compute expected output length |
| `compileFunctionInputSplit(function, input)` | Split input for strategies |
| `compileFunctionInputMerge(function, input)` | Merge split inputs |
| `promptId(prompt)` | Compute content-addressed ID for messages |
| `toolsId(tools)` | Compute content-addressed ID for tools |
| `vectorResponseId(response)` | Compute content-addressed ID for response |

---

## Task Types

### Vector Completion Task
```json
{
  "type": "vector.completion",
  "messages": [...],
  "responses": [...],
  "output": {"$starlark": "output['scores'][0]"}
}
```

### Scalar Function Task
```json
{
  "type": "scalar.function",
  "owner": "ObjectiveAI",
  "repository": "my-function",
  "commit": "abc123...",
  "input": {"$jmespath": "input"},
  "output": {"$starlark": "output['output']"}
}
```

### Vector Function Task
```json
{
  "type": "vector.function",
  "owner": "ObjectiveAI",
  "repository": "my-function",
  "commit": "abc123...",
  "input": {"$jmespath": "input"},
  "output": {"$starlark": "output['output']"}
}
```

---

## Design Principles

1. **Content-addressed identities** - Reproducibility via deterministic IDs (XXHash3-128, base62 encoded)
2. **Weights separate from definitions** - Same Ensemble, different behaviors
3. **Composition** - Functions call Functions, building complex pipelines from simple parts
4. **No fine-tuning** - Learn weights over fixed models (faster, more interpretable)
5. **Cross-environment** - Same logic in Rust, Node.js, and browsers via WASM

---

## Development Commands

```bash
# Run from workspace root
npm install
npm run build --workspace=@objectiveai/function-agent
npm run build --workspace=objectiveai

# Run API server locally
cd objectiveai-api
OPENROUTER_API_KEY=sk-or-... cargo run --release
```

---

## Related Resources

- **Website:** https://objective-ai.io
- **API:** https://api.objective-ai.io
- **Discord:** https://discord.gg/gbNFHensby
- **npm:** https://www.npmjs.com/package/objectiveai
- **crates.io:** https://crates.io/crates/objectiveai
- **GitHub:** https://github.com/ObjectiveAI/objectiveai

---

## What is an ObjectiveAI Function?

An ObjectiveAI Function is a **composable scoring pipeline** that:

1. **Takes data as input** - Any JSON structure conforming to an input schema
2. **Executes tasks** - Vector completions and/or nested functions
3. **Produces scores as output** - Either scalar (0-1) or vector (sums to 1)
4. **Is hosted on GitHub** - As `function.json` at repository root
5. **Can be trained** - Via Profiles that learn optimal weights from data

Functions enable building complex AI scoring/ranking systems by composing simpler primitives. They leverage multiple LLMs voting together (ensembles) to produce more reliable and nuanced scores than any single model.
