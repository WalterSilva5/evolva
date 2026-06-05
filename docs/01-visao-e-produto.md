# 01 — Visão e Produto

## 1.1 O problema

Muitas pessoas querem mudar comportamentos (ser mais extrovertido, assertivo, organizado,
falar em público, lidar com conflitos) mas esbarram em três obstáculos:

1. **Falta de prática segura.** Treinar na vida real é arriscado e gera ansiedade; não há
   ambiente de baixo risco para ensaiar.
2. **Falta de feedback.** Quando praticam, raramente recebem feedback estruturado sobre o
   que melhorar.
3. **Falta de progressão e constância.** Sem um plano que se adapte ao ritmo da pessoa, a
   motivação cai e a mudança não se sustenta.

Terapia e coaching humano resolvem isso, mas são caros, têm baixa frequência (semanal) e
nem sempre acessíveis.

## 1.2 A proposta

O **Evolva** é um coach comportamental com IA disponível a qualquer hora. Ele combina:

- **Avaliação inicial** do comportamento-alvo e do ponto de partida do usuário.
- **Role-play conversacional** (texto e voz): o usuário pratica situações reais com a IA
  fazendo o papel do interlocutor.
- **Feedback personalizado** após cada treino, apontando acertos e próximos passos.
- **Plano adaptativo**: a dificuldade e os cenários evoluem conforme o desempenho e o
  autorrelato do usuário.
- **Acompanhamento de progresso** e nudges para manter a constância.

## 1.3 Proposta de valor

| Para quem | Dor | Como o Evolva resolve |
|-----------|-----|------------------------|
| Pessoa que quer mudar um comportamento | Não tem onde praticar com segurança | Role-play ilimitado e sem julgamento |
| | Não sabe o que está errando | Feedback estruturado e imediato |
| | Perde a motivação | Plano adaptativo + progresso visível |

**Diferencial central do MVP:** o **coach por IA com role-play**, não apenas conteúdo ou
checklist de hábitos. O usuário *pratica*, não só *aprende*.

## 1.4 Público-alvo

- Adultos que querem desenvolver habilidades socioemocionais e comportamentais.
- Foco inicial em **habilidades sociais / comunicação** (timidez, assertividade,
  networking, falar em público), por serem as mais demandadas e mais bem servidas por
  role-play conversacional.

> **Limite ético importante:** o Evolva é uma ferramenta de **desenvolvimento pessoal**,
> não um substituto de terapia ou tratamento de saúde mental. Ver tratamento de riscos no
> doc [05](05-mvp-e-roadmap.md).

## 1.5 Personas

### Persona A — "Tímido que quer se soltar" (foco do MVP)
- **Bruno, 26, analista.** Evita puxar conversa, fica calado em reuniões, sente ansiedade
  antes de eventos sociais.
- **Meta:** iniciar e manter conversas com mais naturalidade.
- **Uso:** treina cenários curtos (5–10 min) antes de situações reais; relata como foi
  depois.

### Persona B — "Quer ser mais assertivo"
- **Carla, 34, líder de equipe.** Tem dificuldade de dar feedback difícil e dizer "não".
- **Meta:** comunicar limites e discordâncias sem culpa nem agressividade.
- **Uso:** ensaia conversas específicas que vai ter no trabalho.

### Persona C — "Vai falar em público"
- **Diego, 41.** Precisa apresentar e trava.
- **Meta:** reduzir ansiedade e estruturar a fala.
- **Uso:** pratica abertura, perguntas difíceis da plateia e improviso.

## 1.6 Jornada do usuário (visão macro)

1. **Onboarding** → escolhe a meta comportamental + avaliação inicial.
2. **Plano gerado** → trilha de cenários de dificuldade crescente.
3. **Sessão de treino** → role-play com a IA (texto/voz) sobre um cenário.
4. **Feedback** → pontos fortes, pontos a melhorar, sugestão de próximo passo.
5. **Missão no mundo real** (opcional) → aplicar o que treinou na vida real.
6. **Reflexão** → registrar como foi a experiência real.
7. **Adaptação** → o plano ajusta os próximos cenários conforme progresso/autorrelato.
8. **Progresso** → painel mostra evolução, constância e conquistas.

## 1.7 Funcionalidades (catálogo)

Marcadas com **[MVP]** as que entram na primeira versão (detalhe em [05](05-mvp-e-roadmap.md)).

- **[MVP]** Cadastro/login e perfil do usuário.
- **[MVP]** Onboarding com escolha de meta comportamental + questionário de avaliação.
- **[MVP]** Geração de plano/trilha personalizada via IA.
- **[MVP]** Sessão de role-play por **texto** com a IA (coach + interlocutor).
- **[MVP]** Feedback estruturado pós-sessão gerado por IA.
- **[MVP]** Painel de progresso básico (sessões feitas, metas, sequência/streak).
- **[MVP]** Registro/diário de reflexão pós-missão.
- Role-play por **voz** (STT + TTS) — pós-MVP imediato (stack de voz já existe no ambiente;
  o template já vem com Capacitor/PWA para empacotar como app).
- Biblioteca de cenários prontos por habilidade.
- Lembretes/nudges (push, e-mail) e agendamento de treinos.
- Conquistas/gamificação avançada.
- Compartilhamento de progresso / acompanhamento por mentor humano.
- Exportação de relatório de evolução.
