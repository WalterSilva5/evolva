# 05 — MVP e Roadmap

## 5.1 Objetivo do MVP

Validar a hipótese central do produto:

> **Um coach por IA que faz o usuário *praticar* comportamentos em role-play e recebe
> feedback estruturado produz mais progresso percebido do que apenas consumir conteúdo.**

Para validar isso, o MVP precisa entregar o **loop completo** (treinar → feedback →
aplicar no real → refletir → adaptar) para **uma** habilidade bem feita, em vez de várias
habilidades superficiais.

## 5.2 Dentro do MVP

- Cadastro/login e perfil.
- Onboarding: escolha de meta + avaliação inicial.
- **Uma** habilidade-alvo completa ("Iniciar conversas"), com níveis e cenários.
- Geração de plano/trilha personalizada via IA.
- Sessão de role-play **por texto** (interlocutor IA).
- Feedback estruturado pós-sessão.
- Missão no mundo real + diário de reflexão.
- Painel de progresso básico (sessões, níveis, streak).
- Adaptação do plano por desempenho/autorrelato.
- Guardrails de segurança + LGPD básico + disclaimers.

## 5.3 Fora do MVP (deliberadamente adiado)

| Item | Por que adiar |
|------|---------------|
| Role-play por **voz** | Texto já valida a hipótese; voz agrega custo/UX sem ser pré-requisito. Prioridade pós-MVP (stack já existe). |
| Catálogo de várias habilidades | Profundidade > amplitude para validar o loop. |
| Nudges/lembretes (push/e-mail) | Importante para retenção, mas não para validar a mecânica. |
| Gamificação avançada | Streak básico basta no início. |
| Mentor humano / social | Fora da hipótese central. |
| App mobile nativo | Web responsiva primeiro. |

## 5.4 Riscos

| Risco | Impacto | Mitigação |
|-------|---------|-----------|
| **Qualidade do role-play da IA** (pouco realista ou genérico) | Alto — é o core | Cenários bem estruturados, prompts versionados, testes de qualidade de conversa com usuários reais cedo. |
| **Feedback desmotivador** (corretivo demais) | Alto | Padrão de feedback dosado (reforço + 1–2 ajustes); revisão com profissional. |
| **Conteúdo sensível / sinais de crise** | Crítico (segurança do usuário) | Guardrails + mensagem de encaminhamento; disclaimers de "não é terapia". |
| **Custo de IA por sessão** | Médio | Prompt caching + **sistema de créditos do template** (débito por chamada, crédito diário gratuito) + monitoramento de tokens. |
| **Privacidade de dados sensíveis (LGPD)** | Alto (legal) | Minimização, consentimento, exportar/apagar, revisão jurídica. |
| **Adesão/retenção baixa** | Médio | Sessões curtas (5–10 min), progresso visível; nudges no pós-MVP. |
| **Eficácia comportamental real não comprovada** | Médio | Escalas de autopercepção antes/depois; coletar evidência desde o MVP. |

## 5.5 Considerações éticas e de segurança

- **Posicionamento:** ferramenta de **desenvolvimento pessoal**, explicitamente **não** um
  substituto de terapia, diagnóstico ou tratamento. Disclaimer visível no onboarding.
- **Encaminhamento:** ao detectar sinais de sofrimento clínico/crise, o app deve
  interromper o tom de "treino" e oferecer **canais de ajuda profissional** (incluir
  contatos de apoio apropriados ao público/região).
- **Revisão profissional:** o conteúdo comportamental (níveis, cenários, lógica de
  feedback) deve ser revisado por profissional qualificado antes do lançamento.
- **Transparência de IA:** o usuário sabe que conversa com uma IA e que o conteúdo é
  processado por um provedor de LLM.

## 5.6 Métricas de sucesso do MVP

- **Ativação:** % de usuários que concluem o onboarding e fazem ≥1 sessão.
- **Engajamento no loop:** % que completam treino → feedback → reflexão.
- **Constância:** sessões por usuário por semana; retenção em 1/2/4 semanas.
- **Progresso percebido:** variação nas escalas de autopercepção (ex.: ansiedade
  antes/depois) ao longo do uso.
- **Qualidade percebida:** avaliação do realismo do role-play e da utilidade do feedback.

## 5.7 Decisões tomadas

- **Template:** `fullstack-nestjs-angular` (NestJS 8 + Prisma/MySQL + Bull/Redis + Angular 20).
- **Front-end:** **Angular 20** (front principal do template). React (`front-react/`) fica
  como alternativa, mas o plano assume Angular.
- **Controle de custo de IA:** reaproveitar o **sistema de créditos** do template.

## 5.8 Questões abertas

1. **Provedor/modelo de LLM e orçamento de custo por sessão** — confirmar limites aceitáveis
   e a política de créditos (quanto cada sessão/feedback debita; crédito diário gratuito).
2. **Habilidade do MVP** — confirmado "Iniciar conversas" como primeira? Ou outra (ex.:
   assertividade)?
3. **Voz no MVP ou pós-MVP?** — assumido **pós-MVP**; confirmar.
4. **Revisão de conteúdo por profissional** — quem revisa? Há um profissional disponível?
5. **Público/região e idioma** — só PT-BR no MVP? Isso afeta canais de encaminhamento e LGPD.
6. **Monetização** (futuro) — não impacta o MVP, mas pode influenciar a política de créditos.

> Estas questões devem ser resolvidas antes ou durante o E0. As respostas podem ajustar o
> escopo descrito em [04 — Plano de Implementação](04-plano-de-implementacao.md).
