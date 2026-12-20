# Fundamentos e Escopo

Termos usados para planejar um projeto solo sem cair em documentação infinita nem perder o foco da primeira entrega.

## Docs-as-Code
- **O que é:** guardar a documentação em arquivos de texto simples (Markdown, YAML, CSV) dentro do próprio repositório Git, junto do código.
- **Exemplo:** em vez de escrever regras num Google Docs solto que ninguém abre, você salva `docs/01-VISION.md` e atualiza no mesmo commit em que muda o código.
- **Onde aparece no kit:** `README.md`, todo o repositório.
- **Quando usar:** sempre — evita que documentação e sistema fiquem em versões diferentes.

## Template Repository
- **O que é:** repositório no GitHub configurado como molde; clicar em **"Use this template"** cria um projeto novo já com todos os arquivos da branch `main`, sem histórico antigo.
- **Exemplo:** você cria `meu-saas` em 1 clique copiando a estrutura do `solo-spec-kit`.
- **Onde aparece no kit:** `README.md`.
- **Quando usar:** no início de cada projeto novo.

## Timebox
- **O que é:** limite rígido de tempo reservado para uma tarefa; quando o relógio zera, você para e decide com o que tem.
- **Exemplo:** "vou gastar no máximo 45 minutos preenchendo a visão e depois paro".
- **Onde aparece no kit:** `PLAYBOOK.md`, `docs/01-VISION.md`, `.github/ISSUE_TEMPLATE/spike.yml`.
- **Quando usar:** sempre que houver risco de procrastinar planejando ou pesquisando.

## Scope Creep
- **O que é:** crescimento descontrolado do projeto por adicionar "só mais uma coisinha" no meio do caminho.
- **Exemplo:** você ia fazer um controle simples de gastos e termina tentando criar app mobile, gráficos em 3D e login social antes de lançar.
- **Onde aparece no kit:** `PLAYBOOK.md`, `docs/01-VISION.md`, `docs/03-ROADMAP.md`.
- **Quando usar:** conheça o termo para barrar ideias extras mandando-as para o *Icebox* ou *Non-Goals*.

## Overengineering
- **O que é:** *engenharia excessiva precoce* — construir uma solução super complexa para um problema que ainda não existe (ou pode nem existir).
- **Exemplo:** montar microsserviços e Kubernetes para um projeto que ainda tem 3 usuários.
- **Onde aparece no kit:** `PLAYBOOK.md`.
- **Quando usar:** como alerta para simplificar antes de codificar.

## Amnésia Arquitetural
- **O que é:** voltar ao próprio código meses depois e não lembrar por que uma regra estranha ou escolha técnica existe.
- **Exemplo:** você olha uma taxa fixa de `2,5%` ou um banco escolhido às pressas e fica com medo de mexer porque não sabe o motivo.
- **Onde aparece no kit:** `PLAYBOOK.md`, `docs/adr/README.md`.
- **Quando usar:** é o problema que os ADRs e o Glossário resolvem.

## Non-Goals
- **O que é:** lista explícita do que o projeto **não** vai fazer na versão atual (também chamada de *Fora da v1*).
- **Exemplo:** "não teremos app nativo Android/iOS na v1; o site responsivo basta".
- **Onde aparece no kit:** `docs/01-VISION.md`, `README.md`.
- **Quando usar:** em todo projeto — funciona como contrato contra si mesmo (ou com o cliente).

## Baseline
- **O que é:** fotografia da situação **atual**, antes do seu projeto existir, usada para medir se houve melhora real.
- **Exemplo:** "hoje o fechamento leva 4 horas em planilhas" (baseline) → "meta da v1: até 15 minutos".
- **Onde aparece no kit:** `docs/01-VISION.md`.
- **Quando usar:** sempre que escrever critérios de sucesso.

## Critério de Sucesso / Fit Criterion
- **O que é:** número ou condição objetiva que prova se o projeto atingiu o objetivo (no método *Volere*, todo requisito tem um *Fit Criterion* mensurável).
- **Exemplo:** em vez de "o relatório precisa ser rápido", escreva "gerar o PDF de 100 páginas em até 10 segundos".
- **Onde aparece no kit:** `docs/01-VISION.md` (linguagem direta), `PLAYBOOK.md` (referência teórica *Volere*).
- **Quando usar:** na Etapa 1 para metas e na Etapa 4/5 para requisitos.

## Blastoff
- **O que é:** etapa inicial rápida do método *Volere* para validar se o projeto vale a pena: propósito mensurável, quem usa, restrições e limites.
- **Exemplo:** uma página curta respondendo "qual dor?", "quem sofre?", "quanto tempo/dinheiro tenho?".
- **Onde aparece no kit:** `PLAYBOOK.md`.
- **Quando usar:** só no começo do projeto (Etapa 1).

## PRD
- **O que é:** *Product Requirements Document* — documento enxuto que resume **o quê** construir e **por quê** (problema, público, escopo, métricas e *Non-Goals*), sem entrar em código. (O kit se inspira no modelo minimalista da *Topicary*.)
- **Exemplo:** o arquivo `docs/01-VISION.md` cumpre o papel de um PRD compacto de 1 página.
- **Onde aparece no kit:** `PLAYBOOK.md`, `docs/01-VISION.md`.
- **Quando usar:** ao iniciar qualquer produto ou projeto de portfólio.

## Lean Inception / ENFN
- **O que é:** *Lean Inception* é um método brasileiro (Paulo Caroli) para alinhar um produto mínimo em poucos dias; **ENFN** é a matriz **É / Não É / Faz / Não Faz** usada nele.
- **Exemplo:** "É: um agendador simples para barbearia. Não é: um ERP financeiro completo. Faz: marcar horário. Não faz: emitir nota fiscal."
- **Onde aparece no kit:** `PLAYBOOK.md` (créditos do método); `docs/01-VISION.md` aplica a matriz diretamente em português simples.
- **Quando usar:** excelente quando a ideia ainda está nebulosa — solo, leva 10 minutos.

## MVP
- **O que é:** *Minimum Viable Product* — a menor versão realmente utilizável do produto capaz de resolver a dor principal e validar se a ideia funciona.
- **Exemplo:** em vez de construir cadastro, cupom, programa de pontos e chat, lançar só o fluxo essencial que já entrega valor ao usuário.
- **Onde aparece no kit:** `README.md`, `docs/03-ROADMAP.md`, `PLAYBOOK.md`.
- **Quando usar:** sempre na Etapa 3 para definir o que sai primeiro.

## Walking Skeleton
- **O que é:** "esqueleto que anda" — a primeira versão minúscula que já atravessa todas as camadas (tela → lógica → banco → resposta) funcionando de verdade, mesmo sem recursos extras.
- **Exemplo:** um formulário feio que já salva 1 pedido real no banco e mostra na tela de confirmação.
- **Onde aparece no kit:** `docs/03-ROADMAP.md`, `PLAYBOOK.md`.
- **Quando usar:** como primeiras fatias do MVP para provar que a base funciona cedo.

## Backbone
- **O que é:** *Espinha Dorsal* — sequência horizontal das grandes etapas que o usuário percorre do começo ao fim do processo.
- **Exemplo:** numa loja virtual: `1. Buscar produto → 2. Colocar no carrinho → 3. Pagar → 4. Acompanhar entrega`.
- **Onde aparece no kit:** `docs/03-ROADMAP.md`.
- **Quando usar:** antes de listar funcionalidades, para não esquecer nenhuma parte da jornada.

## User Story Mapping
- **O que é:** técnica visual (Jeff Patton) que coloca a *Espinha Dorsal* na horizontal e as entregas/variações embaixo, separando o MVP do resto com uma linha de corte.
- **Exemplo:** a tabela de `docs/03-ROADMAP.md` é a versão textual simples de um Story Map — **sem coluna `Status`** (o status de execução vive exclusivamente nas GitHub Issues para evitar duplicação).
- **Onde aparece no kit:** `docs/03-ROADMAP.md`, `PLAYBOOK.md`.
- **Quando usar:** Nível 2 e 3, para enxergar o produto inteiro antes de sair codificando.

## Icebox
- **O que é:** "geladeira" / estacionamento onde você guarda ideias boas que **não** entram na versão atual.
- **Exemplo:** "modo escuro" e "exportar para Excel" vão para o Icebox para não atrasar o lançamento.
- **Onde aparece no kit:** `docs/03-ROADMAP.md`, `PLAYBOOK.md`.
- **Quando usar:** toda vez que surgir uma ideia empolgante no meio do desenvolvimento.

## Riscos e Premissas
- **O que é:** **Premissa** é algo que você está assumindo como verdade sem ter provado ainda; **Risco** é algo que pode dar errado e atrapalhar o projeto.
- **Exemplo:** Premissa: "a API do banco libera dados gratuitamente". Risco: "ela exigir aprovação comercial de 30 dias".
- **Onde aparece no kit:** `docs/01-VISION.md`, `.github/ISSUE_TEMPLATE/spike.yml`.
- **Quando usar:** na Etapa 1 — se uma premissa for crítica, teste cedo com um *Spike*.

## Quality Gate
- **O que é:** *Portão de Qualidade* — lista curta de checagens binárias (sim ou não) antes de avançar para a próxima etapa.
- **Exemplo:** "Gate 1 só passa se existir pelo menos 1 critério mensurável e uma lista de Non-Goals."
- **Onde aparece no kit:** `checklists/quality-gates.md`, `PLAYBOOK.md`.
- **Quando usar:** para evitar pular etapas essenciais ou ficar perfeccionista demais (passou no checklist, segue!).

## CI/CD
- **O que é:** *Continuous Integration / Continuous Delivery* — automações que rodam testes e publicam o sistema automaticamente quando você envia código para o GitHub.
- **Exemplo:** rodar os testes toda vez que alguém abre um *Pull Request*.
- **Onde aparece no kit:** `README.md` (na v0.2, o kit inclui validação local leve via `just check`, mas mantém pipelines complexas de CI/CD fora do escopo).
- **Quando usar:** quando seu projeto já tiver código e testes rodando; não é obrigatório para começar a documentar.
