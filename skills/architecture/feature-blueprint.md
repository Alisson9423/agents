# Feature Blueprint

## Related Documentation

- [architecture.md](./architecture.md)
- [layers.md](./layers.md)
- [dependency-rules.md](./dependency-rules.md)
- [investigation-guide.md](./investigation-guide.md)
- [anti-patterns.md](./anti-patterns.md)

## Nova API

- Normalmente envolve `src/domain/useCases`, `src/domain/models`, `src/data/useCases`, `src/data/composition` e o hook ou contexto consumidor em `src/main/hooks`.
- Comece em `src/domain/useCases` e `src/domain/models` se houver contrato ou modelo novo.
- Implemente o request em `src/data/useCases`.
- Ligue a feature em `src/data/composition`.
- Consuma a feature em `src/main/hooks` ou `src/main/contexts`.
- Se houver autenticacao, headers especiais, upload, download ou refresh, revise tambem `src/infra/http/axiosClient`.
- Evite chamar `AxiosHttpClient` direto de `main` ou `presentation`.

## Nova Tela

- Normalmente envolve componente em `src/presentation/components`, pagina fina em `src/main/pages` e rota em `src/main/routes`.
- Comece por `src/main/pages` e `src/presentation/components`.
- Adicione rota em `src/main/routes`.
- Crie ou estenda `src/main/hooks` apenas se a tela tiver fluxo proprio, estado ou integracao com dados.
- Se a tela tiver estado proprio de feature, adicione ou estenda hook ou contexto em `src/main/hooks` ou `src/main/contexts`.
- Se a tela apenas apresenta dados existentes, nao mova a logica para dentro do componente.
- Nao mova regra de negocio para a page. Use `src/main/pages/Login/index.tsx` como referencia de page fina.

## Novo Contexto

- Criar em `src/main/contexts` quando o estado precisar ser compartilhado por varias telas ou features.
- Registre em `src/main/providers` ou em `src/main/providers/userSide.tsx` conforme escopo publico ou autenticado.
- Verifique antes se um hook de feature em `src/main/hooks` nao resolve melhor antes.
- Se o contexto encapsula uma feature completa, confirme antes se o estado realmente precisa ser global.

## Novo Modal

- Conteudo visual em `src/presentation/components` ou em subpastas de modal content.
- Coloque o conteudo visual em `src/presentation/components`.
- Mantenha a orquestracao de abertura, fechamento, fila e tipo de modal em `src/main/contexts/Modalcontext`.
- Se o modal depende de chamada de API, a chamada continua em `main/hooks` e `data`, nao no componente do modal.

## Nova Integracao

- Se for integracao tecnica com browser, SDK, storage ou HTTP, comece em `src/infra`.
- Se a integracao expuser casos de uso para a aplicacao, conecte em `src/data/useCases` e `src/data/composition`.
- Se a integracao virar caso de uso de feature, exponha para a aplicacao via `src/data/useCases` e `src/data/composition`.
- Se a integracao afetar bootstrap ou providers, ajuste `src/main/providers`, `src/main/index.tsx` ou `src/main/routes`.

## Persistencia Local

- Implementacao concreta em `src/infra/cache/storageLocation.ts`.
- Consumo padrao via `src/main/contexts/StorageContext`.
- Se a persistencia fizer parte de uma feature, a decisao de gravar e ler deve ficar em `main/hooks` ou em `data` quando fizer parte do proprio caso de uso.
- Ajuste hooks de feature em `src/main/hooks` quando a decisao de persistir for comportamental.
- Evite acesso cru a `localStorage` fora de `infra`, salvo legado local claramente isolado.

## Fluxo Autenticado

- Comece em `src/main/hooks/useAuth`, `src/main/routes/PrivateRoutes`, `src/main/providers/userSide.tsx` e `src/main/contexts/StorageContext`.
- Revise `src/infra/cache/storageLocation.ts` se chaves de sessao mudarem.
- Revise `src/infra/http/axiosClient/axiosClient.ts` se token, `x-token-auth2` ou refresh mudarem.
- Revise `src/main/contexts/MaintenanceContext` se o fluxo puder ser bloqueado por manutencao ou loading global.

## Como Criar Uma Nova Feature

Use este blueprint para construir uma feature nova sem espalhar responsabilidade entre camadas. Nem toda feature precisa de todos os passos. Pare na camada mais externa que resolve o problema sem violar a arquitetura.

1. `domain/models`: declare os modelos que entram e saem da feature quando houver contrato novo.
2. `domain/useCases`: declare o caso de uso que a aplicacao precisa consumir.
3. `data/useCases`: implemente o `Remote*`, monte request, traduza response e mapeie erros.
4. `data/composition`: componha a feature concreta com `AxiosHttpClient` e os `Remote*` necessarios.
5. `main/hooks`: orquestre estado, loading, storage, navegacao, modais e callbacks de UI.
6. `main/pages`: mantenha a page fina, ligando provider e componente. `src/main/pages/Login/index.tsx` e o exemplo de referencia.
7. `presentation`: renderize a interface e dispare acoes para hooks e contextos. Nao replique regra aqui.
8. `testes`: valide no menor escopo possivel, preferindo teste da feature, do utilitario ou do fluxo alterado.

Exemplo real de encadeamento:

- `UseAuthenticationProvider` em `src/main/hooks/useAuth/index.tsx` expoe a feature para a UI.
- `useActionsAuth` em `src/main/hooks/useAuth/useActionsAuth.ts` concentra modais, storage, redirecionamento e estado.
- `Auth` em `src/data/composition/auth.ts` junta `RemoteLogin`, `RemoteCheckCampaign`, `RemoteCheckDocument`, `RemoteRegister` e outros `Remote*` sobre um unico `AxiosHttpClient`.

## Catalogo de padroes existentes

O catalogo abaixo existe para reduzir invencao de padrao. Antes de criar um fluxo novo, o agente deve localizar a implementacao mais parecida no projeto e usa-la como ancora. Cada linha indica onde o padrao vive, qual problema ele resolve e quando ele deve ser copiado ou estendido.

| Padrao existente                   | Localizacao principal                                                                                                                              | Responsabilidade                                                              | Quando usar como referencia                                                                                              |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Page fina de login                 | `src/main/pages/Login/index.tsx`                                                                                                                   | Liga provider e componente sem concentrar regra de negocio.                   | Quando criar ou ajustar page fina que so deve conectar contexto, hook e UI.                                              |
| Orquestracao de autenticacao       | `src/main/hooks/useAuth/index.tsx`, `src/main/hooks/useAuth/useActionsAuth.ts`, `src/data/composition/auth.ts`                                     | Decide campanha, documento, preregistro, login, modal, storage e redirect.    | Quando a mudanca envolver onboarding, login, fluxo por documento, campanha, idwall ou persistencia inicial do usuario.   |
| Bootstrap da area logada           | `src/main/hooks/useOnReady/useActionsOnReady.ts`, `src/data/composition/onReady.ts`                                                                | Carrega usuario, cartoes, campanha e fila inicial de notificacoes.            | Quando a feature depender de recarregar dados apos login, mutacao de cartao ou refresh de estado autenticado.            |
| Operacoes de cartao                | `src/main/hooks/useCard/useActionsCard.ts`, `src/data/composition/card.ts`                                                                         | Bloqueio, desbloqueio, saldo, SMS e extrato do cartao selecionado.            | Quando a alteracao atingir status do cartao, recarga de saldo, extrato ou sincronizacao com `onLoad()`.                  |
| Transferencia entre cartoes        | `src/main/hooks/useTransfer/useActionsuseTransfers.ts`, `src/data/composition/transferBetweenCards.ts`                                             | Valida saldo, seleciona cartoes, monta confirmacao e executa transferencia.   | Quando a feature precisar combinar validacao local de valor com request remoto de saldo e transferencia.                 |
| Notificacoes                       | `src/main/hooks/useNotification/useActionsNotification.ts`, `src/data/composition/notification.ts`                                                 | Busca, filtra, marca leitura, confirma termos e exclui notificacoes.          | Quando a mudanca envolver inbox, leitura de termos/politicas, filtro por mes/ano ou exclusao.                            |
| Orquestracao de modais             | `src/main/contexts/Modalcontext/index.tsx`, `src/main/contexts/Modalcontext/useActionsModal.ts`, `src/presentation/components/Modais/index.tsx`    | Controla queue, key, tipo, callback e abertura/fechamento de modais.          | Quando o problema for modal errado, ordem incorreta de abertura, fechamento, fila ou tipo visual.                        |
| Storage padrao da aplicacao        | `src/main/contexts/StorageContext/index.tsx`, `src/main/contexts/StorageContext/useActionsStorageContext.ts`, `src/infra/cache/storageLocation.ts` | Encapsula leitura, escrita e limpeza de storage.                              | Quando a feature precisar persistir sessao, campanha, usuario temporario ou cache local.                                 |
| Gating de manutencao               | `src/main/contexts/MaintenanceContext/index.tsx`, `src/main/contexts/MaintenanceContext/useActionsMaintenanceContext.ts`                           | Decide loading, cache de manutencao, status atual e refresh por foco.         | Quando a area autenticada ficar bloqueada indevidamente ou deixar de respeitar manutencao global.                        |
| Shell autenticado e rotas privadas | `src/main/routes/PrivateRoutes/index.tsx`, `src/main/providers/userSide.tsx`, `src/main/providers/index.tsx`                                       | Monta providers, header, modais, loading, maintenance e rotas da area logada. | Quando a mudanca afetar o shell autenticado, ordem de providers, guards de manutencao ou renderizacao global apos login. |

## Como usar o catalogo de padroes

- Comece pela feature mais parecida com o comportamento desejado.
- Copie primeiro a estrutura da feature, nao a implementacao literal.
- Se a feature nova for autenticada e depender de dados do usuario e dos cartoes, `OnReady` e `UsersideProviders` sao as primeiras referencias.
- Se a feature envolver modal com callback e fila, `useActionsModal` e a referencia operacional principal.
- Se a feature envolver escrita em storage seguida de redirect, `useActionsAuth` e a referencia mais forte.
- Se a feature envolver mutacao de cartao seguida de reidratacao, `useActionsCard` combinada com `useOnReady` e a referencia correta.

Para excecoes legadas e contraexemplos conhecidos, consulte [known-exceptions.md](./known-exceptions.md).
