# 🏗️ IFC Diff — Pipeline Multi-Agente com LangGraph

> **Projeto Integrador — Aula 4 | Master Internacional em IA para Arquitectura e Construção**  
> Zigurat Institute of Technology · MAICPT M5T2 — Agentic IA

---

## 🎯 Objectivo

Pipeline multi-agente com **LangGraph** que compara duas versões de Arquitectura do mesmo edifício (`.ifc`) e gera automaticamente:

- **Relatório `.docx`** com análise narrativa gerada por LLM (Claude Sonnet)
- **Checklist `.xlsx`** com diferenças categorizadas em 5 folhas temáticas

### Cenário

Dois ficheiros IFC do mesmo projecto em fases diferentes:

| Ficheiro | Fase | Conteúdo |
|----------|------|----------|
| `edificio_v1.ifc` | Estudo Prévio | 2 pisos · 24 paredes · 10 portas · 14 janelas · 2 lajes · 12 espaços |
| `edificio_v2.ifc` | Proj. Execução | 3 pisos · 28 paredes · 11 portas · 20 janelas · 3 lajes · 14 espaços |

Alterações em V2: adição do Piso 2 (Cobertura a +6.0m), 4 novas paredes, 1 porta de acesso, 6 novas janelas, 1 laje de cobertura, 2 novos espaços.

---

## 🏛️ Arquitectura do Sistema

```
START
  │
  ▼
┌──────────────────────────┐
│  Agente 1 — Extrator BIM │  ← ifcopenshell.open() nos dois .ifc
│                          │    Extrai entidades, pavimentos, GlobalIds
└──────────┬───────────────┘
           │
           ▼
┌──────────────────────────┐
│  Agente 2 — Comparador   │  ← Deteta diferenças por tipo, pavimento e GlobalId
│                          │    Calcula deltas e percentagens de variação
└──────────┬───────────────┘
           │
    [Edge Condicional]
    router_diferencas()
           │
    ┌──────┴──────────┐
    │                 │
    ▼                 ▼
┌──────────┐   ┌─────────────────┐
│ Agente 3 │   │  Sem Diferenças │
│   LLM    │   │ (nó alternativo)│
│  Claude  │   └────────┬────────┘
└────┬─────┘            │
     └─────────┬─────────┘
               ▼
┌──────────────────────────┐
│  Agente 4 — Relator      │  ← Gera .docx + .xlsx
└──────────┬───────────────┘
           │
          END
```

**Porquê LangGraph?**  
Pipeline com fluxo definido, decisão condicional (`router_diferencas`) e estado partilhado (`EstadoIFCDiff`) entre agentes. O CrewAI seria mais adequado para roles/personas colaborativas — o LangGraph é a escolha certa para pipelines sequenciais com bifurcação.

---

## 📦 Dependências

```
langgraph>=0.2
langchain>=0.3
langchain-anthropic>=0.2
anthropic>=0.40
ifcopenshell
python-docx>=1.1
openpyxl>=3.1
pandas>=2.0
ipywidgets>=8.0
```

---

## 🚀 Como Executar

### Google Colab (recomendado)

**1. Abrir o notebook**

Acede ao [Google Colab](https://colab.research.google.com), vai a `Ficheiro → Carregar notebook` e selecciona `ifc_diff_agentes.ipynb`.

**2. Configurar a API Key da Anthropic**

Usa os **Secrets** do Colab (cadeado 🔒 no menu lateral):
- Nome: `ANTHROPIC_API_KEY`
- Valor: a tua chave em [console.anthropic.com](https://console.anthropic.com)

Ou deixa a célula pedir automaticamente via input.

**3. Carregar os ficheiros IFC**

Na **Parte 2** do notebook, clica em `Escolher ficheiros` e faz upload de:
- `edificio_v1.ifc`
- `edificio_v2.ifc`

**4. Executar o pipeline**

```
Runtime → Run all
```

O pipeline corre automaticamente os 4 agentes em sequência e gera os outputs.

**5. Descarregar os outputs**

No painel de ficheiros do Colab (ícone 📁 no lado esquerdo):
- Clica com o botão direito em `relatorio_diff_ifc.docx` → **Download**
- Clica com o botão direito em `checklist_diff_ifc.xlsx` → **Download**

---

### Ambiente Local

```bash
# 1. Clonar o repositório
git clone https://github.com/<usuario>/ifc-diff-agentes
cd ifc-diff-agentes

# 2. Instalar dependências
pip install -r requirements.txt

# 3. Configurar API Key
export ANTHROPIC_API_KEY="sua-chave-aqui"

# 4. Abrir o notebook
jupyter notebook ifc_diff_agentes.ipynb
```

---

## 📁 Estrutura do Repositório

```
ifc-diff-agentes/
│
├── ifc_diff_agentes.ipynb     # Notebook principal (comentado)
├── README.md                  # Este ficheiro
├── requirements.txt           # Dependências Python
│
├── edificio_v1.ifc            # Arquitectura — Estudo Prévio (2 pisos)
├── edificio_v2.ifc            # Arquitectura — Proj. Execução (3 pisos)
│
└── outputs/
    ├── relatorio_diff_ifc.docx   # Relatório de diferenças (gerado pelo pipeline)
    └── checklist_diff_ifc.xlsx   # Checklist por categoria (gerado pelo pipeline)
```

---

## 📊 Outputs Gerados

### `relatorio_diff_ifc.docx`

| Secção | Conteúdo |
|--------|----------|
| 1. Resumo Executivo | Delta total de entidades e variação percentual |
| 2. Análise Técnica | Narrativa gerada pelo LLM com impacto e recomendações |
| 3. Diferenças por Tipo | Tabela com contagens V1/V2/Delta por tipo IFC |
| 4. Pavimentos | Pavimentos adicionados/removidos com elevações |
| 5. Elementos por GlobalId | Elementos identificados individualmente |
| 6. Arquitectura do Sistema | Descrição técnica do pipeline |

### `checklist_diff_ifc.xlsx` — 5 folhas

| Folha | Conteúdo |
|-------|----------|
| Resumo | Metadados do projecto e estatísticas gerais |
| Diferenças por Tipo | Tabela colorida por status com fórmulas Excel |
| Elementos Individuais | Elementos adicionados/removidos por GlobalId |
| Pavimentos | Comparação de storeys com elevações |
| Log Execução | Registo detalhado de cada etapa do pipeline |

---

## 🔑 Critérios de Avaliação Cobertos

| Critério | Descrição | Como é coberto |
|----------|-----------|----------------|
| Funcionamento Técnico | 4 pts | 4 agentes LangGraph + IfcOpenShell + edge condicional |
| Qualidade do Output | 2 pts | .docx com narrativa LLM + .xlsx com 5 folhas formatadas |
| Documentação README | 2 pts | Este README + código totalmente comentado no notebook |
| Reflexão Crítica | 2 pts | Secção 7 do notebook: limitações reais + extensões propostas |

---

## ⚠️ Limitações Conhecidas

1. **GlobalId dependente do software BIM** — algumas ferramentas re-geram GlobalIds na exportação, invalidando a comparação por identidade. Extensão: fallback por nome + posição espacial.
2. **Sem comparação geométrica** — o sistema compara metadados, não geometria. Extensão: integrar `ifcopenshell.geom` para detectar deslocamentos dimensionais.
3. **IFC2X3 e IFC4 apenas** — não suporta IFC4X3 (infra-estruturas). Extensão: mapear tipos específicos IFC4X3.
4. **Limite de contexto LLM** — modelos com centenas de entidades podem exceder o contexto do LLM. Extensão: chunking por categoria antes de enviar ao Claude.

---

## 📚 Referências

- [IfcOpenShell](https://ifcopenshell.org/)
- [LangGraph](https://langchain-ai.github.io/langgraph/)
- [buildingSMART IFC Standard](https://www.buildingsmart.org/standards/bsi-standards/industry-foundation-classes/)
- [Anthropic Claude API](https://docs.anthropic.com)

---

*Desenvolvido para o Master Internacional em IA para Arquitectura e Construção — Zigurat Institute of Technology*
