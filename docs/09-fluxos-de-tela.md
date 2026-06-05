# 09 — Fluxos de Tela e Navegação (wireframes textuais)

Telas do Evolva e como o usuário navega entre elas. Wireframes **textuais** (sem design
visual) para orientar o front Angular. Reaproveita páginas do template (`auth`, `home`,
`user/perfil`, `settings`) e adiciona as telas de domínio.

## 9.1 Mapa de navegação

```
[Splash/Login] ─► (novo usuário) ─► [Onboarding] ─► [Plano gerado] ─┐
       │                                                            │
       └──────────────────► [Dashboard / Home] ◄────────────────────┘
                                  │
        ┌─────────────┬───────────┼───────────────┬──────────────┐
        ▼             ▼           ▼               ▼              ▼
   [Sessão/Chat] [Feedback]  [Missão real]   [Diário]      [Progresso]
        │             │
        └──► (encerra) ─► [Feedback] ─► [Dashboard]
   [Perfil/Config] (template)        [Segurança/Ajuda] (acessível de qualquer lugar)
```

## 9.2 Telas

### T1 — Login / Cadastro *(template `auth`)*
- Já pronto: login, registro, esqueci/redefinir senha, Google OAuth.
- **Adição:** após 1º login, redirecionar para Onboarding se não houver `Goal` ativa.

### T2 — Onboarding *(novo)* — fluxo em passos
1. **Boas-vindas + disclaimer** ("ferramenta de desenvolvimento pessoal, não substitui
   terapia"; aceite). 
2. **Escolha da meta/habilidade** (no MVP: "Iniciar conversas"; campo de motivação livre).
3. **Avaliação inicial** (questionário do doc [11](11-questionario-avaliacao-inicial.md);
   escalas 0–10).
4. **Gerando seu plano…** (estado de loading; job de IA do doc [07](07-design-de-prompts-ia.md) §7.8).
5. **Plano revelado** (trilha de níveis/cenários; CTA "Começar primeiro treino").

### T3 — Dashboard / Home *(estende template `home`)*
- **Próximo treino** (cenário sugerido + CTA).
- **Trilha** (lista de `PlanItem` com status: feito/ativo/bloqueado).
- **Resumo de progresso** (streak, sessões, nível atual).
- **Saldo de créditos** (do template) — quanto resta de uso de IA.
- Atalhos: Diário, Progresso, Perfil.

### T4 — Sessão / Chat de role-play *(novo, central)*
- Cabeçalho: cenário ("Você está numa fila…"), objetivo do usuário, nível.
- **Área de chat** com streaming das falas da IA (WebSocket).
- Campo de envio (texto no MVP; microfone no pós-MVP de voz).
- Botão **Encerrar** (a qualquer momento — princípio de baixo risco).
- Banner de segurança discreto + acesso rápido a [Segurança/Ajuda].

### T5 — Feedback pós-sessão *(novo)*
- **Reforço positivo** em destaque (algo concreto que fez bem).
- **1–2 ajustes** acionáveis com exemplo.
- **Próximo passo**: repetir / avançar / missão no mundo real.
- Comportamentos-alvo do nível (presente/parcial/ausente) de forma visual e gentil.
- CTAs: "Treinar de novo", "Aceitar missão real", "Voltar ao painel".

### T6 — Missão no mundo real *(novo)*
- Descrição da missão pequena e concreta do nível (doc [06](06-habilidade-iniciar-conversas.md) §6.6).
- Botão "Marcar como feita" → leva ao Diário (T7).

### T7 — Diário / Reflexão *(novo)*
- Após missão: como foi, **ansiedade antes/depois (0–10)**, o que faria diferente.
- Lista do histórico de reflexões.

### T8 — Progresso *(novo)*
- Streak e constância (sessões por semana).
- Evolução da rubrica ao longo do tempo (comportamentos que melhoraram).
- Níveis concluídos; evolução da autopercepção de ansiedade.

### T9 — Perfil / Configurações *(template `user`/`settings`)*
- Já pronto: editar perfil, papéis (admin).
- **Adição (LGPD, doc 05):** exportar meus dados, **apagar conta/conversas**, gerenciar
  consentimento.

### T10 — Segurança / Ajuda *(novo, sempre acessível)*
- Reforço de que não é terapia; **canais de apoio profissional**; como funciona a IA e a
  privacidade dos dados.

## 9.3 Estados e vazios (empty states)
- **Sem meta:** CTA para Onboarding.
- **Plano recém-criado:** destacar o primeiro `PlanItem`.
- **Sem créditos:** explicar o limite diário de IA e quando renova.
- **Erro de IA/conexão na sessão:** permitir retomar sem perder a transcrição.

## 9.4 Acessibilidade e tom
- Linguagem **encorajadora e sem julgamento** em toda a UI (coerente com a metodologia).
- Sessões curtas; nada que pressione o usuário a continuar quando ansioso.
- Mobile-first (template já tem PWA/Capacitor + bottom-nav).
