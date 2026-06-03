# Feature Blueprint (COD Execution Guide)

## Objetivo

Este documento define apenas o fluxo mínimo para criar ou alterar uma feature.

Ele NÃO deve ser usado para entender o sistema inteiro.

---

# REGRAS INVARIANTES

- Não use este arquivo para estudar o sistema completo
- Não extraia fluxo de features existentes como referência completa
- Não carregar múltiplos padrões ao mesmo tempo
- Sempre escolher o menor caminho de implementação

---

# PRINCÍPIO CENTRAL

> Toda feature deve ser construída no menor nível possível de camada.

---

# FLUXO MÍNIMO DE FEATURE

## 1. Domain (somente se necessário)

Criar apenas quando existir:

- novo modelo
- novo contrato
- novo use case

---

## 2. Data

Responsável por:

- execução do use case
- request/response mapping
- erro técnico

---

## 3. Composition

Responsável por:

- juntar implementações
- conectar HttpClient / infra
- expor feature pronta

---

## 4. Main (orquestração)

Responsável por:

- hooks
- estado
- fluxo de UI
- storage / navigation

---

## 5. Presentation

Responsável por:

- UI pura
- eventos → callbacks
- sem regra de negócio

---

# REGRA DE ESCOPAMENTO

- Pare assim que a feature estiver funcional
- Não adicionar abstração extra “por padrão”
- Não criar camada se não houver necessidade clara

---

# FLUXO DE EXECUÇÃO

1. Identificar menor mudança possível
2. Verificar se já existe feature similar
3. Reutilizar estrutura existente SEM copiar lógica completa
4. Implementar apenas o delta necessário
5. Parar

---

# PROIBIÇÕES

- Não usar este arquivo como catálogo de sistema
- Não explorar features existentes como referência completa
- Não combinar múltiplos fluxos para “entender melhor o padrão”
- Não criar nova abstração sem problema real

---

# REGRA DE OURO

> Feature boa é a que resolve o problema com o mínimo de expansão de contexto.
