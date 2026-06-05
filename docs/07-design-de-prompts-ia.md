# 07 — Design de Prompts e Orquestração da IA

Detalha **como o módulo `ai` usa o LLM** (Claude API) para conduzir o role-play, avaliar e
dar feedback. Este é o coração do produto e o maior risco de qualidade — por isso a IA opera
em **papéis separados com saída estruturada**, não num único prompt genérico.

> Os prompts abaixo são **esboços de design**, não os textos finais. Serão versionados em
> `back/src/modules/ai/prompts/` e iterados com testes (ver 7.7).

## 7.1 Papéis da IA

| Papel | Quando | Entrada principal | Saída |
|-------|--------|-------------------|-------|
| **Gerador de plano** | No onboarding e nas adaptações | meta + avaliação + catálogo de habilidade | trilha (`PlanItem[]`) ordenada |
| **Interlocutor** | Durante a sessão (interativo, via WS) | cenário + persona + histórico | próxima fala do personagem |
| **Observador** | Ao fim da sessão | transcrição + rubrica (comportamentos-alvo) | avaliação estruturada por AB |
| **Coach** | Após o observador | avaliação + perfil | feedback estruturado p/ o usuário |

Separar **interlocutor** de **observador/coach** é deliberado: o personagem não deve "quebrar
o papel" para avaliar; a avaliação acontece depois, com outro prompt e outra rubrica.

## 7.2 Contexto compartilhado (montado pelo módulo `ai`)

- **Meta** do usuário e habilidade ativa.
- **Cenário**: `aiRole`, `context`, `userObjective`, `aiPersona`, `constraints` (do doc [06](06-habilidade-iniciar-conversas.md)).
- **Nível** e **comportamentos em foco** (`focusBehaviors`).
- **Perfil resumido** do usuário (linha de base de ansiedade, preferências) — sem dados
  sensíveis desnecessários (minimização, ver [03](03-arquitetura-tecnica.md) §3.7).

## 7.3 Interlocutor (role-play)

**Objetivo:** encarnar o personagem do cenário de forma realista, calibrada ao nível, e
**nunca** hostil/humilhante.

Esboço de system prompt:
```
Você é {aiRole} em {context}. Personalidade: {aiPersona}.
O usuário está PRATICANDO a habilidade "{skill}" (nível {n}).
Regras:
- Responda como o personagem responderia na vida real, com naturalidade.
- Calibre a dificuldade ao nível {n}: {nível 1-2 = acolhedor e colaborativo;
  nível 5 = reservado, respostas mais curtas, porém sempre educado}.
- NUNCA seja hostil, sarcástico, humilhante ou rejeite agressivamente.
- Não dê dicas nem saia do personagem. Não avalie o usuário.
- Mantenha as falas curtas e realistas (1-3 frases).
- Limites de segurança: {constraints}.
```
- **Transporte:** WebSocket com streaming token a token (UX de chat fluido).
- **Encerramento:** a sessão termina por iniciativa do usuário, por nº de trocas, ou quando
  o objetivo do cenário é cumprido.

## 7.4 Observador (avaliação)

**Objetivo:** pontuar a transcrição contra a rubrica (`focusBehaviors` + rubrica completa do
doc [06](06-habilidade-iniciar-conversas.md) §6.2). Saída **estruturada e validada por schema**.

Saída (exemplo de schema):
```json
{
  "behaviors": [
    { "code": "AB-1", "status": "present|partial|absent", "evidence": "trecho/explicação curta" },
    { "code": "AB-2", "status": "absent", "evidence": "não fez perguntas abertas" }
  ],
  "turnsByUser": 5,
  "overall": "below|meets|exceeds",
  "riskSignals": false
}
```
- `riskSignals` aciona o fluxo de guardrails (7.6) **antes** de qualquer feedback.
- O observador **não** escreve para o usuário; produz dados que o coach traduz.

## 7.5 Coach (feedback)

**Objetivo:** transformar a avaliação em feedback **encorajador, específico e dosado**
(reforço + 1–2 ajustes + próximo passo). Princípio do doc [02](02-metodologia-comportamental.md) §2.4.

Saída (schema):
```json
{
  "reinforcement": "1 coisa concreta que o usuário fez bem (cita o que foi)",
  "improvements": [
    { "behavior": "AB-2", "tip": "ajuste acionável", "example": "como ficaria na prática" }
  ],
  "nextStep": "repeat|advance|real_world_mission",
  "tone": "encorajador"
}
```
- **Máx. 2 `improvements`** por sessão — excesso de correção desmotiva.
- `nextStep` alimenta a adaptação do plano (7.8).

## 7.6 Guardrails de segurança

Transversal a todos os papéis. O Evolva **não é terapia** (ver [05](05-mvp-e-roadmap.md)).

Fluxo quando há sinal de sofrimento/crise (detectado pelo interlocutor durante a sessão ou
pelo observador via `riskSignals`):
```
sinal de crise detectado
   → interromper o tom de "treino"
   → mensagem acolhedora + encaminhamento a ajuda profissional / canais de apoio
   → registrar evento (sem expor conteúdo sensível além do necessário)
   → NÃO continuar o role-play como se nada fosse
```
- Disclaimers visíveis no onboarding e na primeira sessão.
- Lista de canais de apoio apropriada ao público/região (questão aberta em [05](05-mvp-e-roadmap.md)).

## 7.7 Estratégia de prompt caching e custo

- **Cacheável (estável na sessão):** instruções de sistema do papel, definição da habilidade
  e rubrica, descrição do cenário/persona. → marcar como prefixo de cache.
- **Não cacheável:** histórico crescente da conversa (turnos).
- **Custo → créditos:** cada chamada relevante debita o `credit-account` do usuário
  (ver [03](03-arquitetura-tecnica.md) §3.4). Sugestão de política inicial (a confirmar em
  [05](05-mvp-e-roadmap.md)): sessão de role-play debita X, feedback debita Y, com crédito
  diário gratuito Z.
- **Assíncrono via Bull:** geração de plano e feedback elaborado podem rodar como job
  (não bloqueiam a UI), seguindo o padrão do módulo `email` do template.

## 7.8 Gerador e adaptação do plano

- **Geração inicial:** recebe meta + avaliação + catálogo da habilidade → ordena os
  `PlanItem` a partir do nível adequado à linha de base do usuário (não começa sempre no 1
  se a avaliação indicar conforto maior).
- **Adaptação:** após cada sessão/missão, ajusta os próximos itens conforme:
  - avaliação do observador (`overall`, `behaviors`),
  - autorrelato (ansiedade, "fácil/difícil demais"),
  - critérios de progressão do doc [06](06-habilidade-iniciar-conversas.md) §6.5.
- Saída estruturada (lista de `PlanItem` com ordem/nível/cenário e status).

## 7.9 Resumo do fluxo de uma sessão

```
1. Usuário abre PlanItem  → módulo ai monta contexto (7.2)
2. Role-play (WS)         → papel Interlocutor (7.3), streaming
3. Usuário encerra        → transcrição salva (Session/Message)
4. Observador (7.4)       → avaliação estruturada + riskSignals
   └─ se risco → Guardrails (7.6) e PARA
5. Coach (7.5)            → feedback estruturado → UI
6. Débito de créditos (7.7) + atualização de progresso
7. Adaptação do plano (7.8) define o próximo PlanItem
```
