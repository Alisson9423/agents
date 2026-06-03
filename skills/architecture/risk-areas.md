# Risk Areas

## Related Documentation

- [architecture.md](./architecture.md)
- [investigation-guide.md](./investigation-guide.md)
- [feature-blueprint.md](./feature-blueprint.md)
- [known-exceptions.md](./known-exceptions.md)

As areas abaixo tem alto raio de impacto. So altere quando a causa raiz realmente estiver nelas.

## AxiosHttpClient

- Centraliza `Authorization`, `x-token-auth2`, refresh de token, fila de refresh e base URL.
- Uma mudanca aqui afeta praticamente toda chamada remota.
- Ajuste apenas quando o problema for transporte, header, refresh, auth2 ou comportamento transversal de request.

## StorageLocation

- Encapsula `localStorage` para a aplicacao inteira.
- `clearAll()` limpa tudo e recarrega a pagina, entao mudancas aqui alteram logout, sessao e recuperacao de estado.
- Prefira alterar o consumo em `main/hooks` ou `StorageContext` quando o problema for de regra, nao do adaptador.

## StorageContext

- E o ponto padrao de leitura e escrita de storage usado por hooks como `useActionsAuth`.
- Mudancas aqui propagam para varias features ao mesmo tempo.
- Nao adicione sem necessidade comportamento de negocio nesse contexto.

## MaintenanceContext

- Pode bloquear a navegacao na area logada e mascarar bugs de rota ou bootstrap.
- Hoje usa `axios` e `localStorage` diretamente; trate isso como legado sensivel.
- So altere quando o problema for realmente de manutencao global, cache desse status ou timing de carregamento.

## PrivateRoutes

- Define o shell da area autenticada, incluindo `UsersideProviders`, `Header`, `Maintenance`, `LoadingScreen`, `Modais` e `Interceptor`.
- Uma mudanca aqui pode afetar todas as telas logadas ao mesmo tempo.
- Nao use essa camada para resolver regra de feature local.

## Providers da area logada

- `src/main/providers/userSide.tsx` concentra providers como `UseOnReadyProvider`, `UseCardProvider` e `UseNotificationProvider`.
- Adicionar, remover ou reordenar providers muda inicializacao, side effects e dependencias da area autenticada.
- Antes de criar provider novo, confirme se a feature nao cabe em hook existente.

## Fluxo de autenticacao

- `UseAuthenticationProvider` e `useActionsAuth` concentram campanha, documento, login, preregistro, registro, modal, storage e redirect.
- Mudancas aqui podem quebrar onboarding, login, persistencia de usuario, escolha de campanha e integracao com idwall.
- Se o bug parecer de autenticacao, rastreie antes `page -> provider -> hook -> composition -> Remote* -> AxiosHttpClient` e altere so o ponto de decisao.
