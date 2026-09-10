<p align="center">
  <img src="docs/banner.svg" alt="Observability Checklist banner" width="100%" />
</p>

<h1 align="center">observability-checklist</h1>

<p align="center">
  <strong>EN</strong> Metrics, logs, and traces checklist + golden signals<br/>
  <strong>PT</strong> Checklist de métricas, logs e traces + golden signals
</p>

<p align="center">
  <a href="https://github.com/manansbdb/observability-checklist/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-22c55e?style=for-the-badge" alt="MIT" /></a>
  <img src="https://img.shields.io/badge/lang-EN%20%7C%20PT-3b82f6?style=for-the-badge" alt="EN PT" />
  <img src="https://img.shields.io/badge/observability-f97316?style=for-the-badge" alt="observability" />
  <a href="#support--apoio"><img src="https://img.shields.io/badge/donate-BTC-f59e0b?style=for-the-badge" alt="Donate BTC" /></a>
</p>

---

## What it does / Para que serve

| English | Português |
|---------|-----------|
| An **observability checklist** covering metrics, logs, and traces, plus golden-signals notes. | Um **checklist de observabilidade** (métricas, logs, traces) e notas de golden signals. |
| Run through `CHECKLIST.md` before declaring a service production-ready. | Percorre `CHECKLIST.md` antes de declarar um serviço pronto para produção. |

```mermaid
flowchart LR
  A["📊 Metrics"] --> D["✅ Observable"]
  B["📜 Logs"] --> D
  C["🔎 Traces"] --> D
  style A fill:#f97316,stroke:#c2410c,color:#fff
  style B fill:#2563eb,stroke:#1d4ed8,color:#fff
  style C fill:#a855f7,stroke:#6d28d9,color:#fff
  style D fill:#22c55e,stroke:#15803d,color:#fff
```

---

## Install / Instalação

### 1) Clone / Clona

```bash
git clone https://github.com/manansbdb/observability-checklist.git
cd observability-checklist
```

### 2) Apply / Aplica

```bash
mkdir -p /path/to/your-project/docs/observability
cp CHECKLIST.md /path/to/your-project/docs/observability/
cp examples/golden-signals.md /path/to/your-project/docs/observability/
```

### Requirements / Requisitos

- `git`
- No runtime dependencies (works with any metrics/logs/traces stack)

---

## Quick start / Início rápido

```bash
git clone https://github.com/manansbdb/observability-checklist.git
# tick items in CHECKLIST.md; read examples/golden-signals.md
```

---

## Contents / Conteúdos

| Path | Purpose / Função |
|------|------------------|
| `CHECKLIST.md` | Observability checklist |
| `examples/golden-signals.md` | Latency/traffic/errors/saturation |
| `SUPPORT.md` | Donations / Doações |

---

## Project layout / Estrutura

```text
observability-checklist/
├── docs/banner.svg
├── CHECKLIST.md
├── examples/golden-signals.md
├── SUPPORT.md
└── README.md
```

---

## Support / Apoio

Bitcoin donations welcome / Doações em Bitcoin bem-vindas:

```
bc1q0qfnlnxyum9u45stzxe0a7jnhtj4j0usfkqdjw
```

See [SUPPORT.md](./SUPPORT.md).

---

## License / Licença

[MIT](./LICENSE) © 2026 manansbdb
