[English](./README.md) | Português (Brasil)

# Perseu's Bruzaca — QA Engineer

**Testes de API, Exploratórios, Automação e Shift-Left** · Brasil

Foco em **estratégia de testes, verificação de critérios de aceitação, investigação exploratória, triagem de defeitos e validação automatizada** em sistemas web, API e CLI — avaliando regras de negócio, integridade sob concorrência, acessibilidade e recuperação de falhas em vez de parar no `HTTP 200`.

Utilizo desenvolvimento assistido por IA (`vibe coding`) na construção dos **Systems Under Test (SUTs)** e na implementação dos testes, mantendo a responsabilidade pela estratégia, definição dos critérios de aceitação, validação dos resultados, investigação de defeitos e decisões sobre os gates de qualidade.

---

## Prática Central de QA

| Frente | O que Pratico e Valido |
| :--- | :--- |
| **Estratégia e Investigação** | Revisão Shift-Left de requisitos, testes exploratórios, oráculos determinísticos e triagem de causa raiz (separando bugs reais de falhas controladas) |
| **API e Regras de Negócio** | Validação de contratos e cenários negativos, replays de idempotência, RBAC e Segregação de Funções (SoD) e concorrência em transações |
| **E2E, Acessibilidade e Carga** | Automação em navegador (`Playwright` Desktop e Mobile), auditorias WCAG 2.1 AA (`Axe`), testes de carga/contenção (`k6`) e `Lighthouse` |
| **CI/CD e Observabilidade** | Quality gates independentes no `GitHub Actions` com sumários em Markdown, telemetria (`Google Sheets` / `Looker Studio`) e monitoramento de uptime |

---

## Portfólio de QA e Evidências Verificáveis

### 1. [Hesperis Grid](https://github.com/pbruzaca-qa/hesperis-grid) · [`App ao Vivo`](https://hesperis-grid.vercel.app) (`v1.0.4`)
Plataforma corporativa simulada de energia, trading, finanças, supply chain e governança (`Next.js 16`, `Neon PostgreSQL 16` — 53 tabelas) construída como um QA Lab full-stack.
- **O que Testei:** Regras de RBAC/SoD, precisão financeira e térmica, controles de Chaos Monkey (com proteção anti-lockout) e bloqueio de linhas no banco sob agendamentos concorrentes (`SELECT ... FOR UPDATE`).
- **Escopo Medido:** **27** testes unitários, **18** testes de integração em PostgreSQL/HTTP, **5** specs E2E em Playwright e **3** suítes k6 (`smoke`, `load`, `contention`). Auditoria Lighthouse em produção marcou **100/100/100/100** (Performance / Accessibility / Best Practices / SEO) no Desktop (Mobile: **77** Performance / **100** Accessibility, Best Practices e SEO).
- **Provas:** [`Testes`](https://github.com/pbruzaca-qa/hesperis-grid/tree/main/tests) · [`Docs de QA e Segurança`](https://github.com/pbruzaca-qa/hesperis-grid/blob/main/docs/QA_AND_SECURITY.md) · [`Execuções CI`](https://github.com/pbruzaca-qa/hesperis-grid/actions) · [`Baseline`](https://github.com/pbruzaca-qa/hesperis-grid#readme)

### 2. [Graias Fintech](https://github.com/pbruzaca-qa/graias-fintech) · [`App ao Vivo`](https://graias-fintech.vercel.app) (`v1.1.2`)
Banco digital simulado (`Next.js 14`, `Upstash Redis`) projetado para prática de testes manuais, exploratórios, de API, E2E e carga.
- **O que Testei:** Limites de transferência, fronteira de exposição de credenciais do cartão, recuperação de falhas Chaos (`500`/`504`/`429`), isolamento anônimo de sessão via HMAC-SHA256 e **3** regressões reais documentadas.
- **Escopo Medido:** **46** requisições Postman/Newman (**67** asserções em **13** rotas REST), **23** testes E2E em Playwright (**8** specs, incluindo concorrência na mesma sessão) e suítes k6 smoke/load. Lighthouse ao vivo na Vercel (`13.5.0`) marcou **100** em Accessibility e **100** em Best Practices no Desktop e Mobile (Performance: **88** Desktop / **69** Mobile).
- **Provas:** [`Testes`](https://github.com/pbruzaca-qa/graias-fintech/tree/main/tests) · [`QA Playbook`](https://github.com/pbruzaca-qa/graias-fintech/blob/main/QA_PLAYBOOK.md) · [`Catálogo de Testes`](https://github.com/pbruzaca-qa/graias-fintech/blob/main/docs/TEST_CATALOG.md) · [`Registro de Bugs`](https://github.com/pbruzaca-qa/graias-fintech/blob/main/docs/bugs/bugs-log.md) · [`Execuções CI`](https://github.com/pbruzaca-qa/graias-fintech/actions)

### 3. [Graias Lab](https://github.com/pbruzaca-qa/graias-lab) · [`Dashboard Looker`](https://datastudio.google.com/s/tE15i_iLrFY) (`v1.3.1`)
Simulador CLI multiagente de QA (`Node.js`, `Google Gemini SDK`, `Google Sheets API`) em que Test Oracles determinísticos em JavaScript auditam requisitos, massa de dados e respostas simuladas de backend geradas por IA.
- **O que Testei:** Contratos sequenciais PO → SM → Dev em **11** cenários de pagamento (`PAY-001`–`PAY-011`) e execuções exploratórias Shift-Left (**15%** de injeção de falhas).
- **Escopo Medido:** **100** execuções multiagente auditadas na campanha `GRAIAS-LAB-S01` (realizada na `v1.1.0`: **59 PASS / 41 MISMATCH**, revelando o defeito crítico de concorrência `BUG-PAY-001`), apoiadas por telemetria no Google Sheets / Looker Studio, relatórios de evidência em Markdown e **9** testes unitários offline com `node:test` validando oráculos, CLI e geração de relatórios na `v1.3.1`.
- **Provas:** [`Testes Unitários do Oracle`](https://github.com/pbruzaca-qa/graias-lab/blob/main/tests/oracle.test.js) · [`Relatório de Campanha`](https://github.com/pbruzaca-qa/graias-lab/blob/main/docs/CAMPAIGN_REPORT.md) · [`Casos de Teste`](https://github.com/pbruzaca-qa/graias-lab/blob/main/docs/test-cases/test-cases-catalog.md) · [`Registro de Bugs`](https://github.com/pbruzaca-qa/graias-lab/blob/main/docs/bugs/bugs-log.md) · [`Execuções CI`](https://github.com/pbruzaca-qa/graias-lab/actions)

### 4. [Hermes Hesgrid](https://github.com/pbruzaca-qa/hermes-hesgrid) · [`Vitrine ao Vivo`](https://hermes-hesgrid.vercel.app) · [`Repo do Colaborador`](https://github.com/hermes-hesgrid/hermes-hesgrid) (`v1.0.0`)
Vitrine institucional estática (`HTML5`, `CSS3`, `Vanilla JS`) pareada com um colaborador externo de IA em modo somente leitura via GitHub Actions (`@hermes-hesgrid`) para `Engineering Review`, `QA Analysis` e `Oracle Audit`.
- **O que Testei:** Contratos HTML/CSS/JS, estados de teclado e DOM do acordeão, contraste e acessibilidade WCAG 2.1 AA e cabeçalhos de segurança HTTP na borda da Vercel (`CSP`, `HSTS`, `XFO`, `nosniff`).
- **Escopo Medido:** **17** testes unitários e de contrato com `node:test`, **20** checagens Playwright + `@axe-core/playwright` (**0** violações WCAG 2.1 AA em Chromium Desktop `1280×800` e Mobile `390×844`), **26/26** checagens k6 de cabeçalhos ao vivo na Vercel e Lighthouse Desktop **100/100/100/100** (Mobile: **81** Performance / **100** Accessibility, Best Practices e SEO).
- **Provas:** [`Testes`](https://github.com/pbruzaca-qa/hermes-hesgrid/tree/main/tests) · [`Spec de Acessibilidade Axe`](https://github.com/pbruzaca-qa/hermes-hesgrid/blob/main/tests/e2e/error-and-a11y.spec.mjs) · [`Execuções CI`](https://github.com/pbruzaca-qa/hermes-hesgrid/actions) · [`Prompt de Integridade`](https://github.com/hermes-hesgrid/hermes-hesgrid/blob/main/.github/hermes/system_prompt.md)

---

## Trivia

- **Base:** Formação como Tecnólogo em Processos Gerenciais, somada à experiência prática em prevenção de perdas, operações de varejo e atendimento ao público, além de trabalhos manuais e criativos — vivências que cultivaram análise de risco, rigor com processos, organização visual e percepção para defeitos.
- **Transição de Carreira:** Ingressei na área de QA de software sem formação prévia em TI por meio de estudo independente e prática diária — começando com cadernos manuscritos para desenhar arquiteturas e fluxos antes mesmo de migrar do **Termux** no celular Android (`graias-lab`) para um notebook Windows de **4 GB de RAM**.
- **Trabalho sob Restrições Reais:** Trabalhar com hardware modesto orientou decisões concretas em todo o portfólio: migrar o PostgreSQL para instâncias em nuvem no **Neon**, evitar sobrecarga de contêineres locais, auto-hospedar fontes para builds determinísticos no CI e manter os pacotes de produção enxutos.
- **Narrativa Conectada do Ecossistema:** A documentação de arquitetura de cada projeto termina com uma seção `Trivia & Ecosystem Lore` ligando um fio mitológico comum — dos turnos sequenciais das Greias (**Ato I: `graias-lab`**) e do olho compartilhado (**Ato II: `graias-fintech`**), passando por uma rede corporativa independente (**Ato III: `hesperis-grid`**), até um observador externo que questiona cada oráculo (**`hermes-hesgrid`**).

---

## Contato

- **GitHub:** [@pbruzaca-qa](https://github.com/pbruzaca-qa)
- **SUT Principal ao Vivo:** [hesperis-grid.vercel.app](https://hesperis-grid.vercel.app)
- **E-mail:** [pbruzaca.qa@gmail.com](mailto:pbruzaca.qa@gmail.com)
