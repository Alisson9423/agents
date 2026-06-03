# Layers (Architecture Map)

## Objetivo

Definir responsabilidades e fronteiras entre camadas.

Este arquivo deve ser usado apenas para:

- decidir onde uma mudança pertence
- validar direção de dependência
- evitar acoplamento entre camadas

---

# domain

## Responsabilidade

Definir o núcleo de negócio da aplicação.

## Contém

- modelos de negócio
- contratos de use cases
- erros semânticos

## Regras

- não depende de nenhuma outra camada
- deve ser estável ao longo do tempo

## Dependências permitidas

- nenhuma (somente domínio)

---

# data

## Responsabilidade

Implementar casos de uso e transformar dados externos.

## Contém

- implementações de use cases
- mapeamento request/response
- protocolos de acesso a dados
- composição de features

## Regras

- depende de `domain`
- não pode depender de `main` ou `presentation`

## Dependências permitidas

- domain
- data/protocols
- infra (apenas na composição)

---

# infra

## Responsabilidade

Adaptadores concretos de APIs e storage.

## Contém

- HTTP client
- cache/storage
- integrações externas

## Regras

- implementa contratos de `data`
- não conhece UI ou fluxo de aplicação

## Dependências permitidas

- data/protocols
- domain (apenas tipos)

---

# main

## Responsabilidade

Orquestração da aplicação React.

## Contém

- rotas
- providers
- hooks de fluxo
- contexts
- bootstrap da aplicação

## Regras

- conecta data + infra + presentation
- não deve conter regra de negócio pura

## Dependências permitidas

- data (composition)
- domain
- infra
- presentation

---

# presentation

## Responsabilidade

Camada de UI.

## Contém

- componentes visuais
- páginas
- estilos
- assets

## Regras

- não acessa data diretamente
- recebe dados via main/hooks/contexts
- não implementa regra de negócio

## Dependências permitidas

- domain
- main (hooks/contexts/routes)
- utils / theme / services visuais

---

# REGRA GLOBAL DE ARQUITETURA

- Dependências devem sempre seguir direção:
  domain → data → infra → main → presentation

- É proibido inverter dependências

- É proibido atravessar camadas diretamente fora do fluxo definido

---

# PROIBIÇÕES DE ESCALONAMENTO

Este arquivo não deve ser usado para:

- investigar implementação real de código
- citar paths específicos do projeto
- descrever instâncias ou classes concretas
- explicar fluxo real de execução

---

# PRINCÍPIO CENTRAL

> Este arquivo define fronteiras, não implementações.
