# Dashboard de vendas Porsche nos EUA

Dashboard interativo em HTML com 100 vendas de carros Porsche em concessionárias dos Estados Unidos. Fiz este projeto para o desafio da **Aceleração: AI Reports com Excel, GPT Agents e Claude Code (2º semestre)**, da DIO com o Santander Open Academy. O desafio era transformar uma planilha de vendas num dashboard publicado na web, guiado por perguntas de negócio.

🔗 **Dashboard publicado:** https://sabrina-barbosa.github.io/dashboard-vendas-porsche/

*Exemplo de filtro aplicado (família 911): o painel passa a mostrar 23 das 100 vendas, e indicadores e gráficos se atualizam na hora.*

![Dashboard com o filtro de família 911](filtro-exemplo.png)

## Perguntas de negócio

Escolhi sozinha três perguntas que uma concessionária faria para decidir estoque, preço e oferta de crédito, e depois usei o Claude só para refinar a redação:

- **P1. Condição e preço: quantos carros vendidos são novos, seminovos ou usados, e como o preço varia entre esses grupos?**
  Mostra em que tipo de carro está o volume de vendas e se vale a pena ter mais seminovos ou novos no estoque. O gráfico de dispersão mostra cada venda, não só a média, para deixar visível quanto o preço varia dentro de cada grupo.
- **P2. Formas de pagamento: quais são as mais usadas, e qual a participação de pagamentos à vista, parcelados e no cartão?**
  Ajuda a entender o perfil de compra do cliente e a negociar com bancos e financeiras.
- **P3. Parcelamento por estado: em quais estados a proporção de vendas parceladas é maior?**
  Indica onde campanhas de financiamento e leasing teriam mais chance de funcionar.

Os filtros (estado, família do modelo, condição, forma de pagamento, ano do modelo e status de entrega) permitem refazer as três perguntas para qualquer recorte. No topo, sete indicadores resumem o recorte: vendas, receita, ticket médio, família mais vendida, maior preço médio, ano de modelo mais vendido e estados com vendas.

## Tratamento da base

A planilha do desafio traz cada campo em duas versões, crua e sanitizada. Antes de enviar para a IA:

- **Colunas:** fiquei só com o ID e as colunas sanitizadas.
- **Preço:** converti para o formato contábil.
- **Ano:** converti para número.
- **Registros INVALID:** escrevi uma nova regra no `schema.md` para tentar recuperar parte dos registros que tinham ficado como INVALID. Ela relê o valor original e, quando dia e mês na ordem declarada não formam uma data válida, testa a ordem invertida (por exemplo, 2024/15/07 vira 2024-07-15). A regra nunca ajusta dias fora do intervalo (2024-02-30 continua INVALID), não mexe em meses escritos por extenso e não apaga nenhum registro. Resultado: 3 datas foram recuperadas e 21 continuaram INVALID.

Também escrevi as regras de classificação abaixo, que revisei com a ajuda do Claude. No próprio dashboard, os dados recebem mais três tratamentos:

- **Condição calculada pelas milhas:** Novo = 0 a 50; Seminovo = 51 a 30.000; Usado = acima de 30.000. Quatro valores de milhas vieram sem unidade (10, 11, 28 e 42) e foram tratados como milhas, portanto classificados como Novo.
- **Família do modelo** extraída do nome (911, 718, Cayenne, Macan, Panamera, Taycan).
- **Valores `INVALID`** ficam fora apenas do gráfico ou indicador que depende daquela coluna e continuam em todos os outros.

A base não tem dados pessoais de clientes: só modelo, ano, preço, milhas, forma de pagamento, cidade, estado e status de entrega.

## Ferramentas e prompt

- **Perguntas de negócio e regras:** escritas por mim, com refinamento do Claude.
- **Primeira versão do dashboard:** gerada no ChatGPT.
- **Revisão e acabamento:** Claude, em conversa, pedindo as mudanças em linguagem natural.

**Prompt que gerou a primeira versão** (enviado ao ChatGPT junto com as planilhas):

<details>
<summary>Ver o prompt completo</summary>

```
Crie uma dashboard em um único arquivo HTML, em português, a partir da planilha anexada
(vendas de Porsche já tratadas, 100 registros).

## 1. Contexto dos dados
Use estas colunas:
- PorscheModelSanitized: modelo e versão vendidos
- ModelYearSanitized: ano do modelo do carro
- SalesPriceSanitized: valor da venda, em dólares (USD)
- VehicleMileageSanitized: milhas rodadas pelo carro, em número inteiro
- PayMethodSanitized: forma de pagamento
- CitySanitized: cidade da compra
- StateSanitized: estado americano da compra (sigla de 2 letras)
- DeliveryStatusSanitized: status da entrega
Não use SaleDateSanitized: a dashboard não terá análise no tempo.
O valor INVALID significa que o dado original não pôde ser corrigido com segurança.

Crie duas colunas novas:
- Condição, a partir das milhas:
  - Novo: de 0 a 50 milhas (carros de test-drive ou transferidos entre concessionárias)
  - Seminovo: de 51 a 30.000 milhas
  - Usado: acima de 30.000 milhas
- Família do modelo: a primeira palavra do modelo (911, 718, Cayenne, Macan, Panamera, Taycan).

## 2. Perguntas de negócio
P1. Quantos carros foram vendidos em cada condição (Novo, Seminovo, Usado), e o preço
    muda entre elas? Objetivo: entender se os clientes preferem carros novos, mesmo
    mais caros, para orientar o estoque.
    Premissa: assumimos que o preço não varia por estado; a base é pequena demais
    para provar isso.
P2. Qual forma de pagamento é a mais usada, e qual o percentual de cada grupo
    (À vista, Parcelado, Cartão de crédito)? Objetivo: avaliar se compensa fechar
    parcerias com bancos.
P3. Em quais estados os clientes mais parcelam? Objetivo: saber em quais estados
    priorizar parcerias de financiamento.

## 3. Layout e visuais
Topo, cartões de indicadores [escolha minha: são os indicadores que você queria no começo]:
- Total de vendas e receita total (US$)
- Família de modelo mais vendida
- Modelo com maior preço médio
- Ano do modelo mais vendido
- Estados com vendas: X de 50

P1:
- Gráfico de pizza com a quantidade de carros por condição (são só 3 fatias).
- Gráfico de pontos com o preço de cada venda, separado por condição, e uma linha
  marcando a mediana de cada grupo. Assim aparece a variação de preço dentro de cada
  grupo, e não só a média.
  [escolha minha: é o visual que faltava para a parte de preço]
- Junto do gráfico, o aviso: "Novo e Usado têm poucos carros; a comparação é
  indicativa, não conclusiva."

P2:
- Barras horizontais com as 9 formas de pagamento, ordenadas da mais usada para a
  menos usada (nomes longos ficam mais legíveis na horizontal).
- Três cartões com o percentual de cada grupo (são só 3 números).

P3:
- Barras horizontais com o percentual de vendas parceladas por estado, mostrando
  ao lado a quantidade de vendas de cada estado.
- Aviso: "Estados com 1 ou 2 vendas mostram percentuais pouco confiáveis."
  [escolha minha: com 1 venda, o percentual só pode ser 0% ou 100%]

## 4. Filtros
No topo da página, filtros de seleção múltipla para:
Estado, Família do modelo, Condição, Forma de pagamento e Ano do modelo.
Todos os gráficos e cartões devem responder a todos os filtros.
Inclua um botão "Limpar filtros" e mostre quantas vendas estão selecionadas.

## 5. Regras de dados
Grupos de pagamento (use os nomes exatamente como estão na planilha):
- À vista: Wire Transfer, Bank Transfer, ACH Payment, Cash, Debit Card, Crypto Payment
- Parcelado: Financing, Lease
- Cartão de crédito: Credit Card (fica separado porque não dá para saber se foi
  pago à vista ou parcelado)

Registros com INVALID em alguma coluna ficam fora só dos gráficos dessa coluna,
e cada gráfico mostra quantos registros ficaram de fora.

No cabeçalho, inclua a nota: "Período de 2024 a 2027, todas as datas agregadas.
21 registros têm data inválida, mas continuam em todos os números, pois nenhum
gráfico usa a data."

No rodapé, inclua uma nota de metodologia explicando as faixas de condição, os
grupos de pagamento e que 4 valores de milhas vieram sem unidade (10, 11, 28 e 42)
e foram tratados como milhas, portanto classificados como Novo.

## 6. Restrições técnicas e critério de pronto
- Um único arquivo HTML, com os dados embutidos no próprio arquivo.
- Gráficos com Chart.js carregado por CDN
- Valores em dólar no formato US$ 125.000. Cores sóbrias, sem gráficos 3D.

Está pronto quando:
- Ao selecionar CA no filtro de estado, todos os gráficos e cartões mudam juntos,
  e o total de vendas bate com o número de linhas de CA na planilha.
- Os três cartões de grupo de pagamento somam 100%.
- Um carro com 30.000 milhas aparece como Seminovo, e um com 30.001 como Usado.
- Com todos os filtros limpos, o total de vendas mostrado é 100.
```

</details>

### O que mudou até a versão final

1. **Comparação com o prompt.** A versão do ChatGPT não seguiu tudo o que pedi: o P3 veio como gráfico de pizza, e não em barras, e o Chart.js, que o prompt pedia por CDN, nunca era carregado.
2. **Revisão de erros.** Pedi uma avaliação do dashboard e corrigi os problemas encontrados:
   - sem o Chart.js, passei a desenhar todos os gráficos em SVG, sem dependências;
   - contagens apareciam com casa decimal ("26.0");
   - os números misturavam o padrão americano e o brasileiro;
   - a receita incluía as 7 vendas canceladas;
   - o indicador "maior preço médio" mostrava um modelo com uma única venda.
3. **Melhorias.** Troquei a pizza do P3 por barras com o percentual e a contagem de cada estado. Também acrescentei o filtro de status de entrega, o indicador de ticket médio e a contagem de vendas ao lado de cada opção de filtro.
4. **Visual.** Mudei o design usando como referência o site da Porsche dos EUA ([finder.porsche.com](https://finder.porsche.com/us/en-US)): fundo cinza-claro, cartões brancos, texto quase preto e gráficos em preto e tons de cinza.
5. **Limpeza.** Tirei o botão de exportar CSV e passei a metodologia detalhada do rodapé para este README.

## Principais resultados

Considerando a base completa, sem filtros:

- **A maior parte das vendas é de seminovos:** 74 das 100 vendas. Novos são 16 e usados são 10.
- **Seminovos e novos têm preço mediano parecido:** US$ 120.825 e US$ 114.450, respectivamente. Os usados ficam bem abaixo, com mediana de US$ 75.400.
- **A maioria paga à vista:** 62% das vendas. Parceladas (Financing e Lease) são 23% e cartão de crédito, 15%. A forma mais usada é Wire Transfer, com 26 vendas.
- **O parcelamento varia muito entre estados**, mas a maioria tem poucas vendas. Entre os estados com mais vendas, a Califórnia tem 25% de vendas parceladas (4 de 16) e o Texas tem 21,4% (3 de 14).
- **A receita é de US$ 12,20 milhões**, sem contar as 7 vendas canceladas, com ticket médio de US$ 131.210.
- **O 911 é a família mais vendida** (23 vendas), e 2024 é o ano de modelo mais vendido (29 vendas).

## Regras dos indicadores

| Grupo de pagamento | Formas de pagamento |
|---|---|
| À vista | Wire Transfer, Bank Transfer, ACH Payment, Cash, Debit Card e Crypto Payment |
| Parcelado | Financing e Lease |
| Cartão de crédito | Credit Card (separado porque não dá para saber se foi pago de uma vez ou parcelado) |

- **Receita e ticket médio** não contam as vendas canceladas. Os demais indicadores e gráficos contam todas as vendas do recorte; para tirar as canceladas de tudo, use o filtro "Status de entrega".
- **Maior preço médio** considera só modelos com pelo menos 3 vendas no recorte.
- **Empates** aparecem separados por "/".
- **Parcelamento por estado** = vendas parceladas ÷ vendas com forma de pagamento válida no estado. Estados com menos de 3 vendas aparecem em cinza-claro, porque o percentual deles é pouco confiável.

## Limitações

- **Não há análise ao longo do tempo.** A base não traz a data de cada venda. Na origem, 76 vendas tinham data válida, 21 tinham data inválida e 3 tiveram a data recuperada por inversão de dia e mês.
- **A amostra é pequena.** Com 100 vendas, vários grupos têm poucos registros (10 carros usados, estados com uma ou duas vendas), então as comparações entre eles são indicativas, não conclusivas.
- **Alguns carros com milhagem muito baixa podem estar classificados como Novo por engano.** Um Macan S 2021 com 28 milhas e um Panamera 2021 com 42 milhas, por exemplo, podem ter a quilometragem registrada em outra unidade.

## Como usar

O dashboard é um único arquivo HTML, com os dados embutidos. Ele não depende de bibliotecas externas e funciona offline: basta abrir o `index.html` no navegador ou acessar o link do GitHub Pages.

## Estrutura do repositório

```
├── index.html          # dashboard (dados embutidos no próprio arquivo)
├── filtro-exemplo.png  # print com o filtro de família 911 aplicado
└── README.md
```

## Tecnologias

HTML, CSS e JavaScript puro. Os gráficos são desenhados em SVG. O visual se inspira no site da Porsche dos EUA, mas usa fontes comuns (Helvetica/Arial) e não usa o logotipo da marca.

## Fonte dos dados

A base é a **planilha base Porsche (sanitizada)**, fornecida pela DIO no desafio de projeto da **Aceleração: AI Reports com Excel, GPT Agents e Claude Code (2º semestre)**, oferecida em parceria com o Santander Open Academy. São 100 vendas, e cada campo vem em duas versões: o dado cru e o dado sanitizado no curso *Criando Agentes de Tratamento de Dados*, da mesma trilha. A base foi disponibilizada para fins educacionais.

---

Projeto de estudo, sem vínculo com a Porsche AG ou com a Porsche Cars North America.
