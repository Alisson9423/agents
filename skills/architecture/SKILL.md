# Architecture Skill Gate

## Objetivo

Este arquivo é um **gate de decisão arquitetural sob demanda**.

Ele NÃO é uma documentação explicativa.

Ele define:

- qual módulo carregar
- quando escalar contexto
- quando parar

---

# REGRAS INVARIANTES (HARD CONSTRAINTS)

- É proibido carregar mais de 1 módulo na primeira leitura
- É proibido carregar múltiplos módulos "preventivamente"
- É proibido combinar módulos para “ter visão melhor”
- Escalonamento só ocorre após falha objetiva no módulo atual
- O agent deve sempre tentar resolver localmente antes de expandir contexto

---

# MÓDULOS BASE (único nível inicial permitido)

- `core.md`
- `data-layer.md`
- `dependencies.md`
- `risk.md`

---

# CRITÉRIO DE SELEÇÃO INICIAL (OBRIGATÓRIO)

Escolha **exatamente 1 módulo inicial** com base no tipo de decisão:

## core.md

Use apenas quando:

- precisar entender fluxo principal do sistema
- iniciar análise arquitetural geral antes de qualquer decisão
- não houver indicação clara de camada envolvida

---

## data-layer.md

Use quando envolver:

- Remote\*, API calls
- parsing de payload
- statusCode / error mapping
- useCases
- composition layer
- transformação de dados

---

## dependencies.md

Use quando envolver:

- regras de importação
- direção de dependência
- acoplamento entre módulos
- dúvidas de onde código pode ou não depender

---

## risk.md

Use quando envolver:

- auth
- storage
- providers globais
- AxiosHttpClient
- PrivateRoutes
- legacy crítico
- qualquer alteração de alto impacto sistêmico

---

# FLUXO DE EXECUÇÃO OBRIGATÓRIO

## Passo 1 — Seleção única

Selecionar exatamente 1 módulo inicial

## Passo 2 — Resolução local

Tentar resolver completamente dentro do módulo escolhido

## Passo 3 — Decisão de parada ou escalonamento

### PARAR se:

- a regra foi encontrada e aplicada
- a decisão está clara
- não há ambiguidade

### ESCALAR apenas se:

- não existe regra aplicável no módulo atual
  OU
- há conflito direto de regras
  OU
- falha em 2 tentativas de resolução local

---

## Passo 4 — Escalonamento controlado

Se necessário escalar:

- escolher **apenas 1 novo módulo**
- repetir o fluxo novamente
- nunca carregar mais de 2 módulos no total por tarefa

---

# PROIBIÇÕES DE COMPORTAMENTO

- Não explorar outros arquivos "por curiosidade"
- Não abrir múltiplos módulos para comparação
- Não criar contexto global implícito
- Não inferir regras fora do módulo atual sem fallback explícito
- Não iniciar análise ampla do repositório

---

# PRINCÍPIO CENTRAL

> Contexto não é conhecimento global.
> Contexto é uma ferramenta temporária de decisão.

---

# ESCALONAMENTO AVANÇADO (somente se necessário)

Use apenas após falha do fluxo base:

- `layers.md` → visão completa de responsabilidades
- `feature-blueprint.md` → padrões de implementação
- `investigation-guide.md` → debugging estruturado
- `anti-patterns.md` → contenção de escopo
- `risk-areas.md` → análise profunda de impacto
- `known-exceptions.md` → comportamento legado

---

# REGRA FINAL

Se houver dúvida entre escalar ou não escalar:

SEMPRE tentar resolver localmente primeiro.
