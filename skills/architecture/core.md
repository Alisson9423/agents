# Core

## Objetivo

Resumo minimo da arquitetura em camadas para entendimento rapido do sistema.

## Desenho dominante

O frontend segue um desenho predominante de casos de uso remotos com composicao por feature.

O fluxo operacional mais comum e:

`presentation -> main -> data -> infra -> API`

Contratos, modelos e erros de negocio ficam em `domain` e retornam para a interface pelo caminho inverso.

## Visao geral

```mermaid
flowchart LR
    P[presentation\ncomponents, styles, assets] --> M[main\nroutes, pages, providers, contexts, hooks]
    M --> C[data/composition]
    C --> U[data/useCases]
    C --> I[infra\nhttp, cache]
    U --> DP[data/protocols]
    U --> D[domain\nmodels, useCases, errors]
    I -. implementa protocolos .-> DP
    I --> D
    M --> D
    P --> D
```

## Modelo conceitual das camadas

- `presentation`: renderiza a UI e transforma interacoes do usuario em consumo de callbacks, hooks e contextos.
- `main`: orquestra navegacao, providers, modais, hooks de feature e estado compartilhado.
- `data/useCases`: executa os casos de uso usando contratos de `domain` e protocolos de `data`.
- `data/composition`: monta a feature concreta e injeta implementacoes de `infra`.
- `infra`: implementa HTTP, cache, storage e adaptadores externos.
- `domain`: define modelos, contratos e erros de negocio reutilizados pelo restante do sistema.

## Leitura pratica

- Regra de negocio nasce em `domain`, e executada em `data` e e orquestrada em `main`.
- `presentation` consome o fluxo pronto; nao deve virar a origem da regra.
- Para comportamento de `Remote*` e composicao, carregue [data-layer.md](./data-layer.md).
- Para limites de importacao e acoplamento, carregue [dependencies.md](./dependencies.md).
- Para auth, storage, providers globais e legado sensivel, carregue [risk.md](./risk.md).# Architecture Core

## Quando carregar

Carregue este modulo apenas para entender o desenho dominante do sistema antes de descer para regras de implementacao.

## Visao geral

O frontend segue um desenho predominante de casos de uso remotos com composicao por feature.

Fluxo principal:

`presentation -> main -> data -> infra -> API`

Os contratos, modelos e erros de negocio vivem em `domain` e retornam para a interface pelo caminho inverso.

## Modelo conceitual das camadas

- `presentation`: renderiza a UI e dispara interacoes do usuario.
- `main`: orquestra navegacao, providers, modais, hooks de feature e estado compartilhado.
- `data`: executa os contratos de negocio usando protocolos e composicao concreta.
- `infra`: implementa HTTP, cache, storage e adaptadores externos.
- `domain`: define modelos, contratos de casos de uso e erros que sustentam o resto do sistema.

## Leitura pratica do fluxo

- Regra de negocio nasce em `domain`, e executada em `data`, e orquestrada em `main`.
- `presentation` consome o fluxo pronto e deve permanecer focada em comportamento visual.
- Ao alterar estado global, sessao, providers, modais ou navegacao, a camada natural e `main`.
- Ao lidar com HTTP, storage, refresh de token ou bibliotecas externas, o ponto natural e `infra` ou a composicao em `data`.

## Exemplos ancora

- `src/main/pages/Login/index.tsx` representa a page fina que conecta provider e UI.
- `src/main/hooks/useAuth/useActionsAuth.ts` concentra a orquestracao da feature.
- `src/data/composition/auth.ts` centraliza a composicao concreta da feature.
