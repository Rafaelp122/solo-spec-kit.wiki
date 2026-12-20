# Dados, BI e Contratos

Termos do módulo opcional `docs/data/`. Se o seu projeto for apenas um app/site sem pipeline de dados ou relatórios gerenciais, pode apagar essa pasta e pular esta página!

## BI
- **O que é:** *Business Intelligence* — relatórios, painéis (*dashboards*) e análises para ajudar pessoas a tomar decisões com base em dados históricos.
- **Exemplo:** painel mensal mostrando vendas por canal, cancelamentos e margem.
- **Onde aparece no kit:** `docs/data/bus-matrix.md`, `docs/discovery/interview-script.md`, `README.md`.
- **Quando usar:** Nível 3, quando o objetivo do projeto é análise/relatórios.

## DW
- **O que é:** *Data Warehouse* — banco de dados organizado especificamente para **consultas e relatórios** (juntando dados de vários sistemas), separado do banco do app do dia a dia.
- **Exemplo:** juntar pedidos do site + pagamentos + planilhas de marketing num único lugar para analisar vendas.
- **Onde aparece no kit:** `README.md`, `PLAYBOOK.md`.
- **Quando usar:** projetos de engenharia de dados/analytics.

## ETL / ELT e Lote (Batch)
- **O que é:** processos que levam dados da origem para o destino: **E**xtract (extrair), **T**ransform (limpar/recalcular) e **L**oad (carregar). No *ETL* você transforma antes de salvar; no *ELT* carrega primeiro e transforma dentro do destino. **Lote (Batch)** significa rodar em horários marcados (ex.: 1× por dia) em vez de tempo real.
- **Exemplo:** todo dia às 03h, puxar pedidos do sistema de vendas, corrigir datas e salvar no DW.
- **Onde aparece no kit:** `docs/04-ARCHITECTURE.md`, `README.md`, `PLAYBOOK.md`.
- **Quando usar:** Nível 3, sempre que mover dados entre sistemas.

## ERP
- **O que é:** *Enterprise Resource Planning* — sistema central de gestão de uma empresa (vendas, estoque, financeiro, fiscal).
- **Exemplo:** origem típica de onde você extrai pedidos para um pipeline de dados.
- **Onde aparece no kit:** `docs/04-ARCHITECTURE.md`, `docs/data/sttm-template.csv`.
- **Quando usar:** citado como exemplo comum de sistema de origem.

## Data Profiling
- **O que é:** inspecionar os **dados reais** da origem antes de escrever regras — checar nulos, duplicados, datas em formato estranho, valores negativos ou códigos inesperados.
- **Exemplo:** descobrir que 12% da coluna `cpf` está vazia ou com `"000"` antes de prometer que ela é obrigatória.
- **Onde aparece no kit:** `docs/data/bus-matrix.md`, `PLAYBOOK.md`.
- **Quando usar:** sempre! Nunca confie apenas no que alguém *acha* que existe na tabela de origem.

## Kimball Bus Matrix e Design Tip #110
- **O que é:** **Matriz Bus** (Ralph Kimball) é uma tabela que cruza **processos de negócio** (linhas) com **dimensões compartilhadas** (colunas) para planejar um DW em pedaços consistentes. O **Design Tip #110** (Margy Ross) resume boas práticas de entrevistas de BI: pergunte sobre **decisões de negócio**, nunca peça "uma lista de campos".
- **Exemplo:** em vez de perguntar *"quais colunas você quer?"*, pergunte *"que decisão você toma quando olha esse número?"*.
- **Onde aparece no kit:** `PLAYBOOK.md` (créditos do método); `docs/data/bus-matrix.md` e `docs/discovery/interview-script.md` aplicam diretamente em português simples.
- **Quando usar:** no início de projetos de DW/BI.

## Tabela Fato
- **O que é:** tabela (normalmente prefixada com `fct_*`) que guarda os **números/eventos mensuráveis** de um processo (ex.: valor, quantidade, data do evento).
- **Exemplo:** `fct_pedidos` guarda cada venda com valor líquido, desconto e data.
- **Onde aparece no kit:** `docs/data/bus-matrix.md`, `docs/data/sttm-template.csv`, `docs/data/data-contract-template.yaml`.
- **Quando usar:** modelagem dimensional de BI/DW.

## Dimensão Conformada
- **O que é:** tabela de **contexto/filtro** (normalmente `dim_*` — quem, o quê, onde, quando) compartilhada com o **mesmo significado e chaves** em várias tabelas fato.
- **Exemplo:** `dim_cliente` e `dim_tempo` usadas tanto em `fct_pedidos` quanto em `fct_chamados`, garantindo que "mês" e "cliente" batam nos dois relatórios.
- **Onde aparece no kit:** `docs/data/bus-matrix.md` (`fct_pedidos` = 1 pedido consolidado), alinhado ao STTM e ao contrato ODCS.
- **Quando usar:** para evitar relatórios com totais que nunca fecham entre áreas.

## Grão (*Grain*)
- **O que é:** o que **exatamente uma linha** da tabela (ou cálculo) representa.
- **Exemplo:** em `fct_pedidos`, faz diferença enorme se 1 linha é *"1 pedido inteiro"* ou *"1 item dentro do pedido"* — somar o valor do pedido no grão de item duplica a receita!
- **Onde aparece no kit:** `docs/data/bus-matrix.md` (`fct_pedidos` = 1 pedido consolidado), alinhado ao STTM e ao contrato ODCS.
- **Quando usar:** obrigatório declarar antes de criar qualquer tabela fato ou KPI.

## KPI (e os 4 tipos)
- **O que é:** *Key Performance Indicator* — indicador-chave usado para avaliar desempenho e tomar decisão. Tipos no template:
  - **Simples:** soma ou contagem direta (ex.: total de pedidos pagos).
  - **Derivada:** conta combinando métricas (ex.: lucro = receita − custo).
  - **Razão:** divisão entre duas métricas (ex.: ticket médio = receita / pedidos).
  - **Cumulativa:** acumulada num período (ex.: receita acumulada nos últimos 12 meses).
- **Onde aparece no kit:** `docs/data/bus-matrix.md`, `docs/discovery/interview-script.md`, `README.md`.
- **Quando usar:** para evitar que Vendas e Financeiro apresentem dois valores diferentes para "Receita".

## MetricFlow
- **O que é:** motor aberto (usado na camada semântica do `dbt`) que define fórmulas de KPIs em arquivos YAML versionados no Git, garantindo uma única fonte de verdade.
- **Exemplo:** o bloco de ficha de KPI em `docs/data/bus-matrix.md` segue a mesma lógica do MetricFlow sem obrigar a instalar o dbt.
- **Onde aparece no kit:** `PLAYBOOK.md` (referência de camada semântica); `docs/data/bus-matrix.md` traz a ficha de KPI em português simples.
- **Quando usar:** quando houver risco de divergência de métricas entre painéis e planilhas.

## Regra de Borda
- **O que é:** o que fazer nos casos chatos ou raros que costumam gerar números errados.
- **Exemplo:** "valor nulo vira `0`?", "qual fuso horário (`America/Sao_Paulo` ou UTC)?", "estorno desconta no mês da venda ou no mês do estorno?".
- **Onde aparece no kit:** `docs/data/bus-matrix.md`, `docs/specs/_template-feature.md`.
- **Quando usar:** sempre que definir um KPI ou regra de cálculo.

## STTM e Example In / Example Out
- **O que é:** *Source-to-Target Mapping* — tabela que mapeia cada coluna do **destino** (de onde vem na origem, regra de transformação, valor se nulo e responsável). **Começa sempre pelo destino** para não esquecer campos obrigatórios. **Example In / Example Out** mostra um dado real antes e depois da regra.
- **Exemplo:** `example_in = 15990` (centavos) → regra `/ 100.0` → `example_out = 159.90` (reais).
- **Onde aparece no kit:** `docs/data/sttm-template.csv` (com as 4 colunas completas de `fct_pedidos`, sem `default_if_null` contradizendo o contrato), `checklists/quality-gates.md`, `PLAYBOOK.md`.
- **Quando usar:** Nível 3, em migrações e pipelines ETL/ELT.

## RFC 4180
- **O que é:** padrão técnico oficial de arquivos **CSV** (como usar vírgulas, quebras de linha e aspas).
- **Exemplo:** um texto que contém vírgula (como `"DECIMAL(12,2)"`) precisa ficar entre aspas duplas para não quebrar a tabela em colunas extras.
- **Onde aparece no kit:** usado na validação de `docs/data/sttm-template.csv`.
- **Quando usar:** sempre que editar CSV na mão.

## ODCS v3.2.0 (`SLA`, *freshness/latency*, *availability*, *deprecated*)
- **O que é:** *Open Data Contract Standard* (mantido pelo projeto Bitol na Linux Foundation) — padrão aberto em YAML que formaliza o "contrato" de uma tabela: dono (`team`), colunas (`schema`), testes de qualidade (`quality`) e **SLA** (*Service Level Agreement* — acordos de serviço):
  - **`latency` / *freshness*:** atraso máximo aceitável dos dados (ex.: atualizados em até 24h).
  - **`availability`:** percentual de tempo em que o dataset está disponível (ex.: `99.5%`).
  - **Regras por coluna:** declare checagens como `nullValues` e `invalidValues` (com `arguments.validValues`) **dentro de `schema[].properties[].quality[]`** — não use `column:` no nível da tabela (`schema[].quality[]` fica para regras SQL da tabela inteira).
  - **Validação local:** `just check` valida as regras estruturais offline e executa `datacontract lint` automaticamente se a CLI estiver instalada (`just check --strict-odcs` exige a CLI).
  - ***Deprecated* (descontinuado):** aviso de que um padrão/campo antigo não deve mais ser usado — a antiga *Data Contract Specification* (`datacontract-specification.com`) foi oficialmente descontinuada em favor do `ODCS v3.2.0`.
- **Onde aparece no kit:** `docs/data/data-contract-template.yaml`, `docs/04-ARCHITECTURE.md`, `checklists/quality-gates.md`, `PLAYBOOK.md`.
- **Quando usar:** Nível 3, sempre que outra pessoa ou relatório depender de uma tabela sua.

## OpenLineage
- **O que é:** padrão aberto que registra a "árvore genealógica" (*linhagem*) real dos dados durante a execução — quais jobs leram quais tabelas para gerar outra.
- **Exemplo:** se `orders` mudar na origem, a linhagem mostra automaticamente quais painéis vão quebrar.
- **Onde aparece no kit:** `PLAYBOOK.md` (seção de Referências Curadas).
- **Quando usar:** apenas quando você tiver vários pipelines encadeados em produção.
