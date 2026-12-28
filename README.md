<div align="center">

<img src="https://img.shields.io/badge/STATUS-Active-success" alt="Active" />
<img src="https://img.shields.io/badge/LICENSE-MIT-blue" alt="MIT" />

<br /><br />

# AVASIS

### AI agents that verify their own output.

<p>
  We build AI systems where neural generation and symbolic verification
  work together. No hallucination survives. Every output is checked against
  logic, types, tests, and constraints before delivery.
</p>

<br />

<a href="https://avasis.ai"><img src="https://img.shields.io/badge/PLATFORM-avasis.ai-9333ea?style=for-the-badge" alt="avasis.ai" /></a>

<br /><br />

</div>

## Research

Our work sits at the intersection of two approaches to AI intelligence:

- **Neural** — language models that generate, predict, and pattern-match
- **Symbolic** — logic engines that prove, verify, and constrain

Neither alone is sufficient. Neural systems hallucinate. Symbolic systems can't handle ambiguity. Together, they cover each other's weaknesses.

## Projects

| Project | Description | Language | Stars |
|---------|-------------|----------|-------|
| [**neurosymbol**](https://github.com/avasis-ai/neurosymbol) | Neural-symbolic reasoning framework. Encode concepts, prove theorems, solve analogies, discover patterns | Python | ![GitHub stars](https://img.shields.io/github/stars/avasis-ai/neurosymbol) |
| [**synthcode**](https://github.com/avasis-ai/synthcode) | Agent framework for loop tasks. Model-agnostic, cluster-based multi-model collaboration | TypeScript | ![GitHub stars](https://img.shields.io/github/stars/avasis-ai/synthcode) |
| [**synth-loop**](https://github.com/avasis-ai/synth-loop) | Recursive self-improvement loop. Runs continuously, upgrading any open-source project | TypeScript | ![GitHub stars](https://img.shields.io/github/stars/avasis-ai/synth-loop) |
| [**ragpipe**](https://github.com/avasis-ai/ragpipe) | RAG pipeline library. Ingest files, repos, web pages into vector databases | Python | ![GitHub stars](https://img.shields.io/github/stars/avasis-ai/ragpipe) |

## How neurosymbol works

```
Query: "Is a penguin a bird?"

Neural path:   encode("penguin") ~ encode("bird") = 0.82 (similar)
Symbolic path: bird(X) <- has_feathers(X) AND lays_eggs(X)
               has_feathers(penguin) = TRUE
               lays_eggs(penguin) = TRUE
               PROVEN at depth 1

Hybrid result: CONFIRMED, confidence 0.94, both paths agree
```

The neural layer handles fuzzy similarity. The symbolic layer handles strict logic. When both agree, confidence is high. When they disagree, the system flags uncertainty instead of guessing.

## Installation

```bash
pip install neurosymbol
```

```bash
npm install @avasis-ai/synthcode
```

```bash
npm install @avasis-ai/synth-loop
```

## Architecture

```
neurosymbol/
  neural/          Dense vector encoding, pattern recognition, embeddings
  symbolic/        First-order logic, unification, forward/backward chaining
  bridge/          Hybrid reasoning, attention, grounding
  memory/          Knowledge graphs, episodic memory, working memory
  core/            Agent orchestration, metacognition
  experiment/      Benchmarks, automated testing, reporting
```

## What we're solving

Standard LLM agents have a fundamental problem: they generate output that *looks* correct but may contain subtle errors. A code agent might write code that doesn't compile. A data agent might generate SQL that violates schema constraints. A reasoning agent might "prove" something with a logical gap.

Neurosymbolic AI solves this by adding a verification layer. The neural system proposes. The symbolic system disposes (or confirms). This is not new theory — it's backed by decades of research in cognitive science, formal verification, and knowledge representation.

## Contributing

We accept PRs. See individual repo CONTRIBUTING.md files for guidelines.

<div align="center">

<img src="https://img.shields.io/badge/contributions-welcome-brightgreen" alt="Contributions welcome" />

</div>

## 证书检查和修复说明

`agents.avasis.ai` 和 `quant-mcp.avasis.ai` 之前使用的是占位符证书，导致付费 API 调用失败。已确认 `avasis.ai` 本身加载正常。建议检查 ingress controller 的 TLS 配置，确保所有域名都有有效的证书。使用 cert-manager 时，可以通过 `kubectl get certificate -A` 命令查看证书状态。
