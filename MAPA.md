# Mapa

## 1. Estrutura de pastas

```text
├── agentes/                    ← Configuração de agentes IA
│   └── apolo/                  ← Apolo (agente principal)
│
├── empresa/                    ← Contexto geral (cross-area)
│   ├── contexto/               ← empresa.md, equipe.md, metricas.md
│   ├── skills/                 ← Skills gerais da empresa
│   ├── scripts/                ← Automações
│   ├── projects/               ← Projetos ativos
│   └── docs/                   ← Documentação interna
│
└── areas/                      ← Uma pasta por área da empresa
    ├── marketing/
    ├── produto/
    ├── financeiro/
    ├── operacoes/
    └── atendimento/
```

## 2. Estrutura Base - Regra Obrigatória

Toda área e sub-área sempre tem 3 pastas base:

| Pasta | O que é | Exemplo |
| :--- | :--- | :--- |
| `contexto/` | O que é a área, KPIs, equipe, ferramentas | `contexto/geral.md` |
| `rotinas/` | O que o agente está fazendo - crons ativos, automações, frequência, horários | `rotinas/daily-report.md` |
| `skills/` | O que o agente sabe fazer - habilidades disponíveis para execução | `skills/gerar-criativos.md` |

### Diferença entre Skills e Rotinas

* **Skill** = capacidade. "Sei gerar relatório de Meta Ads."
* **Rotina** = execução ativa. "Gero relatório de Meta Ads todo dia às 8h e 20h."
* Uma skill pode existir sem rotina (executada sob demanda).
* Toda rotina referencia uma skill ou processo.
