# Arquitetura e ADRs

Termos para desenhar a visão geral do sistema, definir limites reais de qualidade e registrar decisões técnicas difíceis de desfazer.

## ADR
- **O que é:** *Architecture Decision Record* — anotação curtinha (1 tela) que registra **qual decisão técnica você tomou, por quê e o que descartou**.
- **Exemplo:** `0001-usar-postgres.md` explicando por que escolheu PostgreSQL em vez de MongoDB ou SQLite.
- **Onde aparece no kit:** `docs/adr/README.md`, `docs/adr/0000-template.md`, `README.md`, `PLAYBOOK.md`.
- **Quando usar:** sempre que a decisão for cara ou chata de reverter depois.

## MADR v4.0.0
- **O que é:** *Markdown Architectural Decision Records* (versão 4.0.0) — formato padrão e enxuto em Markdown para escrever ADRs com seções fixas (Contexto, *Decision Drivers*, Opções, Decisão, Consequências, *Confirmation*).
- **Exemplo:** `docs/adr/0000-template.md` já vem pronto no formato MADR enxuto.
- **Onde aparece no kit:** `docs/adr/0000-template.md`, `docs/adr/README.md`, `README.md`, `PLAYBOOK.md`.
- **Quando usar:** toda vez que criar um ADR (`just new-adr "Titulo"`, que já adiciona a linha em `docs/adr/README.md`).

## Regra dos "3 meses"
- **O que é:** filtro prático para não escrever ADR à toa — só crie um se você achar que **daqui a 90 dias vai precisar lembrar o porquê daquela escolha**.
- **Exemplo:** trocar cor de botão → não cria ADR. Escolher como cobrar assinaturas ou isolar clientes no banco → cria ADR.
- **Onde aparece no kit:** `docs/adr/README.md`, `PLAYBOOK.md`, `README.md`.
- **Quando usar:** antes de abrir qualquer arquivo novo em `docs/adr/`.

## Ciclo de Status e *append-only*
- **O que é:** um ADR aceito nunca é apagado nem reescrito silenciosamente (**append-only** = só acrescentar novos registros). Ele passa por: `Proposed` (proposto) → `Accepted` (aceito) ou `Rejected` (recusado) → `Superseded` (substituído por um ADR mais novo).
- **Exemplo:** mudou de SQLite para Postgres 6 meses depois? Mantenha o `0001` marcado como `Superseded by 0004` e crie o `0004`.
- **Onde aparece no kit:** `docs/adr/README.md`, `docs/adr/0000-template.md`, `PLAYBOOK.md`.
- **Quando usar:** para preservar o histórico real das suas decisões.

## Decision Drivers (Motivadores)
- **O que é:** os motivos concretos (requisitos, restrições ou RNFs) que pesaram na hora de escolher uma opção em vez de outra. No template v0.2 o bloco aparece como **Motivadores (Decision Drivers)**.
- **Exemplo:** "Driver: manter custo abaixo de R$ 50/mês (`RNF-01`) e rodar em máquina simples".
- **Onde aparece no kit:** `docs/adr/0000-template.md`, `checklists/quality-gates.md`.
- **Quando usar:** em todo ADR — impede decisões baseadas só em moda ou preferência sem critério.

## Confirmation (Como Verificar)
- **O que é:** seção do MADR v4.0.0 que responde: *"como vou confirmar (por teste automático, checagem ou revisão) que esta decisão continua sendo respeitada?"*. No template v0.2 o bloco aparece como **Como Verificar (Confirmation)**.
- **Exemplo:** "teste de integração falha se um endpoint privado responder sem login".
- **Onde aparece no kit:** `docs/adr/0000-template.md`, `checklists/quality-gates.md`.
- **Quando usar:** em todo ADR, mesmo que seja só uma checagem simples.

## ASR
- **O que é:** *Architecturally Significant Requirement* — requisito que realmente **muda o desenho técnico** do sistema (o resto não impacta a arquitetura).
- **Exemplo:** "precisar funcionar offline no celular" muda tudo; "mudar o texto do rodapé" não é ASR.
- **Onde aparece no kit:** `docs/04-ARCHITECTURE.md`.
- **Quando usar:** ao preencher os RNFs da Etapa 2/5.

## RNF (Requisitos Não Funcionais de Sobrevivência)
- **O que é:** restrições de **como** o sistema precisa operar (custo, segurança, tempo de resposta, backup, facilidade de manutenção) — não *o que* ele faz. "De sobrevivência" significa focar no que realmente dói num projeto solo, não inventar escala de gigante.
- **Exemplo:** "custo mensal ≤ R$ 100" em vez de "suportar 10 milhões de usuários simultâneos".
- **Onde aparece no kit:** `docs/04-ARCHITECTURE.md`, `docs/adr/0000-template.md`, `checklists/quality-gates.md`.
- **Quando usar:** Nível 2 e 3 (`RNF-01` a `RNF-05` já vêm sugeridos como base).

## arc42 Q42
- **O que é:** catálogo aberto do projeto *arc42* que ensina a escrever RNFs de forma testável no formato **Estímulo → Métrica** (em vez de adjetivos vagos).
- **Exemplo:** *Estímulo:* falha do banco. *Métrica:* restaurar backup em até 2 horas.
- **Onde aparece no kit:** `PLAYBOOK.md` (créditos); `docs/04-ARCHITECTURE.md` apresenta as metas diretamente como *Condição → Meta Verificável*.
- **Quando usar:** toda vez que preencher a tabela de RNFs.

## Categorias ISO/IEC 25010:2023 usadas no template
- **Security (Segurança):** proteger dados e impedir acesso indevido.
- **Reliability (Confiabilidade):** funcionar sem cair e conseguir recuperar se algo quebrar (ex.: backups).
- **Performance Efficiency (Eficiência de Desempenho):** usar tempo e recursos dentro de limites aceitáveis.
- **Maintainability (Manutenibilidade):** facilidade de entender, testar e alterar o código no futuro.
- **Onde aparecem no kit:** `PLAYBOOK.md` (referência formal); em `docs/04-ARCHITECTURE.md` os rótulos aparecem em português simples (*Segurança*, *Confiabilidade*, *Desempenho*, *Manutenção*).

## Runbook Mínimo
- **O que é:** bloco curto de operação pós-deploy para não travar quando precisar publicar, restaurar backup ou investigar falha semanas depois.
- **Exemplo:** onde roda o deploy, nomes das variáveis de ambiente obrigatórias (sem valores secretos), comando de restore do backup + data do último teste e limite de alerta mensal de custo.
- **Onde aparece no kit:** `docs/04-ARCHITECTURE.md` (seção *Operação e Runbook Mínimo*).
- **Quando usar:** preencha antes do primeiro deploy e atualize sempre que mudar infraestrutura ou backup.

## LGPD
- **O que é:** *Lei Geral de Proteção de Dados* (lei brasileira) — regras sobre coleta, armazenamento, segurança e exclusão de dados pessoais (CPF, e-mail, telefone etc.).
- **Exemplo:** não guardar senha em texto puro nem expor dados pessoais de um cliente para outro.
- **Onde aparece no kit:** `docs/01-VISION.md`, `docs/04-ARCHITECTURE.md`, `PLAYBOOK.md`.
- **Quando usar:** sempre que o projeto armazenar dados de pessoas reais.

## RPO e RTO
- **O que é:** duas metas de backup e recuperação:
  - **RPO (*Recovery Point Objective*):** quanto tempo de dados você aceita **perder** se o banco quebrar (ex.: `RPO ≤ 24 h` = backup diário; se quebrar às 15h, perde no máximo o que entrou desde ontem).
  - **RTO (*Recovery Time Objective*):** quanto tempo você aceita ficar **fora do ar** até restaurar tudo (ex.: `RTO ≤ 2 h` = volta a operar em até 2 horas).
- **Onde aparece no kit:** `docs/04-ARCHITECTURE.md`, `PLAYBOOK.md`.
- **Quando usar:** em qualquer projeto com dados que você não pode simplesmente perder.

## p95
- **O que é:** *percentil 95* do tempo de resposta — significa que **95% das requisições** respondem até aquele tempo (ignorando os 5% mais lentos fora da curva).
- **Exemplo:** `p95 ≤ 500 ms` = de cada 100 acessos, pelo menos 95 respondem em até meio segundo.
- **Onde aparece no kit:** `docs/04-ARCHITECTURE.md`.
- **Quando usar:** mais realista do que olhar apenas a média, que esconde lentidões.

## HTTP 401 vs. 403
- **O que é:** códigos padrão da web para acesso negado: **401 (*Unauthorized*)** = você **não se identificou** (sem login ou sessão inválida); **403 (*Forbidden*)** = você está logado, mas **não tem permissão** para acessar aquele recurso.
- **Exemplo:** tentar ver a fatura de outra pessoa deve retornar 403 (ou 404).
- **Onde aparece no kit:** `docs/04-ARCHITECTURE.md`.
- **Quando usar:** ao definir segurança básica da API.

## OpenAPI v3.1/3.2 e AsyncAPI v3.x
- **O que é:** formatos padrão (em YAML ou JSON) para descrever o "cardápio" de comunicação de um sistema: **OpenAPI** descreve APIs HTTP/REST (endereços, entradas e saídas síncronas); **AsyncAPI** descreve mensagens/eventos assíncronos (filas, Kafka, webhooks). *(Nota: `HTTP/RPC` é chamada direta que espera resposta na hora.)*
- **Exemplo:** documentar `POST /pedidos` com campos obrigatórios e código de erro em um arquivo `openapi.yaml`.
- **Onde aparece no kit:** `docs/04-ARCHITECTURE.md`, `docs/specs/_template-feature.md`, `PLAYBOOK.md`.
- **Quando usar:** quando seu backend for consumido por outra aplicação, frontend separado ou cliente externo.

## Mermaid
- **O que é:** linguagem de texto simples que desenha diagramas automaticamente dentro de arquivos Markdown no GitHub.
- **Exemplo:** o fluxograma das 6 etapas no `README.md` e o diagrama de módulos em `docs/04-ARCHITECTURE.md` são feitos em Mermaid — sem precisar de Canva ou Draw.io.
- **Onde aparece no kit:** `README.md`, `docs/04-ARCHITECTURE.md`.
- **Quando usar:** sempre que quiser um diagrama leve que fique versionado no Git.
