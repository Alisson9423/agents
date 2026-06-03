# Dependencies

## Objetivo

Mapa minimo das fronteiras arquiteturais. Carregue este arquivo quando a tarefa exigir validar imports, decidir em que camada algo deve viver ou conter acoplamento.

## Direcao dominante

O fluxo preferencial de dependencia para uma feature remota continua sendo:

`domain/useCases -> data/useCases -> data/composition -> main/hooks -> presentation`

## Dependencias permitidas por area

- `domain`: apenas `domain`.
- `data/protocols`: apenas `data/protocols` e tipos basicos.
- `data/useCases`: `domain`, `data/protocols` e utilitarios de suporte quando necessario.
- `data/composition`: `data/useCases`, `infra` e `domain`.
- `infra`: `data/protocols`, `domain`, `infra` e `services` tecnicos.
- `main/routes`, `main/pages`, `main/providers`: `presentation`, `main`, `domain` e `infra`.
- `main/hooks`, `main/contexts`: `data`, `domain`, `main`, `infra` e `services` quando o fluxo exigir.
- `presentation`: `presentation`, `main`, `domain`, `services`, `utils`, `global` e `theme`.

## Fronteiras que nao podem ser quebradas

- `domain` nao deve depender de `data`, `infra`, `main` ou `presentation`.
- `data` e `infra` nao devem depender de `main` nem de `presentation`.
- `presentation` nao deve depender de `data` nem de `infra`.
- `main/hooks` nao devem importar componentes, assets ou configuracoes de `presentation` para expressar regra de negocio.

## Interacoes proibidas

- Nunca chame API direto de componente React, page, modal content ou provider visual.
- Nunca implemente regra de negocio nova em `presentation`.
- Nunca instancie `AxiosHttpClient` fora de `infra` e `data/composition`.
- Nunca acesse `StorageLocation` fora de `infra` e `main/contexts` sem necessidade arquitetural real.

## Guardrails de acoplamento

- Se o arquivo atual apenas renderiza ou encaminha a chamada, ele nao deve puxar dependencias mais internas para resolver comportamento.
- Ao integrar API, prefira o fluxo de feature existente em vez de chamar `infra` ou `data` direto da UI.
- Preserve o padrao local da feature antes de tentar padronizar o repositorio inteiro.
- Trate acoplamentos atuais fora do desenho principal como legado contido e consulte [risk.md](./risk.md) quando eles aparecerem.# Architecture Dependencies

## Quando carregar

Carregue este modulo ao decidir onde um arquivo deve morar, quais imports sao aceitos ou se um acoplamento respeita os limites da arquitetura.

## Direcao dominante

- Fluxo preferencial: `presentation -> main -> data -> infra -> API`.
- `domain` define contratos, modelos e erros e nao deve ser puxado para camadas mais externas.
- Quando houver duvida entre duas camadas, escolha a mais interna que ainda consiga expressar a regra sem conhecer detalhes de UI.

## Limites por camada

- `domain`: depende apenas de `domain`.
- `data/protocols`: fica restrito a contratos tecnicos e tipos basicos.
- `data/useCases`: depende de `domain` e `data/protocols` para implementar comportamento remoto.
- `data/composition`: conecta `data/useCases` a implementacoes concretas de `infra`.
- `infra`: implementa protocolos e adaptadores tecnicos sem conhecer a UI.
- `main`: orquestra navegacao, modal, storage, estado compartilhado e fluxo entre feature e interface.
- `presentation`: consome estado e callbacks de `main` e deve permanecer visual.

## Interacoes proibidas

- `presentation` nao deve depender de `data` ou `infra`.
- `data/useCases`, `data/composition` e `infra` nao devem depender de `main` ou `presentation`.
- `domain` nao deve depender de `data`, `infra`, `main` ou `presentation`.
- `main/hooks` nao deve puxar assets, formularios ou configuracoes de `presentation` para expressar regra de negocio.
- Nunca chame API direto de componente React, page, modal content ou provider visual.
- Nunca implemente regra de negocio nova em `presentation`.
- Nunca instancie `AxiosHttpClient` fora de `infra` e `data/composition`.
- Nunca acesse `StorageLocation` fora de `infra` e `main/contexts` sem necessidade arquitetural real.

## Regras de acoplamento

- Regra de negocio nasce em `domain`, e executada em `data`, e orquestrada em `main`; `presentation` apenas consome o fluxo.
- Se um arquivo apenas renderiza ou encaminha a chamada, ele nao deve importar uma camada mais interna para decidir comportamento.
- Preserve o padrao local da feature antes de tentar padronizar o repositorio inteiro.
- Se a feature ja segue `page -> provider -> hook -> composition -> Remote*`, estenda esse caminho em vez de contorna-lo.

## Modulos de apoio

- `services`, `utils`, `global` e `theme` podem apoiar a feature, mas nao devem virar destino padrao para logica de negocio que deveria morar em `domain`, `data` ou `main`.

## Escalonamento

Se este resumo nao bastar, desca para [dependency-rules.md](./dependency-rules.md), [layers.md](./layers.md) e [known-exceptions.md](./known-exceptions.md).
