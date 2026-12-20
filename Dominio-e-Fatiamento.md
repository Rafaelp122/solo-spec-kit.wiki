# Domínio e Fatiamento

Termos para entender o negócio de verdade (mesmo trabalhando sozinho), conversar com clientes sem cair em armadilhas e dividir trabalho em entregas pequenas.

## DDD
- **O que é:** *Domain-Driven Design* — forma de projetar sistemas partindo do **problema e do vocabulário do negócio**, não das tabelas do banco. O **DDD estratégico** (foco deste kit) trata de nomes e fronteiras entre módulos; o **DDD tático** trata de padrões de código (ficou fora da v0.2).
- **Exemplo:** separar "Cobrança" de "Catálogo" porque têm regras e significados diferentes, mesmo antes de escolher a linguagem de programação.
- **Onde aparece no kit:** `PLAYBOOK.md`, `docs/02-GLOSSARY.md`.
- **Quando usar:** sempre que o projeto tiver regras de negócio além de um cadastro simples.

## Linguagem Ubíqua
- **O que é:** vocabulário único e combinado entre você, o cliente, os documentos e o código — sem chamar a mesma coisa por três nomes diferentes.
- **Exemplo:** se o negócio chama de "assinatura", não chame de `plano` no banco, `contrato` na API e `mensalidade` na tela.
- **Onde aparece no kit:** `docs/02-GLOSSARY.md`, `README.md`.
- **Quando usar:** Nível 2 e 3, mantida viva durante todo o projeto.

## Colisão Semântica
- **O que é:** quando a **mesma palavra** significa coisas diferentes em áreas diferentes do negócio.
- **Exemplo:** para o Comercial, "Cliente" é qualquer pessoa que pediu orçamento; para a Cobrança, "Cliente" é só quem tem assinatura paga ativa.
- **Onde aparece no kit:** `docs/02-GLOSSARY.md`.
- **Quando usar:** crie uma linha por contexto no glossário sempre que notar esse conflito.

## Bounded Context / Bounded Context Canvas
- **O que é:** *Contexto Delimitado* — uma fronteira clara dentro da qual os termos e regras têm um único sentido. O *Bounded Context Canvas* (DDD Crew) é uma folha de 1 página para resumir propósito, entradas, saídas, vocabulário e regras dessa fronteira.
- **Exemplo:** dentro de `Faturamento`, `Pedido` significa algo a cobrar; dentro de `Logística`, `Pedido` é uma caixa a entregar.
- **Onde aparece no kit:** `PLAYBOOK.md`, `docs/04-ARCHITECTURE.md`.
- **Quando usar:** quando seu sistema começar a crescer e misturar responsabilidades.

## Contextive
- **O que é:** ferramenta aberta que guarda o glossário por contexto em arquivos YAML no repositório e mostra definições enquanto você escreve código no editor (IDE).
- **Exemplo:** passar o mouse em `Cliente` no VS Code e ver a definição exata daquele módulo.
- **Onde aparece no kit:** `PLAYBOOK.md` (referenciado discretamente em `docs/02-GLOSSARY.md`).
- **Quando usar:** opcional — só se o projeto crescer e o Markdown deixar de bastar.

## EventStorming
- **O que é:** técnica visual (Alberto Brandolini) de mapear um processo em linha do tempo usando "eventos" no passado (ex.: `PedidoPago`, `NotaEmitida`) para revelar gargalos, regras e exceções.
- **Exemplo:** colar post-its (no papel ou Excalidraw) na ordem em que os fatos acontecem até encontrar casos esquecidos como "e se o pagamento for estornado?".
- **Onde aparece no kit:** `PLAYBOOK.md`.
- **Quando usar:** ótimo na Etapa 2 para desenhar fluxos com muitas etapas.

## Domain Storytelling
- **O que é:** técnica visual simples onde alguém narra um caso real passo a passo e você desenha atores, ações numeradas e objetos (ex.: *"1. Vendedor cria pedido → 2. Financeiro aprova"*).
- **Exemplo:** fazer um rabisco no papel enquanto um cliente conta como fecha uma venda.
- **Onde aparece no kit:** `PLAYBOOK.md`.
- **Quando usar:** mais fácil que EventStorming para conversar com pessoas não técnicas.

## Fatia Vertical
- **O que é:** *Vertical Slice* — entrega pequena (1 a 3 dias) que atravessa **todas** as camadas necessárias (dados + regra + interface/API + teste) e entrega algo observável de ponta a ponta.
- **Exemplo:** em vez de passar uma semana "só criando todas as tabelas do banco", entregar "cadastrar 1 despesa e vê-la listada".
- **Onde aparece no kit:** `docs/03-ROADMAP.md`, `.github/ISSUE_TEMPLATE/vertical-slice.yml`, `checklists/quality-gates.md`.
- **Quando usar:** sempre! Permite testar valor cedo e evita código inacabado.

## Spike
- **O que é:** investigação curta e com limite rígido de tempo (*timebox*) feita apenas para responder uma dúvida técnica ou de negócio — não para entregar código de produção.
- **Exemplo:** "gastar 3 horas testando se a biblioteca X lê o PDF da nota fiscal corretamente; sair com um sim/não ou um ADR".
- **Onde aparece no kit:** `.github/ISSUE_TEMPLATE/spike.yml`, `docs/03-ROADMAP.md`, `README.md`.
- **Quando usar:** quando uma incerteza impedir você de estimar ou escolher o caminho.

## SPIDR
- **O que é:** cinco jeitos práticos (Mike Cohn) de quebrar uma entrega grande em fatias menores:
  - **S — Spike:** separar uma investigação rápida primeiro.
  - **P — Paths (Caminhos):** fazer só o caminho principal antes dos alternativos.
  - **I — Interfaces:** começar com tela ou CLI simples antes de polir.
  - **D — Data (Dados):** suportar 1 tipo/fonte de dados antes de todos.
  - **R — Rules (Regras):** entregar a regra básica primeiro e somar exceções depois.
- **Exemplo:** "pagamentos" está grande → quebre em *Data* (só Pix na fatia 1, cartão depois).
- **Onde aparece no kit:** `docs/03-ROADMAP.md`, `.github/ISSUE_TEMPLATE/vertical-slice.yml`, `PLAYBOOK.md`.
- **Quando usar:** toda vez que uma fatia parecer levar mais de 3 dias.

## INVEST (e SMART)
- **O que é:** checklist rápido (Bill Wake) para checar se uma fatia vertical está bem recortada: **I**ndependente, **N**egociável, **V**aliosa, **E**stimável, **S**mall/Scalable (pequena ou expansível) e **T**estável. (*SMART* é o equivalente para tarefas menores: específica, mensurável, alcançável, relevante e com prazo.)
- **Exemplo:** "criar banco de dados" **não** é *Valuable* para o usuário sozinho — falta ligar num fluxo observável.
- **Onde aparece no kit:** `checklists/quality-gates.md`, `.github/ISSUE_TEMPLATE/vertical-slice.yml`, `PLAYBOOK.md`.
- **Quando usar:** antes de puxar uma fatia para implementar (Gate 3).

## Heurística 80/20
- **O que é:** regra prática (popularizada no guia da *Humanizing Work*) de separar os ~20% do esforço que entregam ~80% do valor real e deixar o resto para depois (ou cortar).
- **Exemplo:** um filtro simples por data resolve 80% do uso de um relatório sem precisar de um construtor de consultas avançado.
- **Onde aparece no kit:** `PLAYBOOK.md`.
- **Quando usar:** ao definir a linha de corte do MVP.

## The Mom Test
- **O que é:** conjunto de regras anti-viés (Rob Fitzpatrick) para entrevistar clientes sem induzir respostas otimistas demais — pergunte sobre **fatos passados**, não opiniões futuras hipotéticas.
- **Exemplo:** não pergunte *"você usaria meu app?"* (todo mundo diz sim para ser educado); pergunte *"qual foi a última vez que esse problema aconteceu e como você resolveu?"*.
- **Onde aparece no kit:** `PLAYBOOK.md` (créditos do método); `docs/discovery/interview-script.md` aplica o roteiro em português simples.
- **Quando usar:** Nível 3, sempre que conversar com cliente ou usuários reais.

## NN/g
- **O que é:** *Nielsen Norman Group* — organização referência mundial em pesquisa de usabilidade e entrevistas com usuários (base do roteiro estruturado do kit).
- **Exemplo:** estrutura aquecimento → perguntas abertas sobre eventos passados → aprofundamentos sem induzir resposta.
- **Onde aparece no kit:** `PLAYBOOK.md` (créditos do método); `docs/discovery/interview-script.md` aplica o roteiro em português simples.
- **Quando usar:** guia de referência para entrevistas (Nível 3).

## Contextual Inquiry / Shadowing
- **O que é:** *investigação contextual* ou observação acompanhada — sentar junto (ou assistir compartilhando tela) enquanto a pessoa realiza a tarefa real no dia a dia, fazendo perguntas curtas na hora.
- **Exemplo:** assistir a analista fechar o caixa em vez de apenas ouvir ela contar numa reunião.
- **Onde aparece no kit:** `PLAYBOOK.md` (créditos do método); `docs/discovery/interview-script.md` aplica o roteiro em português simples.
- **Quando usar:** Nível 3 — revela detalhes que a pessoa esquece de contar.

## Workaround
- **O que é:** "gambiarra" ou contorno manual que o usuário faz hoje porque o sistema atual não resolve o problema.
- **Exemplo:** exportar CSV do ERP toda sexta, abrir no Excel, apagar 3 colunas e mandar por WhatsApp.
- **Onde aparece no kit:** `PLAYBOOK.md` (créditos); `docs/discovery/interview-script.md` traz o checklist prático de observação.
- **Quando usar:** durante observações — workarounds são ouro para descobrir requisitos reais.

## Brownfield e Feature Parity
- **O que é:** **Brownfield** é um sistema já existente/legado (o oposto de *greenfield*, que começa do zero). **Feature Parity** é a armadilha de copiar 100% das funções antigas sem questionar se ainda servem.
- **Exemplo:** antes de migrar um relatório antigo de 2015, confirme com o usuário se alguém ainda lê aquela aba.
- **Onde aparece no kit:** `PLAYBOOK.md` (inclui seção *Adoção em Projeto Existente — Brownfield*, sem rodar `init-*` nem sobrescrever o `README.md`).
- **Quando usar:** ao refazer ou substituir um sistema/planilha já em uso.
