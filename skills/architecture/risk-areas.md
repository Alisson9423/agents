# Architecture Index (SKILL.MD)

## Objetivo

Este arquivo funciona como índice leve e sistema de roteamento da arquitetura.

A regra principal é:
não carregue tudo — carregue apenas o módulo que contém o ponto de decisão.

## Estratégia de carregamento

Sempre comece pelo menor módulo possível que resolve a dúvida.

Carregue apenas um dos módulos iniciais:

- [core.md](./core.md): visão geral, fluxo dominante e modelo mental do sistema
- [data-layer.md](./data-layer.md): requests, parsing, statusCode, mapeamento de erro e composição de dados
- [dependencies.md](./dependencies.md): direção de dependências e limites entre camadas
- [risk.md](./risk.md): áreas críticas e comportamento de alto impacto

## Regra principal

Código não deve ser alterado fora da camada que decide o comportamento.

Se o arquivo atual não contém decisão, ele é apenas passagem.

## Roteamento rápido

- core.md → entender arquitetura antes de mudanças estruturais
- data-layer.md → qualquer coisa envolvendo API, Remote\*, parsing ou erro
- dependencies.md → dúvidas de acoplamento e fronteiras entre camadas
- risk.md → auth, storage, providers, HTTP client e shell da aplicação

## Escalonamento

Use apenas quando necessário:

- layers.md → visão completa de responsabilidades
- feature-blueprint.md → criação de novas features
- investigation-guide.md → debugging e rastreamento de causa raiz
- anti-patterns.md → validação de práticas proibidas
- risk-areas.md → impacto sistêmico e áreas sensíveis
- known-exceptions.md → comportamento legado permitido

## Regra de investigação

Sempre siga este princípio:

Não corrija o sintoma. Encontre o ponto de decisão.

O ponto de decisão é onde ocorre pelo menos um destes:

- escolha de rota ou fluxo
- escolha de modal
- escrita ou leitura de storage
- transformação de payload
- mapeamento de erro
- decisão de autenticação ou acesso

## Ordem de investigação padrão

presentation → main → data → infra

Mas a alteração deve ocorrer no ponto de decisão, não onde o sintoma aparece.

## Regra de segurança

Nunca altere:

- AxiosHttpClient
- StorageLocation
- PrivateRoutes
- Providers globais
- MaintenanceContext

sem evidência clara de causa raiz nesses pontos.

---

# Diretriz de leitura mínima

Sempre comece com:

1. O menor módulo possível
2. O arquivo mais próximo do comportamento observado
3. O ponto de decisão (não o sintoma)

---

# Anti-drift rule

Se você precisar alterar mais de uma camada para resolver um problema:

→ você provavelmente não encontrou o ponto de decisão ainda
