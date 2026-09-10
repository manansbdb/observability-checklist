<p align="center">
  <img src="docs/banner.svg" alt="Observability Checklist banner" width="100%" />
</p>

<h1 align="center">observability-checklist</h1>

<p align="center">
  <strong>EN</strong> Practical checklist for metrics, logs, and traces<br/>
  <strong>PT</strong> Checklist prático para métricas, logs e traces
</p>

<p align="center">
  <a href="https://github.com/manansbdb/observability-checklist/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-22c55e?style=for-the-badge" alt="MIT" /></a>
  <img src="https://img.shields.io/badge/lang-EN%20%7C%20PT-3b82f6?style=for-the-badge" alt="EN PT" />
  <img src="https://img.shields.io/badge/Observability-0ea5e9?style=for-the-badge" alt="Observability" />
  <a href="#support--apoio"><img src="https://img.shields.io/badge/donate-BTC-f59e0b?style=for-the-badge" alt="Donate BTC" /></a>
</p>

---

## What it does / Para que serve

| English | Português |
|---------|-----------|
| Practical checklist for metrics, logs, and traces. | Checklist prático para métricas, logs e traces. |
| Free templates/checklists you copy into your own docs — no paid services. | Templates/checklists gratuitos para copiares — sem serviços pagos. |

```mermaid
flowchart LR
  A["📡 Signals"] --> B["📊 Metrics"]
  A --> C["📝 Logs"]
  A --> D["🧵 Traces"]
  B --> E["✅ Actionable alerts"]
  C --> E
  D --> E
  style A fill:#0ea5e9,stroke:#0369a1,color:#fff
  style B fill:#3b82f6,stroke:#1d4ed8,color:#fff
  style C fill:#f59e0b,stroke:#b45309,color:#fff
  style D fill:#8b5cf6,stroke:#6d28d9,color:#fff
  style E fill:#22c55e,stroke:#15803d,color:#fff
```

---

## Install / Instalação

### 1) Clone / Clona

```bash
git clone https://github.com/manansbdb/observability-checklist.git
cd observability-checklist
```

### 2) Use the checklist / Usa o checklist

```bash
# open the bilingual checklist
open CHECKLIST.md   # or: code CHECKLIST.md
# optional notes
open examples/golden-signals.md
```

### Requirements / Requisitos

- `git`
- A markdown viewer / editor

---

## Quick start / Início rápido

```bash
git clone https://github.com/manansbdb/observability-checklist.git
cd observability-checklist
# start with CHECKLIST.md + examples/golden-signals.md
```

---

## Contents / Conteúdos

| Path | Purpose / Função |
|------|------------------|
| `CHECKLIST.md` | Full bilingual checklist / Checklist bilingue completo |
| `examples/golden-signals.md` | Golden signals notes / Notas dos golden signals |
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
