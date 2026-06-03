# Architecture

## Objetivo

Este documento descreve a arquitetura em camadas usada no frontend do YetzPay, com foco em:

- responsabilidades de cada camada;
- dependencias permitidas entre diretorios;
- fluxo de dados e de controle entre `domain`, `data`, `infra`, `main` e `presentation`;
- excecoes arquiteturais que ja existem no codigo e nao devem se espalhar.

O projeto segue um desenho predominante de casos de uso remotos com composicao por feature. O fluxo mais comum e:

`presentation -> main -> data -> infra -> API`

Os contratos e modelos de negocio ficam em `domain` e retornam para a interface pelo caminho inverso.

## Escopo desta pagina

Este arquivo funciona como ponto de entrada principal da documentacao arquitetural modular.

- centraliza o desenho dominante do frontend;
- concentra principios e regras de decisao que orientam qualquer alteracao;
- evita repetir playbooks de debugging, regras detalhadas de dependencia e catálogos de implementacao;
- delega detalhes operacionais para os documentos tematicos vinculados abaixo.

Use esta pagina primeiro quando a tarefa exigir alinhamento rapido sobre a arquitetura global antes de descer para uma feature, um fluxo de debugging ou uma area de risco.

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

### Leitura pratica do diagrama

- `presentation` renderiza a UI e dispara interacoes do usuario.
- `main` orquestra estado, navegacao, providers, modais e hooks de feature.
- `data/useCases` implementa os casos de uso usando contratos de `domain` e protocolos de `data`.
- `data/composition` monta os objetos concretos de feature e injeta `infra`.
- `infra` implementa acesso a HTTP, cache e adaptadores externos.
- `domain` define os modelos e contratos que sustentam o resto do sistema.

## Architectural Principles

- Comece pelo ponto que decide o comportamento, nao pelo componente que apenas renderiza ou encaminha a chamada.
- Regra de negocio deve nascer em `domain`, ser executada em `data` e ser orquestrada em `main`. `presentation` apenas consome esse fluxo.
- Ao integrar API, prefira `domain/useCases` -> `data/useCases` -> `data/composition` -> `main/hooks` em vez de chamar `infra` ou `data` direto da UI.
- Ao alterar estado global, providers, navegacao, modais ou sessao, a camada natural e `main`.
- Ao lidar com HTTP, storage, refresh de token ou bibliotecas externas, altere `infra` ou a composicao em `data`, nao a tela.
- Trate os acoplamentos atuais fora do desenho principal como excecao isolada. Nao replique acessos de `presentation` para `data/composition` nem imports de `main` a partir de `services` sem necessidade real.
- Quando houver duvida entre duas camadas, escolha a mais interna que ainda consiga expressar a regra sem conhecer detalhes de UI.

## Limites do documento de entrada

- Este arquivo nao substitui a referencia oficial de camadas em [layers.md](./layers.md).
- Este arquivo nao substitui a fonte unica de regras de importacao e acoplamento em [dependency-rules.md](./dependency-rules.md).
- Este arquivo nao substitui o guia de implementacao por tipo de mudanca em [feature-blueprint.md](./feature-blueprint.md).
- Este arquivo nao substitui o playbook de debugging, proposta de mudanca e validacao em [investigation-guide.md](./investigation-guide.md).
- Este arquivo nao substitui o catalogo de riscos e excecoes legadas em [risk-areas.md](./risk-areas.md) e [known-exceptions.md](./known-exceptions.md).

## Architectural Decision Rules

- Edite a camada que decide o comportamento. Nao edite a primeira camada onde o sintoma aparece.
- Mantenha `presentation` focada em renderizacao, callbacks e estado estritamente visual.
- Mantenha `main` responsavel por navegacao, modal, storage, estado compartilhado e orquestracao entre feature e UI.
- Mantenha `data/useCases` responsavel por endpoint, payload, parsing, mapeamento de erro e traducao de resposta.
- Mantenha `data/composition` responsavel por montar a feature concreta com `Remote*` e `AxiosHttpClient`.
- Mantenha `infra` responsavel por HTTP, `localStorage`, refresh de token e adaptadores externos.
- Nunca implemente regra de negocio nova em `presentation`.
- Nunca chame API direto de componente React, page, modal content ou provider visual.
- Nunca instancie `AxiosHttpClient` fora de `infra` e `data/composition`.
- Nunca acesse `StorageLocation` fora de `infra` e `main/contexts` sem necessidade arquitetural real.
- Sempre preserve o padrao local da feature antes de tentar "padronizar" o repositorio inteiro.
- Sempre estenda o fluxo existente da feature quando ele ja for `page -> provider -> hook -> composition -> Remote*`.
- Trate excecoes atuais como legado contido. Exemplo: `src/presentation/components/ConfirmEmail/index.tsx` instancia `new Profile()` diretamente, mas isso nao deve virar padrao novo.
- Use exemplos reais como ancora: `src/main/pages/Login/index.tsx` e uma page fina, `src/main/hooks/useAuth/useActionsAuth.ts` concentra a orquestracao, e `src/data/composition/auth.ts` centraliza a composicao concreta da feature.

## Como usar esta documentacao

- Se a duvida for sobre papel de camada, limites de responsabilidade ou o que cada diretorio deve fazer, consulte [layers.md](./layers.md).
- Se a duvida for sobre importacao, acoplamento, fluxo entre diretorios ou dependencias permitidas, consulte [dependency-rules.md](./dependency-rules.md).
- Se a tarefa for criar ou estender uma feature, consulte [feature-blueprint.md](./feature-blueprint.md).
- Se a tarefa for investigar bug, localizar o ponto de decisao ou definir validacao, consulte [investigation-guide.md](./investigation-guide.md).
- Se a tarefa exigir conter acoplamento, revisar escopo, evitar excecoes novas ou conduzir refatoracao com diff minimo, consulte [anti-patterns.md](./anti-patterns.md).
- Se a mudanca tocar auth, storage, maintenance, `PrivateRoutes`, providers globais ou `AxiosHttpClient`, consulte [risk-areas.md](./risk-areas.md) antes de editar.
- Se o fluxo atual parecer fugir do desenho ideal e voce precisar entender um legado ja aceito pelo codigo, consulte [known-exceptions.md](./known-exceptions.md).

## Additional Documentation

- [layers.md](./layers.md): referencia oficial das camadas `domain`, `data`, `infra`, `main` e `presentation`.
- [dependency-rules.md](./dependency-rules.md): matriz de dependencias, regras de importacao e violacoes recorrentes de acoplamento.
- [feature-blueprint.md](./feature-blueprint.md): guia de implementacao para nova API, tela, contexto, modal, integracao, persistencia local e fluxo autenticado.
- [investigation-guide.md](./investigation-guide.md): playbook de debugging, matriz de decisao, estrategia de validacao e expectativas operacionais para agentes.
- [anti-patterns.md](./anti-patterns.md): anti-patterns, regras de refatoracao, contencao de debito tecnico e regras de escopo.
- [risk-areas.md](./risk-areas.md): areas de alto impacto que exigem cuidado extra ao editar.
- [known-exceptions.md](./known-exceptions.md): catalogo das excecoes arquiteturais conhecidas e como trabalhar nelas sem ampliar o acoplamento.
