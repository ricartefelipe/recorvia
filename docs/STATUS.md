# Status da implementação

Atualizado a cada incremento. Registra o que está concluído, as verificações executadas (com
resultado real) e as pendências.

## Etapas de execução

| # | Etapa | Branch | Situação |
|---|---|---|---|
| 1 | Fundação: núcleo de dinheiro/calendário, infraestrutura, bootstrap do banco, CI | `feature/fundacao-do-projeto` | integrada em `develop` (PR #1) |
| 2 | Fatia vertical: autenticação, tenant, cliente, plano, assinatura, fatura, cobrança simulada, webhook, ledger, outbox, worker | `feature/fatia-vertical-cobranca` | integrada em `develop` (PR #2) |
| 3 | Interface web (React) e E2E | `feature/interface-web` | integrada em `develop` (PR #3) |
| 4 | Consumo medido, cupons, prorrata, troca de plano/quantidade, reajustes, notas de crédito | `feature/faturamento-avancado` | integrada em `develop` (PR #4) |
| 5 | Reembolsos, disputas, cancelamento no provedor, conciliação | `feature/recebiveis-conciliacao` | integrada em `develop` (PR #7) |
| 6 | Régua de cobrança, notificações por e-mail, webhooks enviados com proteção SSRF | `feature/cobranca-e-notificacoes` | integrada em `develop` (PR #6) |
| 7 | Portal do cliente, credenciais de API com escopos | `feature/portal-e-credenciais` | integrada em `develop` (PR #5) |
| 8 | Observabilidade (perfil opcional), alertas, runbooks, backup/restauração, análise de imagens | `feature/operacao` | integrada em `develop` (PR #8) |
| 9 | Release `0.1.0` | `release/0.1.0` | integrada em `main` com a tag `v0.1.0` |
| 10 | Pendências da 0.1.0: retenção automática, recuperação de desastre exercitada, Alertmanager e métricas de fila, portal, chargeback com crédito, conciliação assíncrona, baixa do valor a recuperar | sete branches `feature/*` | integradas em `develop` (PRs #12 a #18) |
| 11 | Release `0.2.0` | `release/0.2.0` | integrada em `main` com a tag `v0.2.0` |
| 12 | Auditoria de todos os requisitos (RF-01 a RF-17, RNF-01 a RNF-12) e correção do que ela encontrou | nove branches `feature/*` | integradas em `develop` (PRs #21 a #29) |
| 13 | Release `0.3.0` | `release/0.3.0` | integrada em `main` com a tag `v0.3.0` |
| 14 | Preparação para produção: pacote de implantação, backup contínuo, revisão de segurança e teste de carga | quatro branches `feature/*` | integradas em `develop` (PRs #32 a #35) |
| 15 | Release `0.4.0` | `release/0.4.0` | integrada em `main` com a tag `v0.4.0` |
| 16 | Revisão de UI/UX e acessibilidade (WCAG AA) | `feature/revisao-de-ui` | integrada em `develop` (PR #38) |
| 17 | Release `0.4.1` | `release/0.4.1` | integrada em `main` com a tag `v0.4.1` |

A autoria das operações feitas por credencial de API foi corrigida depois das etapas 6 e 7
(`feature/autoria-credenciais-api`, PR #9).

## Concluído

### Etapa 1: fundação
Núcleo de dinheiro (`int64` + `big.Rat`, half-even, alocação por maior resto), calendário com
âncora preservada, relógio injetável, erros de aplicação, configuração validada, logs com redação,
transações com contexto de tenant, bootstrap de papéis, migrations e CI.

### Etapa 2: fatia vertical
- **Banco**: 8 migrations com RLS em 38 tabelas de tenant, FKs compostas, ledger com balanceamento
  verificado no commit, gatilhos de imutabilidade (ledger, auditoria, pagamentos, itens de fatura,
  versões de preço) e de proteção da fatura emitida, funções `SECURITY DEFINER` de descoberta.
  182 consultas tipadas com sqlc (`internal/dbgen`).
- **Domínio e casos de uso**: organizações, membros, convites e permissões; plano da plataforma com
  limites; identidade OIDC com sessão no servidor; clientes; catálogo com versões de preço imutáveis
  e quatro modelos de preço; assinaturas com máquina de estados; faturas e motor de recorrência com
  catch-up; ledger de partidas dobradas; cobranças com operações externas persistidas e estado
  `unknown`; recepção e processamento assíncrono de webhooks; pagamentos manuais; créditos;
  dashboard.
- **Integração**: simulador determinístico (`cmd/paysim`) e adaptadores do simulador e do Asaas
  (conforme documentação oficial; ainda não exercitado no sandbox).
- **Infraestrutura**: outbox com lease e relay com publisher confirms; RabbitMQ com ack manual,
  prefetch e concorrência configuráveis, filas de espera por tentativa e DLQ; agendador com lease no
  PostgreSQL; sessões cifradas no Redis; métricas Prometheus; rastreamento OpenTelemetry opcional.
- **API**: 79 das 127 operações do contrato OpenAPI implementadas (as 48 restantes listadas como pendentes no
  teste de contrato), sessão com CSRF, validação de tenant por requisição, permissão declarada por
  rota, `Idempotency-Key`, `If-Match`, paginação por cursor, erros RFC 9457.
- **Ambiente local**: compose com PostgreSQL, Redis, RabbitMQ, Keycloak (realm embutido), Mailpit,
  simulador, API, worker e seed idempotente de dois tenants.

### Etapa 3: interface web
React 19 + TypeScript + Vite, TanStack Query (chaves com usuário e organização; cache descartado
na troca de organização), React Router, React Hook Form + Zod e Mantine (ADR-015). Tipos gerados do
contrato OpenAPI (`web/src/api/schema.d.ts`, verificados na CI). Telas: entrada e seleção de
organização, onboarding e convites, dashboard com fórmulas, clientes, catálogo, assinaturas,
faturas, pagamentos, ledger, conciliação, cobrança, membros, integrações, auditoria, operações,
plano da plataforma e portal do cliente. Servida por nginx sem root na mesma origem da API
(ADR-025).

### Etapa 4: faturamento avançado
- **Cupons** com validade, limite de usos e planos elegíveis; aplicação e remoção na assinatura.
- **Mudança de plano e quantidade** imediata (prorrata por dias civis: fatura de prorrata ou crédito
  do cliente) ou no próximo ciclo (versão de preço fixada no agendamento).
- **Reajustes programados** (percentual ou novo valor) aplicados no primeiro ciclo iniciado na data
  efetiva, com valor exato para preço por unidade e histórico.
- **Consumo medido**: ingestão em lote com deduplicação por `external_id`, validação de unidade,
  escala e limites, política de atraso por métrica, serialização com o fechamento do período e
  correção posterior sem alterar a fatura emitida.
- **Notas de crédito** limitadas ao saldo em aberto, com ledger e ajuste da cobrança.
- **API**: 93 das 127 operações do contrato implementadas.

### Etapa 5: reembolsos, disputas e conciliação
- **Reembolsos** totais e parciais como operação externa persistida, com reserva do valor sob
  bloqueio da cobrança (nunca acima do pago, mesmo com pedidos concorrentes), consulta ao provedor
  antes de repetir e conclusão por webhook ou consulta; a fatura não é reaberta (ADR-034).
- **Disputas e chargebacks** com retenção no ledger; na disputa perdida, o chargeback fica limitado
  ao saldo elegível e a diferença retida volta (ADR-036).
- **Cancelamento no provedor** da cobrança cancelada localmente; uma criação obsoleta só consulta o
  provedor e nunca cria a cobrança (ADR-037 e ADR-058).
- **Conciliação** manual e agendada com oito tipos de divergência, deduplicação, resolução auditada
  com ajuste no ledger e rodízio de cobranças fora da janela (ADR-038).
- Migration `00013` (a numeração 00010 foi abandonada para seguir as migrations das etapas 6 e 7).

### Etapa 6: régua de cobrança, notificações e webhooks enviados
- **Políticas de cobrança** com passos relativos ao vencimento, janela de horário no fuso do tenant,
  limite de frequência, parada após a resolução, suspensão por atraso e reativação (ADR-040, ADR-041).
- **Notificações por e-mail** com identidade de negócio deduplicada, templates de lista fechada de
  variáveis e envio SMTP com retentativas (ADR-042 a ADR-044).
- **Webhooks enviados** no formato Standard Webhooks, com rotação de segredo, retentativas com
  backoff e jitter, isolamento entre tenants e proteção SSRF validada também na conexão (ADR-045).

### Etapa 7: portal do cliente e credenciais de API
- **Portal do cliente** por link de uso único (somente o hash guardado) trocado por sessão restrita
  no Redis, com cookie próprio e CSRF (ADR-050, ADR-051).
- **Credenciais de API** `rcv_<id>_<segredo>` com escopos limitados a quem as emite, rotação com
  janela de 24 horas, revogação imediata e autenticação Bearer na mesma pilha da sessão (ADR-046 a
  ADR-049). Operações que exigem uma pessoa recusam credenciais com 403 `user_session_required`, e as
  demais gravam autoria nula com o ator `api_credential` na auditoria (ADR-059).
- **API**: todas as 127 operações do contrato implementadas.

### Etapa 8: operação
- **Perfil `observability`** com OpenTelemetry Collector, Jaeger, Prometheus e Grafana, dashboards
  provisionados e 34 regras de alerta testadas (ADR-052, ADR-053); liveness e readiness distintos
  (ADR-054).
- **Backup e restauração** com manifesto e conferência num banco novo (ADR-055); **retenção**
  limitada aos expurgos técnicos existentes (ADR-056); **análise de imagens** com Trivy na CI e
  ESLint 10 (ADR-057).
- **Runbooks** em `docs/operacao/runbooks/`.

### Etapa 10: pendências da versão 0.1.0
- **Retenção automática** (ADR-060 a ADR-062): a tarefa `retention.purge` expurga por idade, em
  lotes e por tenant, onze tipos de dado técnico, com prazos configuráveis e sem tocar no que ainda
  é necessário; registros financeiros e de auditoria ficam retidos de propósito. **Anonimização de
  cliente**, irreversível e idempotente, por sessão de usuário.
- **Recuperação de desastre exercitada** (ADR-063 e ADR-064): `make dr-check` e o job
  `disaster-recovery` destroem e restauram o ambiente com as chaves guardadas à parte, conciliam a
  janela perdida antes de religar o worker (subcomando `reconcile-pending`) e conferem que nada se
  duplicou. A API e o worker não iniciam com chave de cifragem errada ou ausente.
- **Alertmanager** (ADR-065) com envio por e-mail e webhook e **métricas de fila** sem rótulos de
  tenant: dead letters abertas, fila de notificações e de entregas de webhooks (ADR-066, ADR-067).
- **Portal**: revogação explícita e listagem de links (ADR-068) e paginação das faturas (ADR-069).
- **Recebíveis**: chargeback consome o crédito do excedente (ADR-070), conciliação manual
  assíncrona executada pelo worker (ADR-071, ADR-072) e baixa do valor a recuperar (ADR-073).
- **Repositório**: arquivos de ambiente local fora do versionamento; guia de desenvolvimento em
  `docs/DESENVOLVIMENTO.md`.
- **API**: 134 operações no contrato, todas implementadas; migrations até a `00018`.

### Etapa 12: auditoria de requisitos
- **Auditoria:** cinco auditores percorreram os 17 requisitos funcionais e os 12 não funcionais
  contra o código e os testes. Uma conferência independente comparou depois cada achado com o
  `develop`: 56 resolvidos com teste, 7 dependentes do dono e os demais fechados nas últimas frentes.
- **Defeitos corrigidos:** cobrança em dobro na reentrega (ADR-076); `Idempotency-Key` ausente em
  quatro criações financeiras (ADR-075); limites do plano da plataforma ultrapassáveis (ADR-077);
  implantação assistida nunca atendida; ID token no navegador e revogação de sessões (ADR-078);
  documento da fatura que não fechava com o saldo e emitente mutável (ADR-079); ledger sem conta de
  confirmação do provedor (ADR-080); aviso de suspensão fora da janela (ADR-081); indicadores do
  painel errados (ADR-074); senhas em mensagens de erro e encerramento do worker que perdia o ack
  (ADR-082).
- **RF-15 completo:** `If-Match` em todas as alterações de recursos versionados, paginação por cursor
  em todas as listas que cortavam em silêncio, `sort` em allowlist e erros 404/405 em RFC 9457
  (ADR-082, ADR-083 e ADR-085).
- **Acabamento:** endereço da organização no emitente da fatura, aviso fiscal no portal e no e-mail,
  cards do painel com links para as listas, simulador com reembolso e chargeback de cobrança
  confirmada, validação de cada resposta dos testes HTTP contra o contrato e quatro roteiros E2E
  novos (ADR-084).
- **API:** 142 operações no contrato, todas implementadas; migrations até a `00024`.

### Etapa 14: preparação para produção
- **Implantação** (ADR-086): `deploy/producao` sobe o Recorvia num servidor com Docker Compose, Caddy
  com HTTPS automático, Keycloak de produção sem usuários de demonstração, segredos gerados por
  `gerar-segredos.sh` e somente as portas 80 e 443. `make prod-check` e o job `production-stack`
  conferem o pacote em cada PR. Guia em `docs/operacao/implantacao.md`.
- **Backup contínuo** (ADR-087): WAL-G com arquivamento de WAL e backups base cifrados no cliente
  para um armazenamento S3, restauração para um ponto no tempo (`make pitr-restore`) e exercício na
  CI (`make pitr-check`); o banco do Keycloak entra no mesmo backup.
- **Segurança** (ADR-089): login vinculado ao navegador (login CSRF), origens validadas, CSP na API,
  SSRF por IPv6 e testes de acesso cruzado entre organizações em cerca de 40 rotas. Modelo de ameaças
  em `docs/operacao/seguranca.md`.
- **Carga** (ADR-088): `make load-test` mediu fechamento, leitura, escrita, webhooks e consumo; as
  correções reduziram a primeira fatura do fechamento de 20 a 88 s para 6 s e a lista de assinaturas
  com 64 usuários de 2,4 a 3,6 s para 0,3 a 0,5 s. Números em `docs/operacao/carga.md`.

### Etapa 16: revisão de UI/UX e acessibilidade
- Capturas de 28 telas em computador e celular, crítica de design e auditoria automática com axe-core
  (ADR-090): contraste WCAG AA calculado no tema, tabelas que viram cartões no celular, códigos
  internos traduzidos, dados técnicos legíveis, seletor de organização sem corte e ações agrupadas no
  celular. O roteiro E2E `10-acessibilidade` passa a verificar 29 telas e a navegação por teclado.

## Verificações executadas

| Data | Comando | Resultado |
|---|---|---|
| 2026-11-16 | `make fmt-check vet lint` (fundação) | sem achados |
| 2026-11-16 | `make coverage` (fundação) | 97,7% nos pacotes de kernel |
| 2026-11-16 | CI do PR #1 | `go-quality`, `go-integration` e `secrets-scan` aprovados |
| 2026-11-17 | `go test -race -tags integration ./internal/pgstore/` | aprovado: RLS em todas as tabelas de tenant, privilégios do papel, ledger desbalanceado rejeitado, FKs compostas, isolamento com conexão compartilhada, motores concorrentes sem duplicidade e numeração sem lacunas, retomada com âncora no dia 31, fatura emitida protegida, rollback sem evento, disputa da outbox, broker indisponível, idempotência concorrente, webhook repetido e fora de ordem, timeout após sucesso sem cobrança duplicada |
| 2026-11-17 | `go test -race -tags integration ./internal/infra/rabbit/ ./internal/infra/redisstore/` | aprovado: confirms, retentativa, DLQ, reinício após commit antes do ack (efeito único), sessões cifradas e revogação, falha do Redis → 503 |
| 2026-11-17 | `go test -race -tags integration ./internal/httpapi/` | aprovado: 401/403/404/409/412/413/422/428, CSRF, permissões por papel, Idempotency-Key |
| 2026-11-17 | `go test ./internal/httpapi/ -run Contract` | rotas coincidem com o OpenAPI |
| 2026-11-17 | `make sqlc-check`, `make secrets-scan`, `golangci-lint` (código de produção) | sem diferenças, sem vazamentos, sem achados |
| 2026-11-17 | `make lint`, `make test`, `make coverage` | sem achados; todos aprovados; 97,0% de cobertura em domínio e aplicação (mínimo 90%) |
| 2026-11-17 | Testes unitários novos | 11 bugs reais encontrados e corrigidos (âncora da plataforma, redirecionamento por TAB, baixa e recuperação de incobráveis, taxa do provedor, repetição de pagamento manual, isolamento de falhas no motor, rejeições que alteravam a fatura) |
| 2026-11-17 | `make reset && make up` (volumes novos) + roteiro automatizado via API | aprovado novamente após as correções; corrigidos no caminho: RabbitMQ executado como `rabbitmq` (cookie criado pelo healthcheck como root impedia a partida) e seed fora do `up --wait` |
| 2026-11-17 | `cd web && npm ci && npm run verify` | tipos e lint sem erros; 17 arquivos, 95 testes de componente aprovados; build concluído |
| 2026-11-17 | `make up` + `make web-e2e` (Playwright, Chromium) | 4 roteiros aprovados: login no Keycloak e cadastro, faturamento, cobrança e checkout pela interface; pagamento no simulador com fatura paga, ledger e auditoria; isolamento entre organizações; auditor sem ações de escrita |
| 2026-11-17 | Revisão independente da etapa 4 (3 revisores e 1 verificador por achado) | 26 achados, 22 confirmados e 4 refutados; os 22 (17 problemas distintos, somado o bug da prorrata encontrado pelos testes) corrigidos, cada um com o teste que o demonstrava passando |
| 2026-11-17 | `make lint test coverage` + `make test-integration` (etapa 4) | sem achados; todos aprovados; 97,1% de cobertura em domínio e aplicação (`metering` 99,2%, `billing` 94,6%, `subscriptions` 98,4%) |
| 2026-11-17 | `cd web && npm run verify` (etapa 4) | 17 arquivos e 97 testes de componente aprovados; tipos gerados do contrato atualizados |
| 2026-11-17 | Segunda rodada de revisão independente (3 frentes, 1 revisor por frente) | 8 pontos residuais corrigidos (base do crédito da prorrata pelo valor faturado, desconto de valor fixo na correção de consumo, limite numérico, consumo anterior à suspensão, mudança agendada em vigor, pagamento após recusa, ordem de bloqueio, resposta da nova tentativa) e 4 casos de borda adicionais; revisores sem achados de severidade alta ou média |
| 2026-11-17 | `make lint test coverage fuzz test-integration` (final da etapa 4) | sem achados; todos aprovados; 97,1% de cobertura |
| 2026-11-17 | `make reset && make up` + `make web-e2e` (etapa 4) | 9 migrations aplicadas em banco novo; 4 roteiros E2E aprovados |
| 2026-11-17 | Stack local (`docker compose up`) + roteiro automatizado via API | login real no Keycloak com PKCE, cliente, plano, assinatura, fatura `ACME-2026-000001`, cobrança no simulador, pagamento pelo checkout, webhook HMAC, fatura paga, ledger (receita 99.000; liquidação 95.991; taxa 3.009), reenvio sem duplicidade, auditoria, dashboard e isolamento entre tenants |
| 2026-11-18 | Revisão independente da etapa 6 (2 lentes, 1 verificador por achado) | 19 defeitos confirmados; 17 corrigidos com teste e, nos 2 restantes, adotada a correção principal sugerida |
| 2026-11-18 | Revisão independente da etapa 7 (2 lentes, 1 verificador por achado) | 4 confirmados e 1 refutado; os 4 corrigidos com teste |
| 2026-11-18 | `make lint test coverage` + `npm run verify` (etapas 6 e 7) | sem achados; 97,0% e 97,4% de cobertura; 103 e 105 testes de componente aprovados |
| 2026-11-18 | CI dos PRs #5 e #6 | todos os checks aprovados, inclusive `e2e` com o roteiro `05-portal`; o #6 de novo depois de integrar `develop` |
| 2026-11-20 | Revisão independente das etapas 5 e 8 (2 lentes, 1 verificador por achado) | etapa 5: 10 defeitos distintos confirmados; etapa 8: 10 confirmados e 1 refutado; todos corrigidos com teste; a revisão das correções apontou 4 e 3 problemas, também corrigidos |
| 2026-11-20 | `make test-integration` (etapa 5) | 42 pacotes aprovados; uma execução anterior, com outra suíte em paralelo, falhou em `TestConsumerRetriesDeadLettersAndDeduplicates` por corrida no próprio teste (corrigida na release) |
| 2026-11-20 | `make obs-check` (etapa 8) | Collector e Jaeger válidos; `promtool check config`, 34 regras e `promtool test rules` aprovados; dashboards válidos |
| 2026-11-20 | `make test-integration` (etapa 8 integrada com a etapa 5) | 43 pacotes aprovados |
| 2026-11-20 | CI dos PRs #7, #8 e #9 | todos os checks aprovados; no #8 e no #9 também `backup-restore`, `observability-check`, `observability-stack` e Trivy nas 7 imagens; no #7, a primeira execução de `web-quality` falhou por notificação que vazava entre testes (corrigido) |
| 2026-11-20 | Correção da autoria por credencial (PR #9) | o teste estático apontou 17 violações nos handlers originais; 43 pacotes de integração aprovados |
| 2026-11-20 | Release: testes de integração com dependência de tempo | `internal/infra/rabbit` e `TestEndToEndDunningNotificationsAndWebhooks` corrigidos e aprovados |
| 2026-11-21 | Revisão independente das cinco frentes (2 lentes, 1 verificador por achado, revisão das correções) | retenção: 6 achados confirmados; recuperação de desastre: 10; alertas: 4; portal: 1; recebíveis: 5; todos corrigidos com teste, e os problemas apontados na revisão das correções também |
| 2026-11-21 | `make test-integration` em cada frente, depois de integrar `develop` | aprovado (44 pacotes); na recuperação de desastre, o teste que ainda esperava a conciliação síncrona foi adaptado |
| 2026-11-21 | `make dr-check` local e job `disaster-recovery` da CI | aprovados; na CI, janela perdida de 49 s e 26 s do desastre ao worker pronto (dados de demonstração); a primeira execução na CI falhou por um escopo não delegável, corrigido com teste que confere as três listas |
| 2026-11-21 | `make obs-check` (frentes de alertas e retenção) | Collector, Jaeger e Alertmanager válidos; regras e `promtool test rules` aprovados; roteamento por severidade conferido |
| 2026-11-21 | CI dos PRs #12 a #18 | todos os checks aprovados, inclusive `observability-stack` (alerta entregue por e-mail no Mailpit) e `disaster-recovery`; no #12, um teste de cifragem com falso alarme ocasional foi corrigido |
| 2026-11-21 | Baixa do valor a recuperar: concorrência | 8 pedidos simultâneos de 6,00 sobre saldo de 20,00: exatamente 3 aceitos; gravação direta no banco também recusada acima do limite |
| 2026-11-21 | Auditoria dos requisitos (5 auditores) e conferência independente contra o `develop` (5 conferentes e 5 céticos) | 56 achados resolvidos com teste; 7 dependentes do dono; os demais fechados nos PRs #27 a #29 ou registrados abaixo |
| 2026-11-21 | Revisão independente dos PRs #27, #28 e #29 (focos distintos e 1 verificador por achado) | #27: 3 defeitos confirmados e corrigidos (versão da conta que perde o padrão do provedor, modais presos depois do 412, página vazia que escondia o paginador); #28: 2; #29: nenhum; cada correção com teste que falha sem ela |
| 2026-11-21 | Integração local de cada frente depois de integrar `develop` (`internal/httpapi` completo, com o validador de contrato) | aprovada; conflitos de sentido entre frentes corrigidos (sessões com gerações, CSV no validador, `If-Match` no exercício de recuperação de desastre) |
| 2026-11-21 | CI dos PRs #21 a #29 | todos os checks aprovados, inclusive `e2e` com os roteiros 06 a 09 e `disaster-recovery`; no #28, o roteiro 07 falhou na primeira execução por um seletor do interruptor (corrigido) |
| 2026-11-23 | `make prod-check`, `make pitr-check` e CI dos PRs #32 a #35 | aprovados; `pitr-check` com RPO observado de 0 a 3 s e RTO de 134 a 204 s em dados de demonstração |
| 2026-11-23 | `/code-review` de cada frente e SonarCloud | 8 (implantação), 9 (backup), 7 (segurança) e 8 (carga) apontamentos corrigidos com teste; SonarCloud aprovado depois de compilar o Caddy com dependências corrigidas e tirar o root das imagens |
| 2026-11-23 | Teste de carga antes (3 execuções) e depois (4 execuções), máquina compartilhada de 12 núcleos | fechamento de 3.287 faturas de 3m18s–8m3s para 1m23s–2m30s; leitura limitada pela CPU do PostgreSQL a partir de 32 usuários |
| 2026-11-24 | axe-core (WCAG 2.1 AA) em 29 telas, `npm run verify`, E2E 01 a 10 e CI do PR #38 | de violações graves em todas as telas para nenhuma; 303 testes de componente e 17 roteiros aprovados; `/code-review` com 4 apontamentos corrigidos |

## Pendências reais

- **Asaas**: o adaptador segue a documentação oficial e é coberto por testes de contrato, mas **não
  foi exercitado no sandbox**: exige chave de API do sandbox e URL pública para receber webhooks. O
  passo a passo está em `docs/integracoes/asaas.md`.
- **Produção**: o pacote de um servidor existe e é verificado na CI (`deploy/producao`, ADR-086);
  falta escolher o provedor, o domínio e o SMTP transacional e fazer a primeira implantação real. Um
  servidor é ponto único de falha; a atualização de versão para api e worker durante as migrations.
- **Plano da plataforma**: cobrança real e emissão de NFS-e dos demonstrativos; valores comerciais dos
  planos e tela para editá-los.
- **Decisões do dono**: guardar os valores anterior e novo das alterações no histórico do cliente
  (hoje só os nomes dos campos, ADR-079, por causa da LGPD); início de assinatura agendado no futuro.
- **Limites dos alertas**: são pontos de partida; a calibração depende de volume real.
- **Retenção e anonimização**: os dados pessoais copiados nas faturas já emitidas permanecem (a
  fatura emitida é imutável, ADR-061); o cadastro do cliente no provedor de pagamento não é alterado;
  não há anonimização de usuários, membros e organizações.
- **Recuperação de desastre**: os exercícios usam um servidor e dados de demonstração. O backup
  contínuo com recuperação para um ponto no tempo cobre o banco da aplicação e o do Keycloak
  (ADR-087); réplica de leitura, cópia em outra região, papel de privilégio mínimo para o agente de
  backup e exportação agendada do realm ficam fora. Não há meio de plataforma para pedir a
  conciliação de todas as organizações de uma vez.
- **Alertmanager**: instância única; nada alerta pela ausência do sinal diário `RecorviaWatchdog`
  fora do ambiente local.
- **Valor a recuperar**: não há estorno de baixa nem registro de recebimento depois de uma baixa
  como perda; o recebido entra no disponível sem conciliação com o extrato bancário.
- **Ledger**: pagamentos confirmados antes da conta `provider_confirmed` (ADR-080) mantêm o saldo
  antigo em valores em liquidação. Não há produção; os bancos de demonstração são recriados com
  `make reset`, e a forma de migrar dados reais está na ADR-080 e no runbook de conciliação.
- **Painel**: MRR e ARR são posição atual (reconstruir meses passados exige retrato mensal); "Receita
  faturada" exclui as faturas canceladas pela situação atual (ADR-074).
- **API**: alterações em tabelas sem `version` (revogar convite, contatos, links do portal,
  retentativas) seguem protegidas pela situação atual (409), sem `If-Match`; parâmetros de consulta
  desconhecidos são ignorados, exceto `sort`; os campos de seleção do catálogo carregam todas as
  páginas, sem busca no servidor (ADR-083 e ADR-085).
- **Imagens**: fixadas por tag exata e verificadas na CI (`make pin-check`), sem digest (ADR-082). A
  imagem `recorvia-postgres` fica fora do `image-scan` enquanto a base oficial tiver vulnerabilidades
  corrigíveis (`gosu`, `libxml2`); o Guava (CVE-2026-102554) e o glibc (CVE-2026-136270) do Keycloak
  têm exceção até 2026-12-31.
- **Segurança** (`docs/operacao/seguranca.md`): os webhooks do Asaas são autenticados só por token
  (recomenda-se consultar o Asaas antes de aplicar eventos financeiros); a API confia no `X-Real-IP`
  porque só o nginx a alcança; sem limite de requisições na borda do domínio do Keycloak; o link do
  portal é consumido por um GET simples, que um verificador de links de e-mail pode gastar.
- **Desempenho** (`docs/operacao/carga.md`): o primeiro limite é a CPU do PostgreSQL no painel e nas
  listas a partir de 32 usuários; o pool do worker espera conexão em 44% a 61% das aquisições no
  fechamento; a criação de assinaturas é serializada por organização; repetir a medição numa máquina
  dedicada antes de abrir para muitos clientes.
- **Migrations com índices sem `CONCURRENTLY`** (00014, 00015, 00019 e 00023): em bancos grandes,
  a criação bloqueia escritas durante a aplicação.
- **Revisão independente**: o repositório tem um único mantenedor; a proteção de branches exige os
  checks da CI e PR, com 0 aprovações obrigatórias. Recomenda-se exigir ao menos uma aprovação quando
  houver outro revisor.

## Ponto de retomada

Versão `0.4.1` publicada (tag `v0.4.1` em `main`), pronta para a primeira implantação. Próximos passos
dependem do dono: escolher o provedor e o domínio e seguir `docs/operacao/implantacao.md`, configurar
o SMTP transacional, validar o adaptador do Asaas no sandbox (`docs/integracoes/asaas.md`) e calibrar
os limites dos alertas com o volume real.
