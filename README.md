# Dashboard de vendas Porsche nos EUA

Dashboard interativo em HTML com 100 vendas de carros Porsche em concessionárias dos Estados Unidos. Fiz este projeto para o desafio da **Aceleração: AI Reports com Excel, GPT Agents e Claude Code (2º semestre)**, da DIO com o Santander Open Academy. O desafio era transformar uma planilha de vendas num dashboard publicado na web, guiado por perguntas de negócio.

🔗 **Dashboard publicado:** [link do GitHub Pages]

![Dashboard sem filtros](preview.png)

*Exemplo de filtro aplicado (família 911): o painel passa a mostrar 23 das 100 vendas, e indicadores e gráficos se atualizam na hora.*

![Dashboard com o filtro de família 911](filtro-exemplo.png)

## Perguntas de negócio

Escolhi três perguntas que uma concessionária faria para decidir estoque, preço e oferta de crédito:

- **P1. Condição e preço: quantos carros vendidos são novos, seminovos ou usados, e como o preço varia entre esses grupos?**
  Mostra em que tipo de carro está o volume de vendas e se vale a pena ter mais seminovos ou novos no estoque. O gráfico de dispersão mostra cada venda, não só a média, para deixar visível quanto o preço varia dentro de cada grupo.
- **P2. Formas de pagamento: quais são as mais usadas, e qual a participação de pagamentos à vista, parcelados e no cartão?**
  Ajuda a entender o perfil de compra do cliente e a negociar com bancos e financeiras.
- **P3. Parcelamento por estado: em quais estados a proporção de vendas parceladas é maior?**
  Indica onde campanhas de financiamento e leasing teriam mais chance de funcionar.

Os filtros (estado, família do modelo, condição, forma de pagamento, ano do modelo e status de entrega) permitem refazer as três perguntas para qualquer recorte. No topo, sete indicadores resumem o recorte: vendas, receita, ticket médio, família mais vendida, maior preço médio, ano de modelo mais vendido e estados com vendas.

## Tratamento da base

A planilha do desafio traz cada campo em duas versões, crua e sanitizada. Antes de enviar para a IA:

- [Confira e ajuste: fiquei só com as colunas sanitizadas.]
- [Confira e ajuste: converti preço e ano em número e colei como valores, para não sobrar fórmula quebrada.]
- [Descreva outros ajustes que você fez no Excel, se houver.]

No próprio dashboard, os dados recebem mais três tratamentos:

- **Condição calculada pelas milhas:** Novo = 0 a 50; Seminovo = 51 a 30.000; Usado = acima de 30.000. Quatro valores de milhas vieram sem unidade (10, 11, 28 e 42) e foram tratados como milhas, portanto classificados como Novo.
- **Família do modelo** extraída do nome (911, 718, Cayenne, Macan, Panamera, Taycan).
- **Valores `INVALID`** ficam fora apenas do gráfico ou indicador que depende daquela coluna e continuam em todos os outros.

A base não tem dados pessoais de clientes: só modelo, ano, preço, milhas, forma de pagamento, cidade, estado e status de entrega.

## Ferramentas e prompt

- **Primeira versão:** [diga se usou o ChatGPT com Canvas, um agente com skill ou os dois].
- **Revisão e acabamento:** Claude, em conversa, pedindo as mudanças em linguagem natural.

**Prompt que gerou a primeira versão:**

```
[Cole aqui o prompt que você usou.]
```

### O que mudou até a versão final

1. **Revisão de erros.** Pedi uma avaliação do dashboard e corrigi os problemas encontrados:
   - o código esperava uma biblioteca de gráficos (Chart.js) que nunca era carregada; passei a desenhar todos os gráficos em SVG, sem dependências;
   - contagens apareciam com casa decimal ("26.0");
   - os números misturavam o padrão americano e o brasileiro;
   - a receita incluía as 7 vendas canceladas;
   - o indicador "maior preço médio" mostrava um modelo com uma única venda;
   - o gráfico do P3 era uma pizza com 14 fatias, difícil de ler.
2. **Melhorias.** Troquei a pizza do P3 por barras com o percentual e a contagem de cada estado. Também acrescentei o filtro de status de entrega, o indicador de ticket médio e a contagem de vendas ao lado de cada opção de filtro.
3. **Visual.** Mudei o design usando como referência o site da Porsche dos EUA ([finder.porsche.com](https://finder.porsche.com/us/en-US)): fundo cinza-claro, cartões brancos, texto quase preto e gráficos em preto e tons de cinza.
4. **Limpeza.** Tirei o botão de exportar CSV e passei a metodologia detalhada do rodapé para este README.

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
├── preview.png         # print do dashboard sem filtros
├── filtro-exemplo.png  # print com o filtro de família 911 aplicado
└── README.md
```

## Tecnologias

HTML, CSS e JavaScript puro. Os gráficos são desenhados em SVG. O visual se inspira no site da Porsche dos EUA, mas usa fontes comuns (Helvetica/Arial) e não usa o logotipo da marca.

## Fonte dos dados

A base é a **planilha base Porsche (sanitizada)**, fornecida pela DIO no desafio de projeto da **Aceleração: AI Reports com Excel, GPT Agents e Claude Code (2º semestre)**, oferecida em parceria com o Santander Open Academy. São 100 vendas, e cada campo vem em duas versões: o dado cru e o dado sanitizado no curso *Criando Agentes de Tratamento de Dados*, da mesma trilha. A base foi disponibilizada para fins educacionais.

---

Projeto de estudo, sem vínculo com a Porsche AG ou com a Porsche Cars North America.
