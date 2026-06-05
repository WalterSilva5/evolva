# 11 — Questionário de Avaliação Inicial

Conteúdo do questionário de onboarding (tela T2 do doc [09](09-fluxos-de-tela.md)). Define a
**linha de base** do usuário e o **nível inicial** do plano. Alimenta a entidade `Assessment`
(doc [08](08-modelo-de-dados.md)) e o gerador de plano (doc [07](07-design-de-prompts-ia.md) §7.8).

> Conteúdo a ser **revisado por profissional** antes do lançamento (E6). Escalas curtas e
> linguagem acolhedora; nada de tom clínico ou diagnóstico.

## 11.1 Princípios
- **Curto** (≤ 2–3 minutos) para não desmotivar.
- **Sem diagnóstico** — mede conforto/autopercepção, não patologia.
- Respostas guardadas em `Assessment.answers` (JSON); derivações em campos próprios.

## 11.2 Bloco A — Meta e motivação
1. **Qual comportamento você quer desenvolver?** (no MVP, fixo: "Iniciar conversas").
2. **Por que isso é importante para você agora?** (texto livre → `Goal.motivation`).
3. **Onde isso mais te trava?** (múltipla escolha: trabalho, eventos sociais, desconhecidos
   no dia a dia, grupos, online…).

## 11.3 Bloco B — Linha de base de conforto (escalas 0–10)
Para cada situação, "Quão à vontade você se sente?" (0 = nada, 10 = totalmente):
| Item | Situação | Mapeia p/ |
|------|----------|-----------|
| B1 | Trocar uma frase com um atendente/caixa | Nível 1 |
| B2 | Comentar algo com alguém numa fila/elevador | Nível 2 |
| B3 | Puxar conversa de alguns minutos com um colega | Nível 3 |
| B4 | Iniciar conversa com um desconhecido num evento | Nível 4 |
| B5 | Manter conversa com alguém reservado / entrar num grupo | Nível 5 |

## 11.4 Bloco C — Ansiedade e padrões
1. **Antes de uma situação social, o quanto costuma sentir ansiedade?** (0–10) →
   `baselineAnxiety`.
2. **O que costuma acontecer?** (múltipla: evito, fico calado, falo pouco e saio rápido,
   travo no começo…).
3. **Frequência com que essas situações aparecem na sua semana** (raramente / às vezes /
   muitas vezes).

## 11.5 Bloco D — Preferências de treino
1. **Quanto tempo por sessão?** (5 / 10 / 15 min) — influencia tamanho dos cenários.
2. **Prefere começar fácil ou já com um desafio?** — ajusta o `startingLevel`.

## 11.6 Derivações (como o resultado vira plano)
- **`startingLevel`** = maior nível cujo conforto (Bloco B) ainda é baixo/médio
  (ex.: primeiro item com nota ≤ 4), ajustado pela preferência D2. Evita começar fácil
  demais para quem já tem conforto inicial.
- **`baselineAnxiety`** = C1 (referência para medir evolução depois).
- **Sinais de atenção:** ansiedade muito alta (ex.: C1 ≥ limiar) + padrões de evitação
  intensos → exibir mensagem de **cuidado/encaminhamento** (não é terapia) e começar em
  nível mais baixo, sem framing de fracasso (ver guardrails, doc 07 §7.6).

## 11.7 Reavaliação periódica
- Repetir os Blocos B e C a cada N sessões (ou semanalmente) para medir **transferência** e
  alimentar o painel de progresso (doc [09](09-fluxos-de-tela.md) T8).
