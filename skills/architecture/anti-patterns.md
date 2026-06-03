# Anti-Patterns (Execution Guard Layer)

## Objetivo

Definir comportamentos proibidos durante implementação e investigação.

Este arquivo NÃO descreve o sistema.
Ele restringe como o sistema deve ser modificado.

---

# PRINCÍPIO CENTRAL

> O objetivo é reduzir escopo, não entender o sistema inteiro.

---

# NUNCA FAZER

## Arquitetura e fluxo

- Criar fluxo novo quando fluxo existente já resolve o problema
- Alterar várias camadas sem confirmação de causa raiz
- Reorganizar arquitetura para corrigir bug local
- Criar abstração sem uso imediato comprovado

---

## HTTP e infra

- Usar HTTP direto em `main` ou `presentation`
- Criar client HTTP fora de `infra` ou `data/composition`
- Duplicar lógica de request em hooks ou components

---

## Storage e estado

- Usar `localStorage` diretamente fora de `infra`
- Replicar lógica de storage em múltiplos contexts
- Criar storage paralelo ao `StorageContext`

---

## Feature duplication

- Recriar `Remote*` já existente em outra composição
- Criar novo fluxo paralelo para mesma feature
- Duplicar parsing de API em `main` ou `presentation`

---

## Providers e contexto global

- Criar provider global para estado local de feature
- Mover lógica de hook para provider sem necessidade clara
- Fragmentar estado já consolidado em `userSide providers`

---

## Investigação incorreta

- Percorrer todas as camadas antes de identificar decisão
- Abrir múltiplos fluxos da mesma feature sem necessidade
- Seguir pipeline completo quando decisão já foi encontrada

---

# REGRA DE ESCOPAMENTO

- Resolver apenas o problema solicitado
- Evitar qualquer alteração estrutural não necessária
- Não expandir diff para “melhorar arquitetura”

---

# CONTENÇÃO DE COMPLEXIDADE

- Preferir extensão de comportamento existente
- Evitar criação de novos fluxos paralelos
- Evitar duplicação de lógica já presente em `data/composition`

---

# REGRA DE OURO

> Se a mudança não reduz ou resolve o problema diretamente, ela não deve existir no diff.
