# Known Exceptions

## Related Documentation

- [architecture.md](./architecture.md)
- [layers.md](./layers.md)
- [dependency-rules.md](./dependency-rules.md)
- [anti-patterns.md](./anti-patterns.md)

Os pontos abaixo existem no repositorio e precisam ser entendidos como excecao controlada, nao como modelo para novas alteracoes.

Essas excecoes explicam parte do acoplamento atual entre UI, orquestracao e suporte tecnico. Ao tocar nessas areas, o objetivo deve ser conter o acoplamento e, quando houver oportunidade segura, mover a dependencia para o lado mais externo da arquitetura.

Estas ocorrencias devem ser lidas como contraexemplo, nao como padrao. Se um agente encontrar um caminho parecido, a acao correta nao e copiar a excecao, e sim voltar ao fluxo `main -> data -> infra` da feature equivalente sempre que isso for possivel sem mudar o comportamento solicitado.

## Excecao 1: `domain` importando `data/protocols`

### Problema

- `src/domain/errors/*` importa `@/data/protocols/http`.
- Isso quebra o isolamento ideal de `domain`, que deveria depender apenas de `domain`.

### Arquivos Impactados

- `src/domain/errors/*`
- `@/data/protocols/http`

### Motivo Historico

- O repositorio ja carrega esse acoplamento legado para usar `HttpStatusCode` e `HttpResponse` dentro dos erros de dominio.
- Esse desvio permanece como debito tecnico existente, nao como regra para novas implementacoes.

### Como Trabalhar Sem Aumentar o Acoplamento

- Nao introduza novos imports de `data` dentro de `domain`.
- Ao tocar nesses erros, prefira conter a dependencia no ponto atual em vez de espalha-la para novos modelos, use cases ou componentes.
- Se houver oportunidade segura de reducao de acoplamento, mova a dependencia para o lado mais externo sem alterar o contrato publico da feature.

## Excecao 2: componente de `presentation` instanciando composicao diretamente

### Problema

- `src/presentation/components/ConfirmEmail/index.tsx` instancia `new Profile()` diretamente.
- Isso contorna o fluxo esperado `main -> data -> infra` e aproxima `presentation` de composicoes concretas.

### Arquivos Impactados

- `src/presentation/components/ConfirmEmail/index.tsx`
- composicao `Profile` usada diretamente pelo componente

### Motivo Historico

- O repositorio ja possui esse acoplamento legado localizado em uma area de UI.
- A excecao foi mantida no codigo atual e deve ser tratada como desvio contido, nao como referencia para novos componentes.

### Como Trabalhar Sem Aumentar o Acoplamento

- Nao replique esse padrao em novos componentes, modais ou pages.
- Se precisar alterar o comportamento, prefira deslocar regra nova para `main/hooks` e deixar o componente consumir callbacks ou estado preparado.
- Se a excecao precisar permanecer, mantenha o desvio isolado no arquivo atual e evite criar novos imports semelhantes em `presentation`.

## Excecao 3: hook visual instanciando composicao diretamente

### Problema

- `src/presentation/components/Dashboard/Hook/useActionsCards.ts` instancia `new CardOperation()` diretamente.
- Isso introduz acoplamento entre um hook localizado em `presentation` e uma composicao concreta de dados.

### Arquivos Impactados

- `src/presentation/components/Dashboard/Hook/useActionsCards.ts`
- composicao `CardOperation` usada diretamente pelo hook visual

### Motivo Historico

- O acoplamento ja existe no legado do dashboard e ajuda a explicar parte da mistura atual entre UI e dados.
- Ele deve ser lido como debito tecnico localizado, nao como padrao para novos hooks.

### Como Trabalhar Sem Aumentar o Acoplamento

- Nao copie esse desenho para outros hooks de `presentation`.
- Ao evoluir a feature, prefira centralizar regra nova em `main/hooks` e expor apenas o estado e as acoes necessarias para a UI.
- Se uma correcao local exigir tocar esse arquivo, limite a mudanca ao comportamento solicitado e evite expandir o numero de composicoes instanciadas ali.

## Excecao 4: `main/hooks` importando assets e configuracoes de `presentation`

### Problema

- Alguns tipos e configuracoes de `main/hooks` importam `options`, formularios ou assets de `presentation`, como em `useOnReady`, `useTransfer`, `useTransferBetweenWallets`, `useNotification` e `useTep`.
- Isso reduz a neutralidade de `main` ao aproximar orquestracao de detalhes visuais e de configuracao de interface.

### Arquivos Impactados

- `src/main/hooks/useOnReady`
- `src/main/hooks/useTransfer`
- `src/main/hooks/useTransferBetweenWallets`
- `src/main/hooks/useNotification`
- `src/main/hooks/useTep`

### Motivo Historico

- O repositorio ja possui esse acoplamento legado entre orquestracao e configuracao visual em algumas features.
- O desvio permanece como excecao existente para compatibilidade com o fluxo atual da aplicacao.

### Como Trabalhar Sem Aumentar o Acoplamento

- Nao use esses imports como justificativa para novos acoplamentos entre `main` e `presentation`.
- Sempre que possivel, mantenha regra nova em `main` e empurre detalhes visuais para a borda consumidora.
- Se precisar tocar nessas features, prefira reduzir o impacto local sem espalhar `options`, formularios ou assets de `presentation` para novos hooks.

## Excecao 5: `services` importando tipos de `main`

### Problema

- `src/services/server/index.ts` importa tipos de modal de `main`.
- Isso torna `services` menos neutro do que o nome sugere e mistura uma camada de suporte tecnico com detalhes de orquestracao da aplicacao.

### Arquivos Impactados

- `src/services/server/index.ts`
- tipos de modal definidos em `main`

### Motivo Historico

- O codigo atual ja depende desse acoplamento para sustentar o fluxo existente.
- O caso deve ser tratado como debito tecnico conhecido, nao como autorizacao para que `services` passe a conhecer outras estruturas de `main`.

### Como Trabalhar Sem Aumentar o Acoplamento

- Nao introduza novas dependencias de `main` dentro de `services`.
- Ao evoluir o fluxo, mantenha o acoplamento legado restrito ao ponto atual e prefira deslocar novos contratos para camadas mais apropriadas.
- Se houver oportunidade segura de limpeza, reduza a dependencia sem reespalhar tipos de modal para novos modulos de suporte.
