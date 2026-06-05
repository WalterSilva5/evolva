# 06 — Habilidade do MVP: "Iniciar conversas"

Especificação completa da **primeira habilidade-alvo** do Evolva. Serve a três propósitos:
(1) seed do catálogo (`Skill` / `SkillLevel` / `Scenario`), (2) contexto que a IA recebe
para conduzir o role-play e avaliar, (3) base do feedback. É o conteúdo que destrava E1 e E3
do [plano](04-plano-de-implementacao.md).

> **Status do conteúdo:** rascunho técnico. Deve passar por **revisão de profissional**
> (psicologia/coaching) antes do lançamento — ver E6 e questões abertas em [05](05-mvp-e-roadmap.md).

## 6.1 Visão geral

- **Nome:** Iniciar conversas
- **Para quem:** pessoas tímidas/introvertidas que querem puxar e manter conversas com mais
  naturalidade (Persona A).
- **Por que importa:** iniciar interações é o gargalo mais comum da timidez social; pequenas
  vitórias aqui geram confiança que transfere para outras situações.
- **Abordagem:** exposição gradual — começa em contextos de baixíssimo risco (interações
  funcionais e breves) e avança até conversas espontâneas e de manutenção mais longa.

## 6.2 Comportamentos-alvo observáveis (rubrica)

O que conta como "fez bem". É a **rubrica do observador** (IA) e a base do feedback.
Cada um é avaliado como *presente / parcial / ausente*.

| Código | Comportamento | Descrição |
|--------|---------------|-----------|
| AB-1 | **Iniciou** | Tomou a iniciativa de abrir a interação (cumprimento + abertura). |
| AB-2 | **Pergunta aberta** | Fez ao menos uma pergunta que não se responde com sim/não. |
| AB-3 | **Escuta ativa** | Reagiu ao que o outro disse (follow-up, comentário ligado à resposta). |
| AB-4 | **Manteve o turno** | Sustentou a conversa por N trocas sem encerrar prematuramente. |
| AB-5 | **Equilíbrio** | Não monopolizou nem ficou só respondendo; trocou foco eu↔outro. |
| AB-6 | **Encerramento cordial** | Fechou a interação de forma natural e positiva. |

## 6.3 Armadilhas comuns (o que o feedback observa)

- Respostas monossilábicas / só perguntas fechadas (fere AB-2).
- Encerrar antes da hora por ansiedade (fere AB-4).
- Falar só de si ou só interrogar o outro (fere AB-5).
- Pular o cumprimento e ir direto ao assunto de forma abrupta (fere AB-1).
- Ignorar o que o outro respondeu e mudar de assunto (fere AB-3).

## 6.4 Níveis e cenários

Cinco níveis de dificuldade crescente. Cada cenário descreve **o papel que a IA encarna**, o
**contexto**, o **objetivo do usuário** e os **comportamentos-alvo em foco** naquele nível.

### Nível 1 — Interação funcional breve *(baixíssimo risco)*
Foco: AB-1. Objetivo: só iniciar, sem pressão de manter.
- **1a — Balcão de cafeteria.** IA = atendente. Usuário pede algo e troca uma frase além do
  pedido. *Foco: AB-1.*
- **1b — Pergunta de direção.** IA = transeunte. Usuário pede uma informação simples. *Foco: AB-1, AB-6.*

### Nível 2 — Small talk situacional *(risco baixo)*
Foco: AB-1, AB-2. Objetivo: abrir + uma pergunta aberta.
- **2a — Fila/elevador.** IA = pessoa ao lado. Comentário sobre o contexto + pergunta. *Foco: AB-1, AB-2.*
- **2b — Pet/clima/ambiente.** IA = pessoa no parque. Usar o ambiente como gancho. *Foco: AB-2, AB-3.*

### Nível 3 — Manter a conversa *(risco médio)*
Foco: AB-3, AB-4. Objetivo: sustentar 4–6 trocas.
- **3a — Colega novo no café da empresa.** IA = colega cordial. *Foco: AB-3, AB-4, AB-5.*
- **3b — Vizinho no corredor.** IA = vizinho simpático e um pouco tímido também. *Foco: AB-4.*

### Nível 4 — Contexto social mais aberto *(risco médio-alto)*
Foco: AB-2 a AB-5. Objetivo: iniciar com desconhecido em evento.
- **4a — Evento/meetup.** IA = participante desconhecido. *Foco: AB-1..AB-5.*
- **4b — Amigo de amigo numa festa.** IA = pessoa receptiva. *Foco: AB-4, AB-5.*

### Nível 5 — Espontâneo e com fricção leve *(mais desafiador)*
Foco: todos, incl. lidar com respostas curtas do outro. Objetivo: conduzir mesmo sem muita
ajuda do interlocutor.
- **5a — Interlocutor reservado.** IA = pessoa educada porém pouco expansiva (responde
  curto). Usuário precisa puxar. *Foco: AB-2, AB-3, AB-4.*
- **5b — Grupo pequeno.** IA = 2 pessoas conversando; usuário se insere. *Foco: AB-1, AB-5, AB-6.*

> A IA **nunca** simula hostilidade, humilhação ou rejeição agressiva — o objetivo é reduzir
> ansiedade, não reforçá-la. O nível 5 traz apenas *fricção leve* (respostas curtas), não
> conflito.

## 6.5 Critérios de progressão

- **Avançar de nível:** os comportamentos-alvo em foco do nível aparecem como *presente* em
  ≥2 sessões, **ou** o usuário cumpre a missão real do nível e relata sucesso.
- **Repetir nível:** comportamento-alvo em foco *ausente* + autorrelato de dificuldade.
- **Recuar:** autorrelato de ansiedade alta (escala ≥ limiar) → oferecer cenário um nível
  abaixo, sem framing de "fracasso".

## 6.6 Missões no mundo real (por nível)

Pequenas, concretas e de baixo risco — aplicam o treino na vida real.
- **N1:** dizer uma frase a mais ao pedir um café / no caixa.
- **N2:** fazer um comentário + pergunta a alguém numa fila ou elevador.
- **N3:** puxar uma conversa de 2–3 minutos com um colega.
- **N4:** num evento/encontro, iniciar conversa com uma pessoa nova.
- **N5:** manter uma conversa com alguém reservado, ou entrar num grupo.

Após cada missão → **reflexão** no diário (como foi, nível de ansiedade antes/depois, o que
faria diferente).

## 6.7 Mapeamento para o modelo de dados

```
Skill "Iniciar conversas"
 ├─ targetBehaviors: [AB-1 .. AB-6]   (rubrica)
 ├─ SkillLevel 1 ── Scenario 1a, 1b ── focusBehaviors:[AB-1,(AB-6)] ── mission:N1
 ├─ SkillLevel 2 ── Scenario 2a, 2b ── focusBehaviors:[AB-1,AB-2,AB-3] ── mission:N2
 ├─ SkillLevel 3 ── Scenario 3a, 3b ── focusBehaviors:[AB-3,AB-4,AB-5] ── mission:N3
 ├─ SkillLevel 4 ── Scenario 4a, 4b ── focusBehaviors:[AB-1..AB-5] ── mission:N4
 └─ SkillLevel 5 ── Scenario 5a, 5b ── focusBehaviors:[AB-2,AB-3,AB-4,AB-5,AB-6] ── mission:N5
```

Cada `Scenario` carrega: `aiRole` (papel da IA), `context`, `userObjective`,
`focusBehaviors`, `aiPersona` (tom/realismo), `constraints` (limites de segurança). Esses
campos alimentam diretamente o prompt do interlocutor (ver [07](07-design-de-prompts-ia.md)).
