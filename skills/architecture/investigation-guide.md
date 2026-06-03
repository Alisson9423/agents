# Investigation Guide (Minimal Decision Tracing)

## Objetivo

Encontrar o ponto de decisão da feature com o menor número possível de saltos entre camadas.

Este arquivo NÃO é para mapear o sistema inteiro.

---

# REGRAS INVARIANTES

- Não percorrer todas as camadas por padrão
- Não seguir fluxo completo se a decisão já for evidente
- Não abrir múltiplos caminhos em paralelo
- Sempre parar ao encontrar o primeiro ponto de decisão real

---

# PRINCÍPIO CENTRAL

> Investigar não é explorar. É localizar decisão.

---

# COMO INVESTIGAR

## Passo 1 — Encontrar gatilho

Comece por:

- página
- hook
- contexto
- composição
- Remote\*

---

## Passo 2 — Identificar quem decide

Procure:

- branch (if/switch)
- modal
- redirect
- storage write
- API mapping
- state mutation

---

## Passo 3 — Parar ou descer

- Se encontrou decisão → STOP
- Se só existe wiring → descer 1 camada
- Se só existe render → continuar descendo

---

# REGRA DE STOP

Pare imediatamente quando encontrar:

- escolha de fluxo
- efeito colateral (modal, redirect, storage)
- transformação de payload
- decisão de erro
- mudança de estado global

---

# FLUXO MÍNIMO DE DEBUG

Use apenas como referência leve:

Não é obrigatório percorrer tudo.

---

# PROIBIÇÕES

- Não mapear todo o fluxo antes de agir
- Não abrir todos os arquivos da cadeia
- Não seguir pipeline completo se decisão já foi encontrada
- Não usar este guia como “checklist de leitura do sistema”

---

# HEURÍSTICAS DE LOCALIZAÇÃO

- Se afeta UI → provavelmente main/hooks
- Se afeta regra de decisão → provavelmente data
- Se afeta API → data/useCases
- Se afeta token/storage/http → infra
- Se afeta renderização → presentation (raramente raiz)

---

# REGRA FINAL

> O objetivo é encontrar o ponto que muda o comportamento, não entender todo o fluxo.
