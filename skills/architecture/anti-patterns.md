# Anti-Patterns

## Related Documentation

- [architecture.md](./architecture.md)
- [dependency-rules.md](./dependency-rules.md)
- [feature-blueprint.md](./feature-blueprint.md)
- [known-exceptions.md](./known-exceptions.md)

## Nunca Faca

Evite os padroes abaixo. Quando eles ja existirem, trate-os como legado localizado, nao como modelo para novas alteracoes.

- Chamada HTTP em componente, page, modal ou hook visual.
- Instanciacao direta de `AxiosHttpClient` fora de `infra` e `data/composition`.
- Acesso direto a `localStorage` fora de `infra`, salvo excecao legada claramente isolada. `src/main/contexts/MaintenanceContext/index.tsx` hoje faz isso e deve ser tratado como area sensivel, nao como padrao.
- Logica de negocio em `src/main/pages`. Use `src/main/pages/Login/index.tsx` como referencia de wrapper fino.
- Instanciar composicao de `data` diretamente em `presentation`. Isso ja acontece em `src/presentation/components/ConfirmEmail/index.tsx` e em `src/presentation/components/Dashboard/Hook/useActionsCards.ts`, mas nao deve se espalhar.
- Duplicar parsing de API, mapeamento de erro ou validacao em `main` e `presentation` quando isso deveria ficar em `data/useCases`.
- Criar provider novo para resolver estado restrito a uma unica feature ou tela quando um hook existente basta.
- Abrir excecao arquitetural nova so para evitar percorrer a cadeia correta da feature.
- Alterar varias camadas por conveniencia quando uma unica camada controla a decisao.

## Quando Refatorar

- Reutilize hooks, contextos, `Remote*`, composicoes e contratos de `domain` antes de criar nova abstracao.
- Evite abstracao criada para um unico uso se a feature atual ja tem um modulo claro para receber a mudanca.
- Preserve convencoes locais de nomes, exports e organizacao de pasta. Nao tente corrigir inconsistencia historica em todo o repositorio sem solicitacao explicita.
- Valide impacto em `src/main/providers/index.tsx` e `src/main/providers/userSide.tsx` antes de mover, renomear ou remover provider.
- Valide impacto em `src/data/composition/*` antes de renomear metodos, contratos ou dependencias de feature.
- Valide impacto em rotas, barrels e exports publicos antes de mover arquivos entre camadas.
- Separe cleanup arquitetural de mudanca comportamental sempre que possivel.
- Se a refatoracao tocar auth, storage, manutencao ou rotas privadas, reduza o escopo e valide esse fluxo antes de continuar.
- Nao transforme uma excecao existente em convencao ampla.

## Como Conter Debito Tecnico

As regras abaixo transformam a arquitetura descrita nesta base em regras praticas de implementacao para agentes. O objetivo e evitar diffs desnecessarios, preservar o desenho dominante das features e reduzir o numero de excecoes arquiteturais novas introduzidas por IA.

### Reutilizacao obrigatoria antes de criar algo novo

- Reutilize contratos existentes antes de criar novos tipos, modelos ou interfaces.
- Procure primeiro em `src/domain/models`, `src/domain/useCases` e `src/data/protocols` antes de declarar um contrato novo.
- Se a mudanca envolver storage, revise antes `SetStorage`, `GetStorage` e `ClearStorage` consumidos por `src/infra/cache/storageLocation.ts` e expostos por `src/main/contexts/StorageContext/useActionsStorageContext.ts`.
- Se a mudanca envolver autenticacao, campanha, documento ou usuario, procure primeiro os modelos ja usados por `src/main/hooks/useAuth/useActionsAuth.ts`, como `LoginParam`, `LoginModel`, `Campaign`, `CheckCampaignParam`, `CheckDocumentParam` e correlatos.
- Nao duplique tipos ja existentes so para "desacoplar" um arquivo local. Neste repositorio, o custo de tipos paralelos costuma aparecer depois como parsing duplicado, conversoes desnecessarias e regressao silenciosa.

### Reutilize hooks, contexts e composicoes antes de criar outros

- Reutilize hooks existentes antes de criar um novo hook de feature. Procure primeiro em `src/main/hooks` e `src/main/contexts`.
- Antes de criar um provider novo, revise `src/main/providers/index.tsx` e `src/main/providers/userSide.tsx` para confirmar se o estado realmente precisa ser global.
- Se a necessidade for autenticacao, modal, storage, dados iniciais da area logada, cartoes ou notificacoes, os pontos naturais ja existem em `useActionsAuth`, `useModal`, `useStorage`, `useActionsOnReady`, `useActionsCard` e `useActionsNotification`.
- Se apenas uma tela precisa do estado, prefira estado local ou extensao do hook da propria feature em vez de inserir um provider novo na arvore global.
- Exemplo real: `UsersideProviders` ja registra `UseOnReadyProvider`, `UseCardProvider`, `UseUploadFileProvider`, `UseProfileProvider`, `UseNotificationProvider` e `CustomNavigationProvider`. Um bug local em cartoes nao justifica adicionar outro provider global acima deles.

### Procure `Remote*` e composicoes existentes antes de criar outro fluxo remoto

- Antes de criar um `Remote*`, abra primeiro a composicao da feature em `src/data/composition`.
- `src/data/composition/auth.ts` ja agrega `RemoteCheckCampaign`, `RemoteCheckDocument`, `RemoteLogin`, `RemotePreRegister`, `RemoteRegister`, `RemoteSendIdwallSdktoken`, `RemoteCep`, `RemoteGenerateCode`, `RemoteConfirmCode` e `RemoteConsultDocuments`.
- `src/data/composition/onReady.ts` ja agrega `RemoteUser`, `RemoteCards`, `RemoteCampaign`, `RemoteRules` e `TypeCards`.
- `src/data/composition/card.ts` ja agrega `RemoteBlockCard`, `RemoteUnlockCard`, `RemoteBalance`, `RemoteCards`, `RemoteSms` e `RemoteExtractCard`.
- `src/data/composition/notification.ts` ja agrega `RemoteNotification`, `RemoteDeleteNotification`, `RemoteNotificationRead` e `RemoteRules`.
- `src/data/composition/transferBetweenCards.ts` ja agrega `RemoteBalance` e `RemoteTransfer`.
- Regra pratica: se a acao desejada ja esta em uma dessas composicoes, o trabalho natural e estender o hook consumidor ou o `Remote*` existente, nao criar uma segunda cadeia paralela com outro client HTTP.

### Prefira extensao de comportamento existente em vez de substituicao completa

- Estenda o comportamento existente na feature antes de reescrever o fluxo inteiro.
- Se a mudanca for no login, estenda `src/main/hooks/useAuth/useActionsAuth.ts` e, quando necessario, `src/data/composition/auth.ts` ou o `Remote*` correspondente.
- Se a mudanca for no bootstrap da area logada, estenda `src/main/hooks/useOnReady/useActionsOnReady.ts` e `src/data/composition/onReady.ts`.
- Se a mudanca for em bloqueio, desbloqueio, SMS, saldo ou extrato de cartao, estenda `src/main/hooks/useCard/useActionsCard.ts` e `src/data/composition/card.ts`.
- Se a mudanca for em leitura, filtro ou exclusao de notificacoes, estenda `src/main/hooks/useNotification/useActionsNotification.ts` e `src/data/composition/notification.ts`.
- Exemplo real: `useActionsCard` chama `onLoad()` depois de mutacoes como bloqueio, desbloqueio e toggle de SMS para reidratar a feature. Ao adicionar outra mutacao de cartao, preserve esse padrao de recarga antes de inventar um segundo caminho de sincronizacao.

### Nao crie abstracoes para um unico uso

- Nao extraia service, helper, provider, hook ou adapter novo para um unico fluxo sem evidencias de reutilizacao imediata.
- Nao crie uma nova camada intermediaria apenas para evitar tocar o hook ou o `Remote*` corretos.
- Nao crie wrapper em volta de `Auth`, `Card`, `Notification` ou `OnReady` se a feature ja usa essas composicoes diretamente.
- Se o codigo novo sera consumido por apenas uma pagina ou um unico hook, mantenha a mudanca no modulo ja dono daquele comportamento.
- Exemplo real: um ajuste local em `src/main/hooks/useTransfer/useActionsuseTransfers.ts` nao justifica criar um novo provider em `src/main/providers/userSide.tsx`.

### Nao duplique tipos, parsing ou validacoes

- Nao duplique validacoes que ja existem em hooks, `Remote*` ou utilitarios da feature.
- Se o valor de transferencia precisa ser limitado pelo saldo, a propria feature ja faz isso em `src/main/hooks/useTransfer/useActionsuseTransfers.ts` ao comparar o valor digitado com `mainCard.balance`.
- Se o fluxo de login decide modal, etapas de formulario, storage temporario, storage definitivo e redirect, isso ja esta concentrado em `src/main/hooks/useAuth/useActionsAuth.ts`. Nao replique a mesma decisao em page, componente ou modal content.
- Se a fila de notificacoes no carregamento depende de regras do usuario e dos cartoes, isso ja esta concentrado em `src/main/hooks/useOnReady/useActionsOnReady.ts` por meio de `OnReadNotification` e `setQueue`. Nao mova essa orquestracao para `presentation`.
- Se a logica de cache de manutencao tem TTL e fallback especifico para status `530`, ela ja esta em `src/main/contexts/MaintenanceContext/index.tsx`. Nao replique esse cache em paginas individuais.

### Mantenha nomenclatura e padrao local da feature

- Mantenha a nomenclatura coerente com a feature atual em vez de introduzir nomes "mais bonitos" no meio da alteracao.
- O encadeamento dominante do repositorio e `useActions<Feature>` em `main/hooks`, `<Feature>` em `data/composition` e `Remote<Acao>` em `data/useCases`.
- Exemplos reais: `useActionsCard` -> `Card` -> `RemoteBlockCard`; `useActionsNotification` -> `Notification` -> `RemoteNotification`; `useActionsAuth` -> `Auth` -> `RemoteLogin`.
- Preserve o padrao local mesmo quando houver inconsistencias legadas. Exemplo real: `src/main/hooks/useTransfer/useActionsuseTransfers.ts` e um nome imperfeito, mas um bug local na feature de transferencia nao justifica renomear arquivo, exports e imports em cascata.
- Regra operacional: primeiro resolva o problema solicitado. So proponha normalizacao de nomes em alteracao separada e explicitamente aprovada.

### Siga o padrao ja existente da feature antes de propor outro

- Se a feature ja segue o fluxo `page -> provider -> hook -> composition -> Remote*`, mantenha esse fluxo.
- `src/main/pages/Login/index.tsx` e a referencia de page fina.
- `src/main/hooks/useAuth/useActionsAuth.ts` e a referencia de hook que decide storage, modal, etapas e navegacao.
- `src/data/composition/auth.ts` e a referencia de composicao que agrega multiplos `Remote*` sobre um unico `AxiosHttpClient`.
- `src/main/contexts/Modalcontext/useActionsModal.ts` e a referencia de contexto que controla fila, abertura, fechamento e tipo de modal.
- `src/main/contexts/StorageContext/useActionsStorageContext.ts` e a referencia de contexto fino que so adapta o acesso ao `StorageLocation`.

### Perguntas obrigatorias antes de criar arquivo novo

- Ja existe modelo equivalente em `src/domain/models`?
- Ja existe contrato equivalente em `src/domain/useCases` ou `src/data/protocols`?
- Ja existe hook ou contexto de feature em `src/main/hooks` ou `src/main/contexts`?
- Ja existe composicao em `src/data/composition` que agrega os `Remote*` necessarios?
- Ja existe `Remote*` que pode ser estendido em vez de duplicado?
- Ja existe provider registrado em `src/main/providers/index.tsx` ou `src/main/providers/userSide.tsx` que cobre o estado compartilhado?
- Se alguma resposta for "sim", a preferencia padrao e reutilizar ou estender antes de criar.

### Regras rigidas de escopo

- Resolva apenas o problema solicitado.
- Nao realize refatoracoes paralelas sem autorizacao explicita.
- Nao renomeie arquivos, tipos, hooks, providers ou composicoes sem necessidade funcional direta.
- Nao mova arquivos entre camadas sem justificar por que a camada atual esta errada e por que a nova camada passa a ser a dona natural da decisao.
- Nao altere codigo fora da feature investigada so para "aproveitar" o contexto aberto.
- Nao modifique a arquitetura global para resolver um bug local.
- Nao toque `src/main/providers/index.tsx`, `src/main/providers/userSide.tsx`, `src/main/routes/PrivateRoutes/index.tsx`, `src/infra/http/axiosClient/axiosClient.ts` ou `src/infra/cache/storageLocation.ts` sem evidencias de causa raiz nessas areas.
- Mantenha o menor diff possivel, preservando nomes, estrutura de pasta, exports publicos e ordem de providers quando isso nao fizer parte do problema.
- Priorize seguranca, previsibilidade e reversibilidade da mudanca.

### Boas e mas praticas de escopo

| Situacao                            | Boa pratica                                                                                                                                                                                                          | Ma pratica                                                                                                      |
| ----------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| Modal errado no login               | Ajustar `src/main/hooks/useAuth/useActionsAuth.ts` e, se necessario, `src/data/useCases/checkDocument/remoteCheckDocument.ts`.                                                                                       | Alterar `src/main/routes/PrivateRoutes/index.tsx` ou componentes visuais de modal sem evidencias de causa raiz. |
| Validacao de valor em transferencia | Corrigir `src/main/hooks/useTransfer/useActionsuseTransfers.ts` e reaproveitar `RemoteBalance` ou `RemoteTransfer` se o bug vier da regra remota.                                                                    | Renomear o hook, mover a regra para `presentation` ou criar provider novo para um fluxo de uma tela.            |
| Problema de leitura de notificacao  | Ajustar `src/main/hooks/useNotification/useActionsNotification.ts` e `src/data/useCases/notificationReaded/remoteNotificationReaded.ts` se necessario.                                                               | Reorganizar `UsersideProviders` ou mover notificacoes para outro contexto global.                               |
| Bug de bloqueio de cartao           | Corrigir `src/main/hooks/useCard/useActionsCard.ts` e, se o request estiver errado, `src/data/useCases/blockCard/remoteBlockCard.ts`.                                                                                | Reescrever `src/data/composition/card.ts` inteira ou criar nova composicao paralela.                            |
| Problema de storage apos login      | Ajustar primeiro `src/main/hooks/useAuth/useActionsAuth.ts` e `src/main/contexts/StorageContext/useActionsStorageContext.ts`; tocar `src/infra/cache/storageLocation.ts` so se o adaptador estiver realmente errado. | Espalhar `localStorage.setItem` manual em pages, componentes e contexts.                                        |
| Problema de manutencao global       | Atuar em `src/main/contexts/MaintenanceContext/index.tsx` e somente tocar `src/main/routes/PrivateRoutes/index.tsx` se a renderizacao do shell estiver errada.                                                       | Adicionar checagens de manutencao em cada page autenticada.                                                     |
| Pequena melhoria em OnReady         | Estender `src/main/hooks/useOnReady/useActionsOnReady.ts` ou `src/data/composition/onReady.ts`.                                                                                                                      | Criar outro hook global para recarregar dados ja controlados por `UseOnReadyProvider`.                          |
| Ajuste visual em modal              | Editar `src/presentation/components/Modais/index.tsx` ou o componente visual especifico.                                                                                                                             | Mover logica de fila, callback ou tipo de modal para `presentation`.                                            |

### Mudancas explicitamente fora do escopo por padrao

- Renomeacao de arquivos como cleanup cosmetico.
- Reorganizacao de pastas entre `domain`, `data`, `infra`, `main` e `presentation`.
- Troca de naming em toda a feature para "padronizar" o repositorio.
- Substituicao de hooks existentes por novo contexto global.
- Remocao de excecoes legadas que nao fazem parte do bug atual.
- Reescrita de fluxo inteiro quando um ajuste local na regra resolve o problema.

### Regra de ouro de diff minimo

- Se a mesma correcao pode ser feita em um hook existente ou por uma nova abstracao, escolha o hook existente.
- Se a mesma correcao pode ser feita ajustando um `Remote*` ou duplicando parsing em `main`, escolha o `Remote*`.
- Se a mesma correcao pode ser feita por extensao local ou por refatoracao estrutural ampla, escolha a extensao local.
- Se o diff tocou varios arquivos que apenas repassam props ou contexto, o agente provavelmente saiu do ponto de decisao correto.

Para as excecoes legadas concretas que ja existem no repositorio, consulte [known-exceptions.md](./known-exceptions.md).
