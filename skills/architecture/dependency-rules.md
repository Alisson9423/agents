# Dependency Rules

## Related Documentation

- [architecture.md](./architecture.md)
- [layers.md](./layers.md)
- [anti-patterns.md](./anti-patterns.md)
- [known-exceptions.md](./known-exceptions.md)

## Matriz de dependencia recomendada

As regras abaixo refletem o desenho dominante que deve ser preservado quando novas features forem adicionadas.

| Origem                          | Pode depender de                                                         | Nao deve depender de                                 |
| ------------------------------- | ------------------------------------------------------------------------ | ---------------------------------------------------- |
| `domain`                        | `domain`                                                                 | `data`, `infra`, `main`, `presentation`              |
| `data/protocols`                | `data/protocols`                                                         | `domain`, `infra`, `main`, `presentation`            |
| `data/useCases`                 | `domain`, `data/protocols`, `services`                                   | `main`, `presentation`                               |
| `data/composition`              | `data/useCases`, `infra`, `domain`                                       | `main`, `presentation`                               |
| `infra`                         | `data/protocols`, `domain`, `infra`, `services`                          | `main`, `presentation`                               |
| `main (routes/pages/providers)` | `presentation`, `main`, `domain`, `infra`                                | dependencia direta de detalhes de API fora de `data` |
| `main (hooks/contexts)`         | `data`, `domain`, `main`, `infra`, `services`                            | `presentation` como origem de regra de negocio       |
| `presentation`                  | `presentation`, `main`, `domain`, `services`, `utils`, `global`, `theme` | `data`, `infra`                                      |

## Allowed Dependencies

- `domain`: apenas `domain`.
- `data/protocols`: apenas `data/protocols` e tipos basicos.
- `data/useCases`: `domain`, `data/protocols` e `services` quando necessario.
- `data/composition`: `data/useCases`, `infra` e `domain`.
- `infra`: `data/protocols`, `domain`, `infra` e `services` de suporte tecnico.
- `main/routes`, `main/pages` e `main/providers`: `presentation`, `main`, `domain` e `infra`.
- `main/hooks` e `main/contexts`: `data`, `domain`, `main`, `infra` e `services` quando o fluxo exigir.
- `presentation`: `presentation`, `main`, `domain`, `services`, `utils`, `global` e `theme`.

## Forbidden Dependencies

- `domain` nao deve depender de `data`, `infra`, `main` ou `presentation`.
- `data/protocols` nao deve depender de `domain`, `infra`, `main` ou `presentation`.
- `data/useCases` e `data/composition` nao devem depender de `main` ou `presentation`.
- `infra` nao deve depender de `main` ou `presentation`.
- `main/hooks` nao deve importar componentes, assets ou configuracoes de `presentation` para expressar regra de negocio.
- `presentation` nao deve depender de `data` ou `infra`.

## Regras de dependencia derivadas das decisoes arquiteturais

- Se o arquivo atual apenas renderiza ou encaminha a chamada, ele nao deve puxar dependencias mais internas para resolver comportamento.
- Endpoint, payload, parsing, `statusCode` e mapeamento de erro remoto pertencem a `data/useCases`, nao a `main` nem a `presentation`.
- Instanciacao concreta de `AxiosHttpClient` fica restrita a `infra` e `data/composition`.
- Leitura e escrita de `StorageLocation` ficam restritas a `infra` e `main/contexts`, salvo necessidade arquitetural real ja reconhecida como legado.
- O fluxo preferencial de dependencia para feature remota continua sendo `domain/useCases` -> `data/useCases` -> `data/composition` -> `main/hooks` -> `presentation`.
- Quando houver duvida entre duas camadas, escolha a mais interna que ainda consiga expressar a regra sem conhecer detalhes de UI.

## Regras de acoplamento

- Regra de negocio nasce em `domain`, e executada em `data` e e orquestrada em `main`; `presentation` apenas consome o fluxo.
- Ao integrar API, prefira `domain/useCases` -> `data/useCases` -> `data/composition` -> `main/hooks` em vez de chamar `infra` ou `data` direto da UI.
- Ao alterar estado global, providers, navegacao, modais ou sessao, a camada natural e `main`.
- Ao lidar com HTTP, storage, refresh de token ou bibliotecas externas, altere `infra` ou a composicao em `data`, nao a tela.
- Trate acoplamentos atuais fora do desenho principal como excecao isolada e consulte [known-exceptions.md](./known-exceptions.md) antes de tocar neles.

## Regras de importacao

- Nunca chame API direto de componente React, page, modal content ou provider visual.
- Nunca implemente regra de negocio nova em `presentation`.
- Nunca instancie `AxiosHttpClient` fora de `infra` e `data/composition`.
- Nunca acesse `StorageLocation` fora de `infra` e `main/contexts` sem necessidade arquitetural real.
- Sempre preserve o padrao local da feature antes de tentar "padronizar" o repositorio inteiro.
- Sempre estenda o fluxo existente da feature quando ele ja for `page -> provider -> hook -> composition -> Remote*`.

## Modulos fora das cinco camadas

Existem diretorios compartilhados que nao pertencem diretamente ao nucleo em cinco camadas:

- `src/services`: utilitarios e adaptadores de suporte, incluindo formatacao, criptografia, servidores de mensagem e regras auxiliares;
- `src/utils`: funcoes auxiliares reutilizaveis;
- `src/global`: constantes e recursos globais;
- `src/theme`: estilos e tokens visuais.

Regra pratica:

- esses diretorios podem ser usados como apoio, mas nao devem virar destino padrao para logica de negocio que deveria morar em `domain`, `data` ou `main`.

## Common Dependency Violations

- componente, page ou modal chamando HTTP diretamente ou instanciando composicao de `data` para contornar o fluxo da feature.
- `main/pages` concentrando regra de negocio, parsing remoto ou persistencia que deveria estar em `main/hooks`, `data` ou `infra`.
- `presentation` passando a depender de `data` ou `infra` para resolver comportamento nao visual.
- `main/hooks` importando assets, formularios, `options` ou configuracoes visuais de `presentation` para modelar regra de negocio.
- acesso cru a `localStorage` espalhado fora de `infra` e do fluxo padrao de storage.
- criacao de provider global para resolver estado restrito a uma unica tela.
- replicacao de parsing de API, mapeamento de erro ou validacao remota em mais de uma camada.
