# 08 — Modelo de Dados (esboço Prisma)

Esboço das **novas entidades** do Evolva em estilo Prisma, para entrar em
`back/prisma/schema.prisma`. Segue as convenções do template: `Int @id autoincrement`,
`createdAt/updatedAt/deletedAt` (soft delete), nomes de tabela em `@@map("TB_...")`, **MySQL**.

> Esboço de design — o schema final é definido no setup (E0/E1). `User`, `CreditAccount` e
> `CreditTransaction` **já existem** no template; abaixo só as entidades novas + as relações
> que partem de `User`.

## 8.1 Enums

```prisma
enum GoalStatus       { ACTIVE  PAUSED  COMPLETED }
enum PlanItemStatus   { PENDING ACTIVE  COMPLETED SKIPPED }
enum SessionChannel   { TEXT    VOICE }
enum SessionStatus    { IN_PROGRESS COMPLETED ABANDONED }
enum MessageRole      { USER    AI      SYSTEM }
enum BehaviorStatus   { PRESENT PARTIAL ABSENT }
enum OverallRating    { BELOW   MEETS   EXCEEDS }
enum NextStep         { REPEAT  ADVANCE REAL_WORLD_MISSION }
```

## 8.2 Catálogo (conteúdo curado)

```prisma
model Skill {
  id          Int      @id @default(autoincrement())
  code        String   @unique @db.VarChar(50)   // ex: "iniciar-conversas"
  name        String   @db.VarChar(120)
  description String?  @db.Text
  isActive    Boolean  @default(true)
  createdAt   DateTime @default(now())
  updatedAt   DateTime? @updatedAt
  deletedAt   DateTime?
  behaviors   TargetBehavior[]
  levels      SkillLevel[]
  goals       Goal[]
  @@map("TB_SKILL")
}

model TargetBehavior {            // rubrica AB-1..AB-6 (doc 06 §6.2)
  id          Int    @id @default(autoincrement())
  skillId     Int
  code        String @db.VarChar(10)   // "AB-1"
  name        String @db.VarChar(120)
  description String? @db.Text
  skill       Skill  @relation(fields: [skillId], references: [id], onDelete: Cascade)
  @@unique([skillId, code])
  @@map("TB_TARGET_BEHAVIOR")
}

model SkillLevel {
  id          Int      @id @default(autoincrement())
  skillId     Int
  order       Int                       // 1..5
  title       String   @db.VarChar(120)
  description String?  @db.Text
  mission     String?  @db.Text         // missão no mundo real do nível
  skill       Skill    @relation(fields: [skillId], references: [id], onDelete: Cascade)
  scenarios   Scenario[]
  @@unique([skillId, order])
  @@map("TB_SKILL_LEVEL")
}

model Scenario {
  id             Int    @id @default(autoincrement())
  levelId        Int
  code           String @db.VarChar(10)  // "1a"
  aiRole         String @db.VarChar(120) // papel que a IA encarna
  context        String @db.Text
  userObjective  String @db.Text
  aiPersona      String @db.Text         // tom/realismo
  constraints    String? @db.Text        // limites de segurança
  focusBehaviors Json                    // ["AB-1","AB-2"]
  level          SkillLevel @relation(fields: [levelId], references: [id], onDelete: Cascade)
  planItems      PlanItem[]
  @@map("TB_SCENARIO")
}
```

## 8.3 Usuário, avaliação e meta

```prisma
model Assessment {                 // avaliação inicial (doc 11)
  id              Int      @id @default(autoincrement())
  userId          Int
  skillId         Int?
  answers         Json                  // respostas do questionário
  baselineAnxiety Int?                  // 0..10
  startingLevel   Int?                  // nível sugerido para o plano
  createdAt       DateTime @default(now())
  user            User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  @@map("TB_ASSESSMENT")
}

model Goal {
  id        Int        @id @default(autoincrement())
  userId    Int
  skillId   Int
  title     String     @db.VarChar(160)
  motivation String?   @db.Text
  status    GoalStatus @default(ACTIVE)
  createdAt DateTime   @default(now())
  updatedAt DateTime?  @updatedAt
  deletedAt DateTime?
  user      User       @relation(fields: [userId], references: [id], onDelete: Cascade)
  skill     Skill      @relation(fields: [skillId], references: [id])
  plan      Plan?
  @@map("TB_GOAL")
}
```

## 8.4 Plano / trilha

```prisma
model Plan {
  id        Int        @id @default(autoincrement())
  goalId    Int        @unique
  status    String     @default("ACTIVE") @db.VarChar(20)
  createdAt DateTime   @default(now())
  updatedAt DateTime?  @updatedAt
  goal      Goal       @relation(fields: [goalId], references: [id], onDelete: Cascade)
  items     PlanItem[]
  @@map("TB_PLAN")
}

model PlanItem {
  id         Int            @id @default(autoincrement())
  planId     Int
  scenarioId Int
  order      Int
  status     PlanItemStatus @default(PENDING)
  createdAt  DateTime       @default(now())
  plan       Plan           @relation(fields: [planId], references: [id], onDelete: Cascade)
  scenario   Scenario       @relation(fields: [scenarioId], references: [id])
  sessions   Session[]
  @@map("TB_PLAN_ITEM")
}
```

## 8.5 Sessão de role-play

```prisma
model Session {
  id          Int            @id @default(autoincrement())
  planItemId  Int
  userId      Int
  channel     SessionChannel @default(TEXT)
  status      SessionStatus  @default(IN_PROGRESS)
  turnsByUser Int            @default(0)
  startedAt   DateTime       @default(now())
  endedAt     DateTime?
  planItem    PlanItem       @relation(fields: [planItemId], references: [id], onDelete: Cascade)
  user        User           @relation(fields: [userId], references: [id], onDelete: Cascade)
  messages    Message[]
  feedback    Feedback?
  @@map("TB_SESSION")
}

model Message {
  id        Int         @id @default(autoincrement())
  sessionId Int
  role      MessageRole
  content   String      @db.Text
  createdAt DateTime    @default(now())
  session   Session     @relation(fields: [sessionId], references: [id], onDelete: Cascade)
  @@index([sessionId])
  @@map("TB_MESSAGE")
}
```

## 8.6 Feedback (observador + coach)

```prisma
model Feedback {
  id            Int           @id @default(autoincrement())
  sessionId     Int           @unique
  overall       OverallRating
  reinforcement String        @db.Text
  nextStep      NextStep
  riskSignals   Boolean       @default(false)
  createdAt     DateTime      @default(now())
  session       Session       @relation(fields: [sessionId], references: [id], onDelete: Cascade)
  behaviors     BehaviorAssessment[]
  improvements  FeedbackImprovement[]
  @@map("TB_FEEDBACK")
}

model BehaviorAssessment {       // saída do observador (doc 07 §7.4)
  id           Int            @id @default(autoincrement())
  feedbackId   Int
  behaviorCode String         @db.VarChar(10)
  status       BehaviorStatus
  evidence     String?        @db.Text
  feedback     Feedback       @relation(fields: [feedbackId], references: [id], onDelete: Cascade)
  @@map("TB_BEHAVIOR_ASSESSMENT")
}

model FeedbackImprovement {      // saída do coach (doc 07 §7.5) — máx. 2 por feedback
  id           Int      @id @default(autoincrement())
  feedbackId   Int
  behaviorCode String?  @db.VarChar(10)
  tip          String   @db.Text
  example      String?  @db.Text
  feedback     Feedback @relation(fields: [feedbackId], references: [id], onDelete: Cascade)
  @@map("TB_FEEDBACK_IMPROVEMENT")
}
```

## 8.7 Reflexão e progresso

```prisma
model JournalEntry {
  id            Int      @id @default(autoincrement())
  userId        Int
  planItemId    Int?
  missionDone   Boolean  @default(false)
  anxietyBefore Int?                       // 0..10
  anxietyAfter  Int?
  note          String?  @db.Text
  createdAt     DateTime @default(now())
  user          User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  @@map("TB_JOURNAL_ENTRY")
}

model ProgressSnapshot {
  id              Int      @id @default(autoincrement())
  userId          Int
  refDate         DateTime
  streak          Int      @default(0)
  sessionsCount   Int      @default(0)
  levelsCompleted Int      @default(0)
  avgAnxiety      Float?
  createdAt       DateTime @default(now())
  user            User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  @@map("TB_PROGRESS_SNAPSHOT")
}
```

## 8.8 Relações com `User` (existente) e créditos

- Adicionar em `User`: `assessments`, `goals`, `sessions`, `journalEntries`, `progress`.
- **Consumo de IA** usa `CreditAccount`/`CreditTransaction` já existentes: cada sessão/feedback
  gera uma `CreditTransaction` do tipo débito, com `description` referenciando a `Session`
  (ver [03](03-arquitetura-tecnica.md) §3.4 e [07](07-design-de-prompts-ia.md) §7.7). Não é
  necessária tabela nova para isso no MVP.

## 8.9 Diagrama de relações (resumo)

```
User 1─N Goal 1─1 Plan 1─N PlanItem ─N Session 1─N Message
User 1─N Assessment                          Session 1─1 Feedback ─N BehaviorAssessment
User 1─N JournalEntry                                          └────N FeedbackImprovement
User 1─N ProgressSnapshot
Skill 1─N TargetBehavior   Skill 1─N SkillLevel 1─N Scenario ─N PlanItem
Goal N─1 Skill
```
