# 02 — Metodologia Comportamental

Este documento define **como a mudança de comportamento acontece** no Evolva e como o
coach por IA é desenhado para produzi-la. É a fundação que orienta o produto: as
funcionalidades existem para servir a este modelo, não o contrário.

## 2.1 Princípios que embasam o produto

O Evolva combina práticas consolidadas de mudança comportamental. Não adota uma única
"escola"; usa o que é operacionalizável em software:

1. **Exposição gradual / dessensibilização.** Encarar o comportamento temido em doses
   crescentes reduz a ansiedade ao longo do tempo. → vira a **trilha de cenários de
   dificuldade progressiva**.
2. **Prática deliberada com feedback.** Habilidade se desenvolve com repetição focada +
   feedback específico, não com exposição passiva. → vira o **role-play + feedback
   estruturado**.
3. **Micro-passos (Tiny Habits / metas mínimas).** Reduzir o esforço inicial aumenta a
   adesão. → cada sessão é **curta (5–10 min)** e cada missão real é **pequena e concreta**.
4. **Reestruturação cognitiva (base CBT).** Identificar e questionar pensamentos
   automáticos ("vou travar", "vão me achar chato"). → entra no **feedback** e na
   **reflexão pós-missão**.
5. **Ciclo treinar → aplicar → refletir → ajustar.** Transferência para o mundo real é o
   objetivo; o app não é um fim em si. → vira o **loop de adaptação do plano**.

> Estes princípios orientam o design. O conteúdo clínico específico deve ser revisado por
> um profissional antes do lançamento (ver questões abertas em [05](05-mvp-e-roadmap.md)).

## 2.2 O modelo de mudança no Evolva

```
Meta comportamental
      │
      ▼
Avaliação inicial ──► define linha de base e gatilhos
      │
      ▼
Plano / trilha  ◄──────────────┐
 (cenários por dificuldade)     │ adapta
      │                         │
      ▼                         │
Sessão de role-play ──► Feedback │
      │                         │
      ▼                         │
Missão no mundo real            │
      │                         │
      ▼                         │
Reflexão (autorrelato) ─────────┘
```

A **adaptação** é o que torna o app um "coach" e não um curso: o próximo cenário depende
de como foi o anterior (no treino e na vida real).

## 2.3 Anatomia de uma habilidade-alvo

Cada habilidade comportamental no catálogo é descrita de forma estruturada para que a IA
possa gerar cenários e avaliar desempenho de modo consistente:

- **Nome** (ex.: "Iniciar conversas").
- **Descrição** e por que importa.
- **Níveis** (1 a N), do mais fácil ao mais desafiador.
- **Cenários** por nível (ex.: nível 1 = cumprimentar e fazer uma pergunta simples).
- **Comportamentos-alvo observáveis** (o que conta como "fez bem"): ex. fez pergunta
  aberta, manteve o turno de fala, demonstrou escuta.
- **Armadilhas comuns** (o que o feedback deve observar): respostas monossilábicas,
  encerrar cedo, falar só de si.

Essa estrutura vira a base do **modelo de dados** (doc [03](03-arquitetura-tecnica.md)) e
dos **prompts** do coach.

## 2.4 Como o coach por IA opera

O coach é orquestrado em torno de um LLM com três papéis distintos numa sessão:

1. **Interlocutor (role-play).** A IA encarna o personagem do cenário (o desconhecido na
   fila, o colega na reunião, a plateia) e reage às falas do usuário de forma realista e
   calibrada ao nível de dificuldade.
2. **Observador.** Durante/ao fim da sessão, avalia o desempenho contra os
   **comportamentos-alvo observáveis** da habilidade.
3. **Coach (feedback).** Devolve feedback estruturado: o que foi bem, 1–2 pontos a
   melhorar (priorizados, não uma lista esmagadora), e a sugestão de próximo passo.

### Estrutura do feedback (padrão)
- **Reforço positivo** concreto (algo específico que o usuário fez bem).
- **1–2 ajustes** acionáveis, com um exemplo de como ficaria.
- **Próximo passo** sugerido (repetir, subir de nível, ou missão real).

> Princípio: feedback **encorajador, específico e dosado**. Excesso de correção desmotiva e
> contraria o objetivo de reduzir ansiedade.

### Geração e adaptação do plano
A IA gera a trilha inicial a partir da meta + avaliação, e a reordena/ajusta conforme:
- desempenho nas sessões (avaliação do observador);
- autorrelato das missões reais (reflexão);
- sinais explícitos do usuário ("muito difícil", "fácil demais").

## 2.5 Medição de progresso

Sinais que o app acompanha para mostrar evolução e alimentar a adaptação:

- **Constância:** sessões por semana, sequência (streak).
- **Avanço na trilha:** níveis concluídos por habilidade.
- **Desempenho:** evolução das avaliações do observador ao longo do tempo.
- **Autopercepção:** escalas curtas de autorrelato (ex.: nível de ansiedade antes/depois,
  0–10) capturadas no onboarding e periodicamente.
- **Transferência real:** missões aplicadas no mundo real + como o usuário avaliou.

## 2.6 Limites e segurança (resumo)

- O Evolva **não diagnostica nem trata** transtornos. Casos que sugiram sofrimento
  clínico (ansiedade severa, sinais de crise) devem acionar mensagem de **encaminhamento a
  ajuda profissional** e canais de apoio.
- Detalhes de tratamento de risco, moderação e disclaimers estão em
  [05 — MVP e Roadmap](05-mvp-e-roadmap.md).
