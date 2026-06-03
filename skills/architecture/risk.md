# Risk

## Objetivo

Mapa minimo das areas com maior raio de impacto. Carregue este arquivo apenas quando a mudanca tocar infraestrutura transversal, bootstrap global ou legado sensivel.

## Areas de alto impacto

- `AxiosHttpClient`: centraliza `Authorization`, `x-token-auth2`, refresh de token, fila de refresh e base URL. Uma mudanca aqui afeta praticamente toda chamada remota.
- `StorageLocation`: encapsula `localStorage` da aplicacao inteira. `clearAll()` altera logout, sessao e recuperacao de estado.
- `StorageContext`: e o ponto padrao de leitura e escrita de storage usado por hooks de feature; uma mudanca aqui se propaga para varias features.
- `MaintenanceContext`: pode bloquear a navegacao da area logada e mascarar bugs de rota ou bootstrap.
- `PrivateRoutes`: define o shell autenticado, incluindo providers, modais, interceptores e telas globais; uma mudanca afeta toda a area logada.
- Providers da area logada: adicionar, remover ou reordenar providers muda inicializacao, side effects e dependencias compartilhadas.
- Fluxo de autenticacao: `UseAuthenticationProvider` e `useActionsAuth` concentram onboarding, login, preregistro, storage, modal e redirect.

## Excecoes legadas que nao devem se espalhar

- `domain` importando `data/protocols` em erros de dominio e um desvio legado contido, nao uma regra nova.
- `src/presentation/components/ConfirmEmail/index.tsx` instancia `new Profile()` diretamente; trate como excecao, nao como padrao.
- Hooks visuais em `presentation` que instanciam composicoes concretas sao debito tecnico localizado.
- Alguns `main/hooks` importam configuracoes ou assets de `presentation`; isso nao autoriza novos acoplamentos do mesmo tipo.
- `services` conhecendo tipos de `main` permanece um acoplamento legado que deve ficar isolado.

## Como tocar essas areas

- So altere quando a causa raiz realmente estiver nelas.
- Em auth, rastreie primeiro `page -> provider -> hook -> composition -> Remote* -> AxiosHttpClient`.
- Prefira conter o acoplamento existente em vez de replica-lo.
- Para o catalogo completo de excecoes e riscos, consulte [known-exceptions.md](./known-exceptions.md) e [risk-areas.md](./risk-areas.md).# Architecture Risk

## Quando carregar

Carregue este modulo ao tocar auth, storage, providers, rotas globais, bootstrap autenticado, cliente HTTP ou legado arquitetural sensivel.

## Areas de alto impacto

- `AxiosHttpClient`: centraliza `Authorization`, `x-token-auth2`, refresh de token, fila de refresh e base URL. Mudancas aqui se espalham por quase toda chamada remota.
- `StorageLocation`: encapsula `localStorage` para a aplicacao inteira. `clearAll()` impacta logout, sessao e recuperacao de estado.
- `StorageContext`: e o caminho padrao de leitura e escrita de storage usado por hooks de autenticacao. Nao mova regra de negocio para esse contexto.
- `MaintenanceContext`: pode bloquear navegacao e mascarar bugs de rota ou bootstrap. Trate como legado sensivel.
- `PrivateRoutes`: define o shell da area autenticada. Qualquer mudanca afeta varias telas logadas ao mesmo tempo.
- Providers da area logada: adicionar, remover ou reordenar providers muda inicializacao, side effects e dependencias do fluxo autenticado.
- Fluxo de autenticacao: `UseAuthenticationProvider` e `useActionsAuth` concentram onboarding, login, storage, modal, redirect e integracoes correlatas.

## Padroes perigosos

- chamar API direto de componente React, page, modal content ou provider visual;
- espalhar acesso cru a `localStorage` ou `StorageLocation` fora do fluxo padrao;
- usar rotas globais, providers ou shells autenticados para resolver regra local de feature;
- mover parsing remoto, payload, `statusCode` ou mapeamento de erro para fora de `data/useCases`;
- criar provider global para estado que pertence a uma unica tela.

## Excecoes legadas que nao devem se espalhar

- `src/domain/errors/*` importa `@/data/protocols/http`.
- `src/presentation/components/ConfirmEmail/index.tsx` instancia `new Profile()` diretamente.
- `src/presentation/components/Dashboard/Hook/useActionsCards.ts` instancia `new CardOperation()` diretamente.
- Alguns hooks de `main` importam `options`, formularios ou assets de `presentation`.
- `src/services/server/index.ts` importa tipos de modal de `main`.

Trate esses pontos como debito tecnico contido. Se precisar tocar neles, limite a mudanca ao comportamento solicitado e nao replique o padrao em novos fluxos.

## Escalonamento

Se este resumo nao bastar, desca para [risk-areas.md](./risk-areas.md), [known-exceptions.md](./known-exceptions.md) e [anti-patterns.md](./anti-patterns.md).
