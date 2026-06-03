# Layers

## Related Documentation

- [architecture.md](./architecture.md)
- [dependency-rules.md](./dependency-rules.md)
- [feature-blueprint.md](./feature-blueprint.md)
- [known-exceptions.md](./known-exceptions.md)

## Responsabilidades por camada

### `domain`

Responsabilidade principal:

- definir o vocabulario de negocio da aplicacao;
- expor modelos, tipos e contratos de casos de uso;
- concentrar erros semanticos usados pelas camadas externas.

Conteudo tipico:

- `src/domain/models`: modelos usados em login, cartoes, campanhas, transferencias, notificacoes e afins;
- `src/domain/useCases`: interfaces como `Login`, `Card`, `Tep`, `UploadFile`;
- `src/domain/errors`: erros de negocio e mapeamentos semanticos.

O que esta camada deve fazer:

- declarar tipos, contratos e erros reutilizaveis;
- permanecer estavel mesmo quando UI, HTTP ou storage mudarem.

Dependencias permitidas:

- `domain/*`.

Dependencias a evitar:

- `data/*`;
- `infra/*`;
- `main/*`;
- `presentation/*`.

Observacoes praticas:

- ha excecoes legadas de isolamento documentadas em [known-exceptions.md](./known-exceptions.md); trate-as como debito tecnico contido, nao como referencia para novas implementacoes.

### `data`

Responsabilidade principal:

- implementar os casos de uso definidos em `domain`;
- traduzir respostas remotas em modelos e erros do sistema;
- definir os protocolos que desacoplam a logica de acesso a dados;
- compor classes de feature com as dependencias concretas.

Conteudo tipico:

- `src/data/protocols`: contratos de `HttpClient`, `HttpResponse`, cache e similares;
- `src/data/useCases`: implementacoes `Remote*` e logica de mapeamento de request/response;
- `src/data/composition`: composicoes por feature usando `ts-mixer` e injecao de `AxiosHttpClient`;
- `src/data/test`: mocks e testes da camada.

O que esta camada deve fazer:

- receber parametros do `main`;
- chamar os adaptadores externos por interface ou por composicao concreta;
- converter payloads da API em modelos do sistema;
- lancar erros coerentes para as camadas acima.

Dependencias permitidas:

- `data/protocols` pode depender apenas de `data/protocols` e tipos basicos;
- `data/useCases` pode depender de `domain/*`, `data/protocols/*` e, quando necessario, utilitarios compartilhados;
- `data/composition` pode depender de `data/useCases/*` e de implementacoes concretas em `infra/*`.

Dependencias a evitar:

- `main/*`;
- `presentation/*`.

Observacoes praticas:

- `src/data/composition/auth.ts` e `src/data/composition/onReady.ts` ilustram o padrao dominante: juntar varios `Remote*` em uma classe de feature com um unico `AxiosHttpClient`.
- parte de `data/useCases` acessa `StorageLocation` ou `baseUrl` diretamente. Isso existe hoje, mas o caminho preferivel continua sendo trabalhar contra protocolos e deixar a concretizacao em `composition`.

### `infra`

Responsabilidade principal:

- implementar integracoes concretas com navegador e servicos externos;
- fornecer adaptadores de HTTP, cache e storage consumidos pelo resto da aplicacao.

Conteudo tipico:

- `src/infra/http/axiosClient`: instancia Axios, autenticacao, refresh de token e configuracao de base URL;
- `src/infra/cache/storageLocation.ts`: adaptador de `localStorage`;
- `src/infra/test`: testes dos adaptadores.

O que esta camada deve fazer:

- implementar contratos definidos em `data/protocols`;
- encapsular detalhes de biblioteca, browser e API externa;
- nao conhecer a UI da aplicacao.

Dependencias permitidas:

- `infra/*`;
- `data/protocols/*`;
- `domain/models/*` e outros tipos de dominio quando o adaptador precisa manipular sessao ou payloads tipados;
- `services/*` quando a logica for estritamente de suporte tecnico.

Dependencias a evitar:

- `main/*`;
- `presentation/*`.

Observacoes praticas:

- `AxiosHttpClient` autentica a requisicao, injeta `x-token-auth2` quando necessario e tenta refresh de token antes de seguir o request.
- `StorageLocation` e usado como implementacao concreta de cache para sessao, campanha, auth2 e estados transitivos de login.

### `main`

Responsabilidade principal:

- ser a camada de orquestracao da aplicacao React;
- ligar rotas, providers, hooks, contextos e composicoes de dados;
- decidir bootstrap, navegacao, estado global e fluxo entre telas.

Conteudo tipico:

- `src/main/index.tsx`: entrada da aplicacao;
- `src/main/routes`: `App`, `PrivateRoutes`, `PublicRoutes`, `PATHS`;
- `src/main/providers`: arvore de providers global e da area logada;
- `src/main/contexts`: estado compartilhado como storage, modal, steps, maintenance e tema;
- `src/main/hooks`: orquestradores por feature;
- `src/main/pages`: wrappers finos que conectam provider e componente de tela.

O que esta camada deve fazer:

- instanciar composicoes de `data`;
- manter estado de tela e coordenar efeitos de navegacao, modal, storage e notificacoes;
- montar a arvore de providers antes de renderizar a UI.

Dependencias permitidas:

- `main/index`, `main/routes`, `main/pages` e `main/providers` podem depender de `presentation/*`, `domain/*`, `infra/*`, `main/*` e hooks/contextos necessarios;
- `main/hooks` podem depender de `data/composition/*`, `domain/*`, `main/contexts/*`, `services/*` e `infra/*` quando o fluxo exigir leitura de storage ou browser;
- `main/contexts` podem depender de `infra/*` e `domain/*`.

Dependencias a evitar:

- `main/hooks` nao devem importar componentes, assets ou configuracoes de `presentation` para modelar regra de negocio;
- `main/*` nao deve mover regra de API ou detalhes de request/response para dentro da UI.

Observacoes praticas:

- `src/main/pages/Login/index.tsx` mostra o padrao de pagina fina: aplica provider e renderiza componentes de `presentation`.
- `src/main/hooks/useAuth/useActionsAuth.ts` mostra o padrao de hook de feature: instancia `new Auth()`, chama composicoes, escreve no storage, abre modal e muda estado da tela.
- `src/main/providers/userSide.tsx` concentra os providers usados depois do login, como `UseOnReadyProvider`, `UseCardProvider` e `UseNotificationProvider`.

### `presentation`

Responsabilidade principal:

- renderizar a interface;
- ler estado ja preparado por `main`;
- transformar eventos do usuario em chamadas para hooks, contexts e callbacks.

Conteudo tipico:

- `src/presentation/components`: componentes visuais, modais, formularios e telas compostas;
- `src/presentation/styles`: estilos globais, tema e CSS;
- `src/presentation/assets`: imagens, icones, SVGs e arquivos estaticos.

O que esta camada deve fazer:

- consumir hooks e contexts expostos por `main`;
- receber modelos de `domain` como props ou a partir de hooks;
- manter a logica o mais proxima possivel de comportamento de interface.

Dependencias permitidas:

- `presentation/*`;
- `main/hooks/*`, `main/contexts/*`, `main/routes/*`;
- `domain/*`;
- `services/*`, `utils/*`, `global/*`, `theme/*` quando forem apenas suportes de formatacao, visual ou comportamento de tela.

Dependencias a evitar:

- `data/*`;
- `infra/*`.

Observacoes praticas:

- a maior parte dos componentes segue o padrao esperado e consome `useAuth`, `useOnReady`, `useTransfer`, `useModal`, `useSteps` e outros hooks/contextos de `main`.
- `presentation` tambem abriga componentes globais como `Interceptor`, `Modais`, `Maintenance` e `LoadingScreen`, que sao encaixados pelas rotas em `main`.
