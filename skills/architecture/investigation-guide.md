# Investigation Guide

## Related Documentation

- [architecture.md](./architecture.md)
- [feature-blueprint.md](./feature-blueprint.md)
- [anti-patterns.md](./anti-patterns.md)
- [risk-areas.md](./risk-areas.md)
- [known-exceptions.md](./known-exceptions.md)

## Como Investigar

Use este procedimento antes de alterar ou depurar uma feature:

1. Comece pela entrada mais concreta e visivel: pagina, componente, hook, contexto, composicao ou `Remote*` ligado ao comportamento que mudou.
2. Identifique qual hook, provider ou contexto a tela consome para executar a acao principal da feature.
3. Abra a funcao acionada pelo evento principal e verifique se ela decide navegacao, modal, storage, loading, toast, estado de formulario ou callback relevante.
4. Localize a composicao usada pela feature em `src/data/composition`.
5. Liste os `Remote*` envolvidos e abra primeiro o arquivo que monta request, traduz response ou mapeia erro.
6. Encontre a origem dos dados: React state, contexto, `StorageContext`, `StorageLocation`, resposta de API, params de rota, query string, env var ou valor derivado.
7. Desca ate `infra` apenas se o comportamento depender de header, token, cache, `localStorage`, refresh ou SDK externo.
8. Marque o primeiro ponto onde existe escolha real: branch, transformacao, persistencia, navegacao, abertura de modal ou mapeamento de erro. Esse e o ponto de decisao.
9. Verifique se ha acoplamentos fora do padrao naquele fluxo antes de editar. Exemplo: composicao instanciada em `presentation`, asset de `presentation` usado em `main/hooks` ou erro de `domain` dependente de `data`.
10. Edite no ponto que controla a decisao, nao no primeiro ponto onde o sintoma aparece, e valide no menor escopo possivel logo depois.

## Fluxo de Debugging

Fluxo de debugging esperado:

`presentation -> main/hooks -> main/contexts -> data/composition -> data/useCases -> infra`

Se a alteracao parte de uma pagina especifica, percorra nesta ordem:

`src/main/pages` -> hook ou contexto em `src/main` -> composicao em `src/data/composition` -> `Remote*` correspondente em `src/data/useCases`

Se encontrar apenas wiring, avance um passo para dentro. Exemplo: de `main/pages` para `main/hooks`, de `data/composition` para `data/useCases`.

## Como Encontrar o Ponto de Decisao

### Decision Heuristics

- Se o arquivo apenas importa um hook e renderiza JSX, continue investigando.
- Se o arquivo apenas expoe um provider ou contexto, procure a funcao `useActions*` correspondente antes de editar.
- Se o arquivo apenas compoe classes `Remote*`, a decisao provavelmente esta no hook que consome a composicao ou no `Remote*` que transforma a resposta.
- Se o ajuste envolve `toast`, `openModal`, `PATHS`, `window.location` ou `setStorage`, a decisao costuma estar em `main/hooks`.
- Se o ajuste envolve `statusCode`, endpoint, payload, parsing ou mapeamento de erro remoto, a decisao costuma estar em `data/useCases`.
- Se o ajuste envolve header, token, refresh, `localStorage` bruto ou instancia de biblioteca externa, a decisao costuma estar em `infra`.
- Se o arquivo apenas encaminha parametros sem transformacao, continue investigando.
- Se o arquivo apenas renderiza dados recebidos, provavelmente nao e o ponto correto da alteracao.
- Se uma mudanca pequena parece exigir varios providers novos, confirme se o estado nao cabe em hook ou contexto existente.
- Se uma refatoracao exige tocar varias features sem mudanca funcional solicitada, pare e reduza o escopo.

### Decision Tree

1. Mudou regra, contrato, modelo ou significado de erro? Comece em `src/domain`.
2. Mudou payload, endpoint, parsing, validacao de resposta ou mapeamento de erro da API? Comece em `src/data/useCases`.
3. Precisa juntar varios casos de uso, injetar `AxiosHttpClient` ou expor uma feature concreta para a aplicacao? Comece em `src/data/composition`.
4. Mudou autenticacao, refresh de token, headers, storage do navegador ou integracao com biblioteca externa? Comece em `src/infra`.
5. Mudou fluxo de tela, estado compartilhado, bootstrap, provider, route, modal aberto, fila, contexto ou navegacao? Comece em `src/main`.
6. Mudou layout, componente, formulario, interacao visual ou renderizacao? Comece em `src/presentation`.
7. Se encontrar apenas wiring, avance um passo para dentro.
8. Nao comece por `presentation` quando o problema real for contrato, API, persistencia ou regra de negocio.

### Como identificar onde a decisao de negocio acontece

- Se a funcao escolhe qual modal abrir, qual rota seguir ou o que gravar em storage, a decisao esta em `main`.
- Se a classe escolhe endpoint, payload, parsing, `statusCode` ou traducao de erro, a decisao esta em `data`.
- Se o comportamento depende de token, cache, refresh, cabecalho ou client HTTP, a decisao esta em `infra`.
- Se o arquivo apenas monta JSX, a decisao nao esta ali.

## Exemplos Reais

Exemplos reais para usar como trilha:

- Fluxo de autenticacao: `src/main/pages/Login/index.tsx` -> `UseAuthenticationProvider` em `src/main/hooks/useAuth/index.tsx` -> `useActionsAuth` em `src/main/hooks/useAuth/useActionsAuth.ts` -> `new Auth()` -> `src/data/composition/auth.ts` -> `RemoteLogin`, `RemoteCheckDocument`, `RemoteRegister` e afins -> `src/infra/http/axiosClient/axiosClient.ts`.
- Fluxo de manutencao: `src/main/routes/PrivateRoutes/index.tsx` -> `useActionsMaintenanceContext` -> `src/main/contexts/MaintenanceContext/index.tsx`.
- Login: `src/main/pages/Login/index.tsx` -> `src/main/hooks/useAuth/index.tsx` -> `src/main/hooks/useAuth/useActionsAuth.ts` -> `src/data/composition/auth.ts` -> `RemoteLogin` e demais `Remote*` -> `src/infra/http/axiosClient/axiosClient.ts`.
- Manutencao na area logada: `src/main/routes/PrivateRoutes/index.tsx` -> `useActionsMaintenanceContext` -> `src/main/contexts/MaintenanceContext/index.tsx`.

## Sinais de Que Voce Esta no Lugar Errado

- precisa importar `data` ou `infra` diretamente em um componente novo de `presentation`;
- precisa duplicar parsing de API ou regra de negocio em `main/pages`;
- precisa mover muita logica para um provider so para fazer uma tela funcionar;
- esta tentando corrigir comportamento visual alterando `domain` ou `infra`;
- esta prestes a criar um provider novo sem antes verificar `src/main/providers/userSide.tsx` ou hooks de feature existentes;
- esta prestes a editar `AxiosHttpClient`, `StorageLocation` ou `PrivateRoutes` para resolver um bug que ainda nao foi rastreado ate a camada de decisao.

## Matriz de decisao rapida

Use o framework abaixo para decidir rapidamente onde investigar e alterar. Se duas linhas parecerem plausiveis, escolha primeiro a camada mais interna que ainda controla a decisao. O objetivo nao e abrir todos os arquivos listados, e sim usar a tabela para encontrar o primeiro ponto de decisao com maior poder explicativo.

| Problema observado                                                         | Camada provavel           | Primeiro arquivo para abrir                                                               | Por que comecar ai                                                                   |
| -------------------------------------------------------------------------- | ------------------------- | ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| Modal abre errado ou nao fecha                                             | `main/contexts`           | `src/main/contexts/Modalcontext/useActionsModal.ts`                                       | Queue, key, tipo, callback e fechamento estao centralizados ali.                     |
| Modal especifico do login aparece em momento errado                        | `main/hooks`              | `src/main/hooks/useAuth/useActionsAuth.ts`                                                | O fluxo de auth escolhe qual modal abrir em cada branch.                             |
| Redirect apos login vai para rota errada                                   | `main/hooks`              | `src/main/hooks/useAuth/useActionsAuth.ts`                                                | Redirect e storage do usuario sao decididos no hook de auth.                         |
| Usuario nao fica persistido apos login                                     | `main/hooks`              | `src/main/hooks/useAuth/useActionsAuth.ts`                                                | O hook grava `tempUser`, `campaign` e `user` antes do redirect.                      |
| Chave de storage esta errada ou faltando                                   | `main/hooks`              | `src/main/hooks/useAuth/useActionsAuth.ts`                                                | Primeiro confirme quem decide gravar; so depois desca para storage.                  |
| `localStorage` nao salva, nao limpa ou recarrega de forma indevida         | `infra`                   | `src/infra/cache/storageLocation.ts`                                                      | O adaptador concreto de storage vive ali.                                            |
| Contexto de storage nao expoe a operacao certa                             | `main/contexts`           | `src/main/contexts/StorageContext/useActionsStorageContext.ts`                            | O contexto fino adapta `StorageLocation` para a aplicacao.                           |
| Token invalido, header ausente ou refresh falhando                         | `infra`                   | `src/infra/http/axiosClient/axiosClient.ts`                                               | Header, auth e refresh sao responsabilidades do client HTTP.                         |
| Endpoint de login errado                                                   | `data/useCases`           | `src/data/useCases/login/remoteLogin.ts`                                                  | Endpoint e payload remoto nao pertencem a page nem ao hook.                          |
| Parsing ou mapeamento de erro em `checkDocument` esta errado               | `data/useCases`           | `src/data/useCases/checkDocument/remoteCheckDocument.ts`                                  | Request, response e traducao de erro sao decididos no `Remote*`.                     |
| Campanha, usuario ou cartoes nao carregam ao entrar na area logada         | `main/hooks`              | `src/main/hooks/useOnReady/useActionsOnReady.ts`                                          | O bootstrap autenticado e orquestrado ali.                                           |
| Regra de carregamento inicial depende de usuario, cartoes e campanhas      | `data/composition`        | `src/data/composition/onReady.ts`                                                         | A composicao revela os `Remote*` que a feature ja reaproveita.                       |
| Cartao selecionado ou saldo exibido esta errado                            | `main/hooks`              | `src/main/hooks/useCard/useActionsCard.ts`                                                | O hook conhece `cardSelected`, `onLoad` e saldo da feature.                          |
| Request de bloqueio de cartao falha                                        | `data/useCases`           | `src/data/useCases/blockCard/remoteBlockCard.ts`                                          | Endpoint e payload do bloqueio pertencem ao `Remote*`.                               |
| Fluxo de bloqueio ou desbloqueio mostra modal ou toast errado              | `main/hooks`              | `src/main/hooks/useCard/useActionsCard.ts`                                                | UI side effects e recarga do estado estao no hook.                                   |
| Transferencia entre cartoes aceita valor indevido                          | `main/hooks`              | `src/main/hooks/useTransfer/useActionsuseTransfers.ts`                                    | A validacao local de saldo e do formulario ja esta no hook.                          |
| Transferencia entre cartoes falha no request                               | `data/useCases`           | `src/data/useCases/transfer/remoteTransfer.ts`                                            | Request remoto e traduzido no `RemoteTransfer`.                                      |
| Saldo usado por transferencia ou cartao veio incorreto                     | `data/useCases`           | `src/data/useCases/Balance/remoteBalance.ts`                                              | O valor de saldo remoto e obtido ali.                                                |
| Lista de notificacoes nao carrega                                          | `main/hooks`              | `src/main/hooks/useNotification/useActionsNotification.ts`                                | O hook coordena fetch, loading e estado local.                                       |
| Notificacao nao marca como lida                                            | `data/useCases`           | `src/data/useCases/notificationReaded/remoteNotificationReaded.ts`                        | A marcacao remota vive no `Remote*` especifico.                                      |
| Exclusao de notificacao falha ou estado local nao atualiza                 | `main/hooks`              | `src/main/hooks/useNotification/useActionsNotification.ts`                                | O hook decide tanto a chamada quanto a atualizacao do array local.                   |
| Filtro de notificacoes por mes ou ano esta errado                          | `main/hooks`              | `src/main/hooks/useNotification/useActionsNotification.ts`                                | O filtro e puramente orquestracao de estado e string de data.                        |
| Leitura de termos ou politicas nao fecha modal nem recarrega estado        | `main/hooks`              | `src/main/hooks/useNotification/useActionsNotification.ts`                                | O hook chama `onLoad()`, `closeAll()` e `readTerms()`.                               |
| Area autenticada fica bloqueada sem manutencao ativa                       | `main/contexts`           | `src/main/contexts/MaintenanceContext/index.tsx`                                          | Cache, loading e status de manutencao sao decididos no contexto.                     |
| Shell autenticado nao renderiza header, modais ou loading corretamente     | `main/routes`             | `src/main/routes/PrivateRoutes/index.tsx`                                                 | O shell autenticado e montado ali.                                                   |
| Ordem de providers da area logada afeta uma feature                        | `main/providers`          | `src/main/providers/userSide.tsx`                                                         | Os providers autenticados sao compostos nesse arquivo.                               |
| Provider global interfere em varias features                               | `main/providers`          | `src/main/providers/index.tsx`                                                            | Theme, storage, maintenance, steps, modal e providers globais nascem ali.            |
| Layout quebrado, JSX incorreto ou estilo errado                            | `presentation`            | componente ou page visual da feature                                                      | O problema e visual; nao comecar por `data` ou `infra`.                              |
| Erro de dominio, significado de estado ou contrato compartilhado incorreto | `domain`                  | `src/domain/models` ou `src/domain/errors` correspondente                                 | O vocabulario de negocio pertence ao dominio.                                        |
| Um componente esta chamando API diretamente                                | `main` e `data`           | hook da feature correspondente em `src/main/hooks` e composicao em `src/data/composition` | Componentes nao devem decidir request; trate como desvio arquitetural a ser contido. |
| Uma tela quer ler ou gravar storage bruto diretamente                      | `main/contexts` e `infra` | `src/main/contexts/StorageContext/useActionsStorageContext.ts`                            | O acesso padrao a storage ja esta encapsulado; nao espalhe `localStorage`.           |

### Como usar a matriz de decisao

- Use a tabela para escolher o primeiro arquivo, nao para justificar edicao em todos eles.
- Se o primeiro arquivo apenas encaminhar a chamada, avance um passo para dentro, como a propria arquitetura ja orienta.
- Se a causa raiz for confirmada em `main`, nao desca para `data` apenas por curiosidade.
- Se a causa raiz for confirmada em `data`, nao replique a correcao em `main` ou `presentation`.
- Se a tabela apontar para uma area de alto risco como `AxiosHttpClient`, `StorageLocation`, `MaintenanceContext` ou `PrivateRoutes`, declare o risco explicitamente antes de editar e valide o fluxo critico logo depois.

## Expectativas do agente

Ao trabalhar neste projeto, o agente deve:

- explicar quais arquivos pretende alterar antes de editar;
- justificar cada alteracao pelo papel arquitetural da camada afetada;
- identificar explicitamente se a mudanca esta em `domain`, `data`, `infra`, `main` ou `presentation`;
- minimizar mudancas fora da feature ou fluxo investigado;
- evitar refatoracao global sem solicitacao explicita;
- preservar convencoes locais do modulo, mesmo quando existirem inconsistencias legadas;
- continuar investigando quando o arquivo atual apenas encaminha chamada, expoe provider ou renderiza dados;
- validar no menor escopo possivel logo apos a primeira alteracao relevante;
- mencionar risco e raio de impacto ao tocar `AxiosHttpClient`, `StorageLocation`, `StorageContext`, `MaintenanceContext`, `PrivateRoutes` ou providers da area logada.

## Como Propor Uma Mudanca Antes de Editar

Antes de implementar qualquer alteracao, o agente deve se comportar como autor de uma mudanca revisavel. O objetivo nao e produzir texto burocratico, e sim deixar claro qual problema sera resolvido, onde esta a causa raiz e qual o menor conjunto de arquivos necessario para isso.

### Fluxo esperado antes de editar

1. Explicar o problema identificado em termos comportamentais e concretos.
2. Explicar a causa raiz encontrada e em qual camada ela realmente vive.
3. Listar os arquivos que pretende alterar.
4. Justificar cada alteracao pelo papel arquitetural do arquivo.
5. Informar riscos, especialmente quando a mudanca toca auth, storage, maintenance, rotas privadas, providers globais ou `AxiosHttpClient`.
6. Implementar a menor mudanca que resolva o problema solicitado.
7. Validar no menor escopo possivel, preferindo testes e checks da feature.
8. Gerar um resumo final informando o que mudou, como foi validado e quais riscos residuais permanecem.

### O que a proposta precisa deixar explicito

- qual sintoma foi observado;
- qual e o primeiro ponto de decisao real que controla esse sintoma;
- quais arquivos sao necessarios e quais arquivos ficaram explicitamente fora do escopo;
- qual validacao sera usada logo apos a primeira alteracao relevante;
- qual o raio de impacto esperado.

### Exemplo de proposta correta antes de editar um bug de login

- Problema identificado: o fluxo de documento abre modal incorreto no onboarding.
- Causa raiz: a decisao de modal e de reset de formulario acontece em `src/main/hooks/useAuth/useActionsAuth.ts`, dentro de `checkDocument`, nao na page nem no componente visual.
- Arquivos pretendidos: `src/main/hooks/useAuth/useActionsAuth.ts`.
- Arquivos possivelmente necessarios se o endpoint ou parsing estiver errado: `src/data/useCases/checkDocument/remoteCheckDocument.ts`.
- Justificativa: modal, storage temporario, etapas de formulario e redirect pertencem a `main`; payload, response e mapeamento remoto pertencem a `data/useCases`.
- Riscos: regressao em `userNotFound`, `linkCampaignUser`, fluxos de idwall e modal `loginCheck`.
- Validacao planejada: `npm run test -- src/data/useCases/checkDocument/remoteCheckDocument.spec.ts`, `npm run test -- src/data/useCases/checkDocument/userNotFound.test.ts` e `npx cypress run --spec cypress/e2e/login/attemptsModals.cy.ts` se a mudanca atingir o comportamento final da UI.

### Exemplo de proposta correta antes de editar um bug remoto de notificacao

- Problema identificado: notificacoes nao sao marcadas como lidas apos a acao do usuario.
- Causa raiz: a feature decide a chamada em `src/main/hooks/useNotification/useActionsNotification.ts`, mas o comportamento remoto esta em `src/data/useCases/notificationReaded/remoteNotificationReaded.ts` e e agregado por `src/data/composition/notification.ts`.
- Arquivos pretendidos: `src/data/useCases/notificationReaded/remoteNotificationReaded.ts` e, se necessario, `src/main/hooks/useNotification/useActionsNotification.ts`.
- Justificativa: request e response pertencem a `data`; atualizacao do estado local e efeitos de UI pertencem a `main/hooks`.
- Riscos: regressao em exclusao, filtro por mes ou ano e leitura de termos ou politicas.
- Validacao planejada: `npm run test -- src/data/useCases/notificationReaded/remoteNotificationReaded.spec.ts`, `npm run test -- src/data/useCases/notification/remoteNotification.spec.ts` e `npx cypress run --spec cypress/e2e/notification/index.cy.ts` quando o fluxo visivel mudar.

### Sinais de proposta fraca antes da implementacao

- a causa raiz e descrita apenas como "bug na tela" sem nomear o ponto de decisao;
- a lista de arquivos pretendidos inclui paginas, providers e componentes ao mesmo tempo sem justificativa clara;
- o agente propoe renomear, mover ou "padronizar" arquivos durante um fix local;
- o plano de validacao comeca com `npm run build` ou revisao de diff, mesmo havendo spec focado para o mesmo fluxo;
- o risco nao menciona auth, storage, maintenance, modal ou provider mesmo quando a mudanca toca essas areas.

## Estrategia de Validacao

Toda alteracao feita por agente deve ter validacao executavel no menor escopo possivel. O objetivo nao e "passar no build" por ultimo; o objetivo e usar a menor verificacao capaz de falsificar a hipotese atual logo apos a mudanca.

### Ordem preferencial de validacao

1. Validar o arquivo ou a camada alterada com o teste mais especifico disponivel.
2. Validar a feature diretamente impactada.
3. Validar fluxos criticos correlatos apenas quando a mudanca tocar areas de alto raio de impacto.
4. Usar lint focado quando nao houver teste especifico.
5. Usar build global como ultima camada de confianca, nao como primeiro sinal.

### Regras praticas de validacao

- Valide no menor escopo possivel.
- Prefira validacao da feature antes de testar fluxos globais.
- Valide a camada alterada primeiro, depois a camada consumidora imediata.
- Evite regressao em auth, storage, modal, maintenance e rotas privadas sempre que uma dessas areas for tocada.
- Se alterar `Remote*` ou `AxiosHttpClient`, valide request, parsing, status code e headers.
- Se alterar `StorageLocation` ou `StorageContext`, valide escrita, leitura, limpeza e efeitos de sessao.
- Se alterar `Modalcontext`, valide abertura, fechamento, queue e callback do fluxo afetado.
- Se alterar `PrivateRoutes` ou `MaintenanceContext`, valide loading inicial, shell autenticado e bloqueio por manutencao.

### Mapa de validacao por area

| Area alterada                                                      | Validacao minima recomendada                                                                                                                          | Escalada recomendada se a mudanca for visivel ao usuario                                                                |
| ------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `src/data/useCases/login/remoteLogin.ts`                           | `npm run test -- src/data/useCases/login/remoteLogin.spec.ts`                                                                                         | `npx cypress run --spec cypress/e2e/login/index.cy.ts`                                                                  |
| `src/data/useCases/checkDocument/remoteCheckDocument.ts`           | `npm run test -- src/data/useCases/checkDocument/remoteCheckDocument.spec.ts`, `npm run test -- src/data/useCases/checkDocument/userNotFound.test.ts` | `npx cypress run --spec cypress/e2e/login/attemptsModals.cy.ts`                                                         |
| `src/data/useCases/transfer/remoteTransfer.ts`                     | `npm run test -- src/data/useCases/transfer/remoteTransfer.spec.ts`                                                                                   | Validar o fluxo de transferencia da feature correspondente apos a mudanca em `main/hooks`.                              |
| `src/data/useCases/Balance/remoteBalance.ts`                       | `npm run test -- src/data/useCases/Balance/remoteBalance.spec.ts`                                                                                     | Validar a tela que depende do saldo atualizado, como cartoes ou transferencia.                                          |
| `src/data/useCases/Cards/remoteCards.ts`                           | `npm run test -- src/data/useCases/Cards/remoteCards.spec.ts`                                                                                         | Validar recarga de cartoes via `useActionsOnReady` e `useActionsCard`.                                                  |
| `src/data/useCases/blockCard/remoteBlockCard.ts`                   | `npm run test -- src/data/useCases/blockCard/remoteBlockCard.spec.ts`                                                                                 | `npx cypress run --spec cypress/e2e/cardBlock/index.cy.ts`                                                              |
| `src/data/useCases/notification/remoteNotification.ts`             | `npm run test -- src/data/useCases/notification/remoteNotification.spec.ts`                                                                           | `npx cypress run --spec cypress/e2e/notification/index.cy.ts`                                                           |
| `src/data/useCases/notificationReaded/remoteNotificationReaded.ts` | `npm run test -- src/data/useCases/notificationReaded/remoteNotificationReaded.spec.ts`                                                               | `npx cypress run --spec cypress/e2e/notification/index.cy.ts`                                                           |
| `src/data/useCases/deleteNotification/remoteDeleteNotification.ts` | `npm run test -- src/data/useCases/deleteNotification/remoteDeleteNotification.spec.ts`                                                               | `npx cypress run --spec cypress/e2e/notification/index.cy.ts`                                                           |
| `src/infra/cache/storageLocation.ts`                               | `npm run test -- src/infra/cache/storageLocation.spec.ts`                                                                                             | Validar login e logout se a mudanca afetar sessao.                                                                      |
| `src/infra/http/axiosClient/axiosClient.ts`                        | `npm run test -- src/infra/http/axiosClient/axiosClient.spec.ts`                                                                                      | `npx cypress run --spec cypress/e2e/login/index.cy.ts` e smoke dos fluxos autenticados mais sensiveis.                  |
| `src/main/hooks/useAuth/useActionsAuth.ts`                         | `npx eslint src/main/hooks/useAuth/useActionsAuth.ts` e specs remotos relacionados                                                                    | `npx cypress run --spec cypress/e2e/login/index.cy.ts`, `npx cypress run --spec cypress/e2e/login/attemptsModals.cy.ts` |
| `src/main/hooks/useNotification/useActionsNotification.ts`         | `npx eslint src/main/hooks/useNotification/useActionsNotification.ts` e specs remotos de notificacao                                                  | `npx cypress run --spec cypress/e2e/notification/index.cy.ts`                                                           |
| `src/main/hooks/useCard/useActionsCard.ts`                         | `npx eslint src/main/hooks/useCard/useActionsCard.ts` e specs remotos de cartao afetados                                                              | `npx cypress run --spec cypress/e2e/cardBlock/index.cy.ts` quando a mudanca atingir bloqueio ou desbloqueio             |
| `src/main/hooks/useOnReady/useActionsOnReady.ts`                   | `npx eslint src/main/hooks/useOnReady/useActionsOnReady.ts` e specs de `remoteUser`, `remoteCards`, `remoteCampaign` quando aplicavel                 | Smoke da area autenticada logo apos login                                                                               |
| `src/main/contexts/Modalcontext/useActionsModal.ts`                | `npx eslint src/main/contexts/Modalcontext/useActionsModal.ts`                                                                                        | Validar a feature que usa o modal afetado, especialmente login ou fluxos autenticados com queue                         |
| `src/main/contexts/MaintenanceContext/index.tsx`                   | `npx eslint src/main/contexts/MaintenanceContext/index.tsx`                                                                                           | Smoke da area autenticada em loading, manutencao ativa e manutencao ausente                                             |
| `src/main/routes/PrivateRoutes/index.tsx`                          | `npx eslint src/main/routes/PrivateRoutes/index.tsx`                                                                                                  | Smoke do shell autenticado, incluindo `Header`, `Modais`, `Interceptor`, loading e maintenance                          |

### Exemplos operacionais de validacao

- Se a mudanca foi em `src/main/hooks/useAuth/useActionsAuth.ts` por causa de redirect ou storage, valide primeiro o hook com lint focado e os `Remote*` diretamente envolvidos; depois execute o fluxo de login em `cypress/e2e/login/index.cy.ts`.
- Se a mudanca foi em `src/infra/http/axiosClient/axiosClient.ts`, a validacao minima e `src/infra/http/axiosClient/axiosClient.spec.ts`; depois disso, trate login e algum fluxo autenticado como validacao obrigatoria, porque o impacto e transversal.
- Se a mudanca foi em `src/main/contexts/Modalcontext/useActionsModal.ts`, escolha o fluxo real que usa o modal alterado. Para login, `cypress/e2e/login/attemptsModals.cy.ts` e mais valioso do que um build global.
- Se a mudanca foi em notificacoes, combine spec remoto com `cypress/e2e/notification/index.cy.ts` para cobrir busca, filtro, leitura e exclusao no caminho real da UI.
- Se a mudanca foi em cartao, combine spec remoto com o fluxo real afetado. Para bloqueio, use `cypress/e2e/cardBlock/index.cy.ts`.

### Quando subir o escopo de validacao

- Suba de spec para Cypress quando a mudanca alterar comportamento visivel da feature.
- Suba de feature para shell autenticado quando a mudanca tocar provider global, route guard, manutencao, storage ou `AxiosHttpClient`.
- Suba para `npm run build` apenas quando a mudanca atravessar varias camadas ou quando nao houver teste mais focado disponivel.
- Nao use diff manual como substituto de validacao executavel quando houver spec ou fluxo automatizado real.

## Review Checklist

Antes de concluir uma implementacao, confirme:

- a mudanca foi feita na camada que realmente decide o comportamento;
- `presentation` nao passou a depender de `data` ou `infra` diretamente;
- `main/hooks` e `main/contexts` nao passaram a depender de componente, asset ou config visual para expressar regra de negocio;
- contratos, tipos e erros compartilhados continuam em `domain`;
- chamada de API, parsing e mapeamento de resposta ficaram em `data`;
- detalhes de biblioteca, browser, storage e autenticacao ficaram em `infra`;
- novos providers, rotas ou modais foram ligados em `main`, nao espalhados em componentes aleatorios;
- a alteracao nao ampliou uma excecao arquitetural existente sem necessidade clara;
- existe uma validacao no menor escopo possivel para o fluxo alterado.
