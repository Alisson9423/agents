# Known Exceptions

## Related Documentation

- [architecture.md](./architecture.md)
- [layers.md](./layers.md)
- [dependency-rules.md](./dependency-rules.md)
- [anti-patterns.md](./anti-patterns.md)

## Natureza deste documento

As exceções abaixo existem no código atual e representam acoplamentos legados controlados.

Elas não são padrões aceitáveis de arquitetura.

Elas existem apenas porque o sistema já depende delas.

O objetivo deste documento é conter, não expandir.

---

## Regra principal

Sempre que encontrar uma exceção:

- não replique o padrão
- não crie uma segunda versão do mesmo desvio
- não mova o problema para outra camada
- não normalize o comportamento como “nova forma de fazer”

Se houver mudança, ela deve reduzir acoplamento, nunca duplicá-lo.

---

## Estratégia ao lidar com exceções

Quando uma exceção for tocada:

1. mantenha o escopo local
2. evite propagar o acoplamento para novas features
3. prefira adaptação no ponto de uso
4. só refatore estrutura se não alterar comportamento
5. nunca crie um novo caminho paralelo equivalente

---

## Exceção 1: domain importando data/protocols

### Problema

`src/domain/errors/*` importa `@/data/protocols/http`.

Isso quebra o isolamento ideal de `domain`, que deveria depender apenas de `domain`.

### Arquivos afetados

- `src/domain/errors/*`
- `src/data/protocols/http`

### Motivo histórico

Esse acoplamento existe para permitir uso de `HttpStatusCode` e `HttpResponse` dentro de erros de domínio.

É um débito técnico existente e isolado.

### Regra de contenção

- não crie novos imports de `data` dentro de `domain`
- não replique esse padrão em novos erros ou modelos
- não mova essa dependência para outras partes do domínio

### Direção de evolução (quando seguro)

Se houver refatoração futura:

- extrair contratos mínimos para `domain`
- ou criar abstração neutra de erro sem dependência de HTTP

Mas nunca espalhar o acoplamento atual.

---

## Exceção 2: presentation instanciando composition diretamente

### Problema

`src/presentation/components/ConfirmEmail/index.tsx` instancia `new Profile()` diretamente.

Isso quebra o fluxo esperado:

main → data → infra → presentation

### Arquivos afetados

- `src/presentation/components/ConfirmEmail/index.tsx`

### Motivo histórico

Acoplamento legado localizado mantido por compatibilidade.

### Regra de contenção

- não replicar instância de composition dentro de `presentation`
- não criar novos componentes com `new *()` de data layer
- preferir sempre callbacks vindos de `main/hooks`

### Direção de evolução

Mover lógica para `main/hooks` quando houver mudança funcional relevante.

---

## Exceção 3: hook de presentation instanciando composition

### Problema

`src/presentation/components/Dashboard/Hook/useActionsCards.ts`
instancia `new CardOperation()` diretamente.

### Arquivos afetados

- `src/presentation/components/Dashboard/Hook/useActionsCards.ts`

### Motivo histórico

Implementação legada do dashboard.

### Regra de contenção

- não expandir esse padrão para outros hooks de UI
- não usar composition dentro de presentation como padrão arquitetural
- manter essa exceção isolada ao arquivo existente

### Direção de evolução

- centralizar novas regras em `main/hooks`
- reduzir dependência direta da UI com composition quando possível

---

## Exceção 4: main/hooks dependendo de presentation (assets/configs)

### Problema

Hooks em `main` importam assets, options e configurações de `presentation`.

Exemplos:

- `useOnReady`
- `useTransfer`
- `useTransferBetweenWallets`
- `useNotification`
- `useTep`

### Motivo histórico

Acoplamento incremental entre orquestração e UI ao longo da evolução do sistema.

### Regra de contenção

- não usar assets de presentation em novos hooks de main
- não mover lógica de UI para dentro de hooks
- manter main como camada neutra de orquestração sempre que possível

### Direção de evolução

- extrair configurações visuais para camada de presentation
- ou encapsular em adapters locais de feature

---

## Exceção 5: services dependendo de tipos de main

### Problema

`src/services/server/index.ts` importa tipos de modal de `main`.

### Motivo histórico

Necessidade de compatibilidade com fluxo existente.

### Regra de contenção

- não adicionar novas dependências de main dentro de services
- não transformar services em extensão de UI state
- manter services como camada técnica, não orquestradora

### Direção de evolução

- mover contratos para camada neutra quando possível
- ou quebrar dependência incrementalmente por feature

---

## Regra de ouro

Exceção nunca é permissão.

Exceção é limite.

Se o código novo começar a parecer uma exceção existente:

→ pare  
→ volte para o fluxo arquitetural correto  
→ não replique o desvio
