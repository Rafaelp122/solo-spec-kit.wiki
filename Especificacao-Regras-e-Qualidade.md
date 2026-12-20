# Especificação, Regras e Qualidade

Termos usados para escrever exatamente o que o sistema deve fazer, sem ambiguidade e sem criar manuais gigantes.

## Spec-Driven vs. Living Documentation
- **O que é:** **Spec-Driven** (orientado a contrato) define regras e formatos *antes* de codificar nas fronteiras externas (APIs, dados, leis); **Living Documentation** (documentação viva) mantém glossário e exemplos atualizados junto do código e validados por testes.
- **Exemplo:** o contrato da API fica fechado antes de integrar com outro sistema, enquanto os cenários de negócio viram testes automáticos que nunca mentem.
- **Onde aparece no kit:** `PLAYBOOK.md`.
- **Quando usar:** ambos andam juntos — contrato firme fora, exemplos vivos dentro.

## Just-in-Time
- **O que é:** especificar **apenas** a fatia que você vai codificar agora, em vez de detalhar o sistema inteiro meses antes.
- **Exemplo:** só crie `docs/specs/calculo-frete.md` na semana em que for programar o frete.
- **Onde aparece no kit:** `docs/specs/_template-feature.md`, `PLAYBOOK.md`, `README.md`.
- **Quando usar:** sempre na Etapa 4 — evita jogar trabalho fora quando o escopo muda.

## Example Mapping
- **O que é:** técnica simples (Matt Wynne) que organiza uma funcionalidade em 4 tipos de "cartões": **Amarelo** (história/fatia), **Azul** (regras), **Verde** (exemplos concretos) e **Vermelho** (perguntas sem resposta).
- **Exemplo:** antes de programar desconto, liste a regra (azul), 2 exemplos com números reais (verde) e uma dúvida como "vale com frete grátis?" (vermelho).
- **Onde aparece no kit:** `PLAYBOOK.md` (créditos); `docs/specs/_template-feature.md` traz a lista *Perguntas em Aberto* diretamente em PT-BR.
- **Quando usar:** quando a fatia tiver regras fáceis de interpretar errado. Muitos cartões vermelhos = não comece a codificar ainda!

## BDD
- **O que é:** *Behavior-Driven Development* — jeito de desenvolver focado em conversar sobre o **comportamento esperado** com exemplos concretos antes de programar e transformar esses exemplos em testes.
- **Exemplo:** combinar "se cancelar 24h antes, reembolsa 100%" via exemplos antes de abrir o editor.
- **Onde aparece no kit:** `PLAYBOOK.md`.
- **Quando usar:** para evitar construir uma coisa achando que o cliente pediu outra.

## Gherkin
- **O que é:** formato de texto estruturado em português ou inglês para escrever exemplos de comportamento: `Funcionalidade`, `Regra`, `Cenário`, `Dado` (situação inicial), `Quando` (ação) e `Então` (resultado esperado). Em inglês: `Feature`, `Rule`, `Scenario`, `Given`, `When`, `Then`.
- **Exemplo:** *Dado que o carrinho tem R$ 100 / Quando aplico cupom de 10% / Então o total vira R$ 90*.
- **Onde aparece no kit:** `docs/specs/_template-feature.md`, `.github/ISSUE_TEMPLATE/vertical-slice.yml`, `PLAYBOOK.md`.
- **Quando usar:** nas fatias não triviais da Etapa 4 (também funciona sem nenhuma ferramenta extra — só para pensar com clareza!).

## Heurística "1922"
- **O que é:** dica de redação de cenários Gherkin: imagine explicar a regra para alguém em **1922**, quando não existiam botões, menus ou telas digitais — descreva o **negócio**, não cliques.
- **Exemplo:** em vez de *"Quando clico no botão azul Enviar"*, escreva *"Quando solicito o cancelamento do pedido"*.
- **Onde aparece no kit:** `PLAYBOOK.md` (créditos); `docs/specs/_template-feature.md` aplica a regra em português simples (*"nunca cliques ou telas"*).
- **Quando usar:** sempre que escrever cenários — assim a spec não quebra se você mudar o layout da tela.

## UI
- **O que é:** *User Interface* — a interface visual (telas, botões, menus, formulários) com que o usuário interage.
- **Exemplo:** "independente de UI" significa que a regra vale quer o usuário use site, app ou linha de comando.
- **Onde aparece no kit:** `docs/specs/_template-feature.md`, `docs/specs/_template-rules-dmn.md`, `checklists/quality-gates.md`.
- **Quando usar:** noção básica presente nas regras de redação.

## EARS (6 padrões)
- **O que é:** *Easy Approach to Requirements Syntax* (Alistair Mavin) — seis frases-molde simples para escrever requisitos sem ambiguidade:
  1. **Ubiquitous (Sempre):** *"O sistema deve \<ação\>."* (vale o tempo todo)
  2. **Event-Driven (Quando):** *"Quando \<evento\>, o sistema deve \<ação\>."* (gatilho pontual)
  3. **State-Driven (Enquanto):** *"Enquanto \<estado\>, o sistema deve \<ação\>."* (condição contínua)
  4. **Optional Feature (Onde):** *"Onde \<recurso opcional\>, o sistema deve \<ação\>."* (funcionalidade ligável/desligável)
  5. **Unwanted Behaviour (Se... então):** *"Se \<erro/condição\>, então o sistema deve \<ação\>."* (falha ou exceção)
  6. **Complex:** *"Enquanto \<estado\>, quando \<evento\>, o sistema deve \<ação\>."* (combinação)
- **Exemplo:** *"Se a senha errar 5 vezes seguidas, então o sistema deve bloquear o login por 15 minutos."*
- **Onde aparece no kit:** `checklists/quality-gates.md`, `docs/specs/_template-feature.md`, `PLAYBOOK.md`.
- **Quando usar:** sempre que escrever uma regra em `docs/specs/`.

## Prefixos de ID (`BR-001`, `EX-01`, `P-01`)
- **O que é:** etiquetas curtas para citar uma regra, exceção ou pergunta sem reescrever o texto inteiro: **BR** (*Business Rule* / regra de negócio), **EX** (exceção/violação), **P** (pergunta em aberto) e **RNF** (requisito não funcional).
- **Exemplo:** no teste ou commit você escreve `"cobre BR-02 e EX-01"`.
- **Onde aparece no kit:** `docs/specs/_template-feature.md`, `docs/specs/_template-rules-dmn.md`, `docs/04-ARCHITECTURE.md`.
- **Quando usar:** apenas para referenciar itens entre specs, ADRs, Issues e testes.

## RuleSpeak e Invariante Declarativa
- **O que é:** **Invariante declarativa** é uma verdade de negócio que sempre vale, escrita sem dizer *como* programar passo a passo. **RuleSpeak** (Ronald G. Ross) é um estilo padronizado de escrever essas frases (sem versão oficial em PT na pesquisa de referência, adaptado aqui).
- **Exemplo:** *"Um pedido cancelado não pode receber estorno parcial."*
- **Onde aparece no kit:** `PLAYBOOK.md` (créditos); `docs/specs/_template-rules-dmn.md` usa o título direto *Regras Declarativas*.
- **Quando usar:** quando uma regra atravessa várias telas ou fluxos.

## DMN v1.6 e Hit Policy
- **O que é:** *Decision Model and Notation* (padrão aberto da OMG, versão 1.6) — usa **tabelas de decisão** para regras cheias de combinações (preço, imposto, desconto, aprovação). **Hit Policy** define o que acontece se mais de uma linha bater:
  - `Unique`: **só uma** linha pode bater (sem sobreposição).
  - `Priority`: se mais de uma bater, vence a de **maior prioridade** declarada (preferível a `First`, que depende só da ordem visual da linha).
- **Exemplo:** tabela com colunas `Plano | Atraso | Desconto` para evitar vários `if/else` escondidos no texto.
- **Onde aparece no kit:** `docs/specs/_template-rules-dmn.md` (crie via `just new-dmn "Política"`), `PLAYBOOK.md`, `README.md`.
- **Quando usar:** quando você tentar explicar uma regra em texto corrido e perceber que virou um nó de "se isso e não aquilo, exceto...".

## RTM (e RTM viva)
- **O que é:** *Requirements Traceability Matrix* — tabela ligando cada requisito ao teste que comprova que ele funciona. Em projetos solo, sua **suíte de testes automatizados** vira uma **RTM viva** (sem planilha manual separada).
- **Exemplo:** um teste chamado `test_rejeita_cupom_expirado` comprova diretamente a regra `BR-04`.
- **Onde aparece no kit:** `PLAYBOOK.md` (conceito); `checklists/quality-gates.md` cobra diretamente *"testes automatizados verdes + `just check`"*.
- **Quando usar:** Etapa 6 — nunca mantenha planilha manual só para rastrear testes.

## UAT
- **O que é:** *User Acceptance Testing* — homologação final feita pelo cliente ou usuário real para confirmar que o sistema entrega o combinado antes de colocar em uso definitivo.
- **Exemplo:** rodar juntos os mesmos 5 exemplos aprovados na Etapa 4 com o cliente antes de encerrar o contrato.
- **Onde aparece no kit:** `PLAYBOOK.md`.
- **Quando usar:** Nível 3 (quando há cliente externo).

## DoD
- **O que é:** *Definition of Done* (*Definição de Pronto*) — lista curta do que precisa estar feito para considerar uma fatia realmente concluída.
- **Exemplo:** "testes passam + glossário atualizado + sem perguntas bloqueantes".
- **Onde aparece no kit:** `.github/ISSUE_TEMPLATE/vertical-slice.yml` e `.github/PULL_REQUEST_TEMPLATE.md` (inclui `just check`).
- **Quando usar:** no fechamento de cada Issue/fatia.

## INCOSE GtWR v4
- **O que é:** *Guide to Writing Requirements* (versão 4, 2023) — guia internacional de boas práticas para escrever requisitos claros. O kit extrai 3 regras rápidas (**R1** frase estruturada/atômica, **R19** evitar `e/ou`, **R24** evitar pronomes vagos como *isso/ele*) e a lista de **palavras proibidas** (*rápido, intuitivo, adequado, fácil, escalável* etc.).
- **Exemplo:** trocar *"sistema rápido"* por *"resposta em até 500 ms"*.
- **Onde aparece no kit:** `PLAYBOOK.md` (créditos e códigos `R1`/`R19`/`R24`); `checklists/quality-gates.md` apresenta as regras em português simples.
- **Quando usar:** revisão de 1 minuto antes de fechar uma spec ou requisito.

## Normas e Corpos de Referência Citados no Playbook
- **ISO/IEC/IEEE 29148:2018:** norma internacional vigente de Engenharia de Requisitos (citada como base formal, sem precisar lê-la inteira em projetos solo).
- **ISO/IEC 25010:2023:** norma internacional com 9 características de qualidade de software usada como checklist para RNFs (veja [Arquitetura e ADRs](Arquitetura-e-ADRs)).
- **IREB CPRE:** certificação/currículo gratuito de Engenharia de Requisitos (com syllabus de elicitação em PT-BR v3.2).
- **BABOK v3 / IIBA:** guia clássico de Análise de Negócios (o IIBA também oferece glossário gratuito em PT-BR).
- **Volere, `req42` e `REQ4ARC`:** frameworks práticos usados como inspiração para manter visão, glossário, RNFs e arquitetura alinhados sem burocracia pesada.
- **Onde aparecem no kit:** `PLAYBOOK.md` (apenas como referência conceitual; os templates operacionais evitam códigos de norma).
- **Quando usar:** apenas como leitura de aprofundamento quando quiser ir além do template.
