# Data Layer

## Objetivo

Resumo minimo da camada `data` para tarefas que tocam casos de uso remotos, protocolos e composicao.

## Papel da camada

A camada `data` implementa os casos de uso definidos em `domain`, traduz respostas remotas em modelos e erros do sistema, define os protocolos de acesso a dados e compoe as features com dependencias concretas.

## Estrutura interna

- `data/protocols`: contratos como `HttpClient`, `HttpResponse`, cache e interfaces tecnicas que desacoplam a logica do adaptador concreto.
- `data/useCases`: implementacoes `Remote*`; recebem parametros do `main`, definem endpoint e payload, fazem parsing, mapeiam `statusCode`, convertem a resposta e lancam erros coerentes para as camadas acima.
- `data/composition`: monta a feature concreta por composicao, conecta `Remote*` com `infra` e concentra a instanciacao de `AxiosHttpClient`.

## Fluxo esperado

- `main` dispara o caso de uso e entrega os parametros da feature.
- `data/useCases` trabalha contra contratos de `domain` e protocolos de `data`.
- `infra` fornece as implementacoes concretas consumidas pela composicao.
- O resultado sobe de volta como modelos ou erros coerentes para `main` e, depois, para a UI.

## Regras da camada

- Endpoint, payload, parsing, `statusCode` e mapeamento de erro remoto pertencem a `data/useCases`.
- `data/composition` existe para concretizar a feature e injetar adaptadores, nao para receber regra de UI.
- O fluxo preferencial continua sendo `domain/useCases` -> `data/useCases` -> `data/composition` -> `main/hooks`.
- Quando houver duvida entre `data` e outra camada, escolha a mais interna que ainda consiga expressar a regra sem conhecer detalhes de UI.

## Guardrails

- Prefira trabalhar contra protocolos e deixar a concretizacao em `composition`.
- Preserve o padrao local da feature quando ela ja segue `page -> provider -> hook -> composition -> Remote*`.
- Para regras completas de importacao e fronteira entre diretorios, carregue [dependencies.md](./dependencies.md).
- Para areas sensiveis como auth, storage e cliente HTTP, carregue [risk.md](./risk.md).# Data Layer

## Quando carregar

Carregue este modulo ao tocar `data/useCases`, `data/composition`, `Remote*`, parsing remoto, payload, status code ou injecao de dependencias concretas.

## Papel da camada `data`

- implementar os casos de uso definidos em `domain`;
- traduzir respostas remotas em modelos e erros do sistema;
- definir protocolos que desacoplam a logica de acesso a dados;
- compor classes de feature com dependencias concretas.

## Subpartes da camada

### `data/protocols`

- Define contratos tecnicos como `HttpClient`, `HttpResponse`, cache e similares.
- Deve permanecer neutra para que `useCases` trabalhem contra interfaces, nao contra bibliotecas concretas.

### `data/useCases`

- Implementa os contratos de `domain`.
- E dona de endpoint, payload, parsing, `statusCode`, mapeamento de erro remoto e traducao da resposta para os modelos do sistema.
- Recebe parametros de `main` e devolve modelos ou erros coerentes para as camadas acima.

### `data/composition`

- Monta a feature concreta usando classes `Remote*` e dependencias de `infra`.
- E o ponto onde `AxiosHttpClient` e outros adaptadores concretos entram no fluxo.
- Expondo a composicao pronta, evita que a UI precise instanciar detalhes tecnicos.

## Regras de fluxo

- O caminho preferencial para feature remota continua sendo `domain/useCases` -> `data/useCases` -> `data/composition` -> `main/hooks`.
- Ao integrar API, estenda o fluxo existente da feature em vez de chamar `infra` ou `data` direto da UI.
- `data/useCases` deve trabalhar contra contratos de `domain` e protocolos de `data`; a concretizacao tecnica entra em `composition` com apoio de `infra`.
- `data/composition` existe para injetar implementacoes concretas e manter `presentation` e `main/pages` livres de wiring tecnico.

## Exemplos ancora

- `src/data/composition/auth.ts` e `src/data/composition/onReady.ts` ilustram o padrao dominante: reunir varios `Remote*` em uma composicao de feature com um unico `AxiosHttpClient`.
