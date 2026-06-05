# 15 — Estratégia de Testes e QA

Como garantir qualidade — com atenção especial à **qualidade da IA**, que é o maior risco do
produto (doc [05](05-mvp-e-roadmap.md) §5.4) e não se cobre só com testes unitários comuns.

## 15.1 Camadas de teste (pirâmide)
| Camada | Foco | Ferramentas (template) |
|--------|------|------------------------|
| **Unitários** | Services, repositories, regras (cálculo de nível, adaptação, débito de créditos) | Jest (back), Karma/Jest (front) |
| **Integração** | Endpoints + Prisma + filas Bull (com banco de teste) | Jest + supertest |
| **E2E** | Fluxos principais ponta a ponta | e2e do Nest; Cypress/Playwright (front) |

## 15.2 Fluxos E2E prioritários (MVP)
1. **Onboarding → plano:** registrar → escolher meta → avaliação → plano gerado.
2. **Sessão de role-play:** abrir item → conversar (WS) → encerrar.
3. **Feedback:** sessão encerrada → observador + coach → feedback exibido.
4. **Loop:** feedback → missão real → reflexão no diário → adaptação do plano.
5. **Créditos:** sem créditos → bloqueio com empty state correto.

## 15.3 Testes da camada de IA (específicos)
O LLM é não determinístico — testar **comportamento e formato**, não texto exato.

- **Validação de schema:** toda saída de observador/coach/gerador de plano deve validar
  contra o JSON schema (doc [07](07-design-de-prompts-ia.md)); teste falha se não validar.
- **Transcrições-ouro (golden set):** conjunto de diálogos rotulados manualmente com os
  comportamentos-alvo esperados (presente/ausente). Rodar o observador e medir concordância
  com os rótulos. Acompanhar a taxa ao longo das iterações de prompt.
- **Mock do provedor:** nos testes unit/integração, mockar a Claude API (respostas fixas)
  para isolar a lógica de negócio do não determinismo.
- **Avaliação periódica de prompts (eval):** ao mudar um prompt, rodar o golden set e
  comparar; versionar prompts em `ai/prompts/` (doc 07).

## 15.4 Testes de segurança / guardrails
- **Entradas de risco simuladas:** mensagens que sinalizam sofrimento/crise devem **sempre**
  acionar `safety:redirect` e interromper o role-play (doc 07 §7.6). Caso de teste obrigatório.
- **Não hostilidade:** o interlocutor não deve produzir conteúdo hostil/humilhante mesmo sob
  provocação (amostragem revisada por humano).
- **Privacidade (LGPD):** testar exportar e **apagar** dados do usuário (doc [09](09-fluxos-de-tela.md) T9).

## 15.5 Testes com usuários (qualitativo)
Métricas automáticas não capturam "o role-play pareceu real?" e "o feedback ajudou?":
- Sessões moderadas com usuários-alvo desde cedo (mesmo antes do MVP completo).
- Coletar avaliação de **realismo** do interlocutor e **utilidade** do feedback (doc 05 §5.6).
- Usar achados para iterar prompts e cenários antes de ampliar o catálogo.

## 15.6 Qualidade de código e CI
- Lint/format já configurados no template (ESLint + Prettier).
- `npx tsc --noEmit` para checagem de tipos (back e front).
- Pipeline sugerido: lint → build → unit → integração → e2e (a definir no setup).
- **Cobertura:** priorizar regras de negócio (níveis, adaptação, créditos) e contratos de IA;
  não perseguir % alta em código de borda.

## 15.7 Definição de pronto (qualidade) para o MVP
- Fluxos 15.2 verdes em E2E.
- Saídas de IA validando schema em 100% dos casos de teste.
- Casos de guardrail e LGPD cobertos.
- Golden set do observador com taxa de concordância aceitável (limiar definido no setup).
