# Evolva

Aplicativo de **treinamento comportamental assistido por IA**. O Evolva ajuda pessoas a
mudarem comportamentos que desejam (ex.: vencer a timidez, ser mais assertivo, falar em
público) por meio de um **coach conversacional com IA**: o usuário pratica situações reais
em role-play (texto e voz), recebe feedback personalizado e segue um plano que se adapta ao
seu progresso.

> **Exemplo:** um usuário tímido que quer ser mais extrovertido define essa meta, faz uma
> avaliação inicial e passa a treinar com o coach IA cenários como "puxar conversa com um
> desconhecido", "fazer uma pergunta numa reunião" ou "discordar de alguém educadamente".
> A cada treino recebe feedback e o plano evolui.

## Status

Fase de **concepção / planejamento**. Ainda não há código — esta etapa produz a
documentação de produto e o plano de implementação.

O desenvolvimento usará o template **`project-templates/fullstack-nestjs-angular`**
(monorepo NestJS 8 + Prisma/MySQL + Bull/Redis + **Angular 20**), que já traz autenticação,
usuários, **sistema de créditos** (reaproveitado para controlar custo de IA), fila
assíncrona, app-config, Docker e gerador de módulos. O scaffolding em si será feito numa
etapa posterior.

## Documentação

### Plano (núcleo)

| Documento | Conteúdo |
|-----------|----------|
| [01 — Visão e Produto](docs/01-visao-e-produto.md) | Problema, público, personas, proposta de valor e funcionalidades. |
| [02 — Metodologia Comportamental](docs/02-metodologia-comportamental.md) | Fundamentação de como a mudança acontece e como o coach IA opera. |
| [03 — Arquitetura Técnica](docs/03-arquitetura-tecnica.md) | Stack, IA/LLM, voz, modelo de dados e integrações. |
| [04 — Plano de Implementação](docs/04-plano-de-implementacao.md) | Fases, épicos e tarefas com esforço em homem-dia. |
| [05 — MVP e Roadmap](docs/05-mvp-e-roadmap.md) | Escopo do MVP, fora de escopo, riscos, decisões e questões abertas. |
| [06 — Habilidade "Iniciar conversas"](docs/06-habilidade-iniciar-conversas.md) | Spec completa da 1ª habilidade: níveis, cenários, rubrica e missões. |
| [07 — Design de Prompts e IA](docs/07-design-de-prompts-ia.md) | Papéis da IA, prompts, saída estruturada, guardrails e fluxo da sessão. |

### Documentação auxiliar

| Documento | Conteúdo |
|-----------|----------|
| [08 — Modelo de Dados](docs/08-modelo-de-dados.md) | Esboço Prisma das novas entidades (MySQL), enums e relações. |
| [09 — Fluxos de Tela](docs/09-fluxos-de-tela.md) | Telas e navegação (wireframes textuais) para o front Angular. |
| [10 — Especificação de API](docs/10-especificacao-api.md) | Endpoints REST e eventos WebSocket dos módulos novos. |
| [11 — Questionário de Avaliação Inicial](docs/11-questionario-avaliacao-inicial.md) | Conteúdo do onboarding; deriva linha de base e nível inicial. |
| [12 — Glossário](docs/12-glossario.md) | Termos do projeto. |
| [13 — Decisões de Arquitetura (ADR)](docs/13-decisoes-arquitetura-adr.md) | Decisões tomadas, contexto e consequências. |
| [14 — Configuração e Ambiente](docs/14-configuracao-e-ambiente.md) | Variáveis de ambiente (template + novas) e config de runtime. |
| [15 — Estratégia de Testes e QA](docs/15-estrategia-de-testes.md) | Pirâmide de testes + testes específicos de qualidade da IA. |

## Convenções

- Estimativas de esforço em **homem-dia** (`Xd` = X dias de trabalho de 8h). Os documentos
  **não** prescrevem quantidade de pessoas nem cronograma em calendário — staffing e
  agenda são decisão de quem conduz o projeto.
- Documentos focam em **tarefas e objetivos**.
