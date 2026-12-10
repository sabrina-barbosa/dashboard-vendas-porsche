# Dashboard de vendas Porsche nos EUA

Dashboard interativo em HTML com 100 vendas de carros Porsche em concessionárias dos Estados Unidos. O painel responde a três perguntas:

- **P1. Condição e preço:** quantos carros vendidos são novos, seminovos ou usados, e como o preço varia entre esses grupos?
- **P2. Formas de pagamento:** quais formas de pagamento são mais usadas, e qual a participação de pagamentos à vista, parcelados e no cartão de crédito?
- **P3. Parcelamento por estado:** em quais estados a proporção de vendas parceladas é maior?

🔗 **Acesse o dashboard:** [link do GitHub Pages]

![Prévia do dashboard](preview.png)

## Como usar

O dashboard é um único arquivo HTML. Ele não depende de bibliotecas externas e funciona offline.

- **No navegador:** baixe o arquivo `index.html` e abra com qualquer navegador.
- **No GitHub Pages:** em *Settings → Pages*, publique a branch principal. O arquivo `index.html` vira a página do repositório.

No topo há seis filtros: estado, família do modelo, condição, forma de pagamento, ano do modelo e status de entrega. Você pode marcar várias opções em cada um, e o número ao lado de cada opção mostra quantas vendas ela traria com os outros filtros atuais. Os indicadores e os gráficos se atualizam na hora.

## Principais resultados

Considerando a base completa, sem filtros:

- **A maior parte das vendas é de seminovos:** 74 das 100 vendas. Novos são 16 e usados são 10.
- **Seminovos e novos têm preço mediano parecido:** US$ 120.825 e US$ 114.450, respectivamente. Os usados ficam bem abaixo, com mediana de US$ 75.400.
- **A maioria paga à vista:** 62% das vendas. Parceladas (Financing e Lease) são 23% e cartão de crédito, 15%. A forma mais usada é Wire Transfer, com 26 vendas.
- **O parcelamento varia muito entre estados**, mas a maioria tem poucas vendas. Entre os estados com mais vendas, a Califórnia tem 25% de vendas parceladas (4 de 16) e o Texas tem 21,4% (3 de 14).
- **A receita é de US$ 12,20 milhões**, sem contar as 7 vendas canceladas, com ticket médio de US$ 131.210.
- **O 911 é a família mais vendida** (23 vendas), e 2024 é o ano de modelo mais vendido (29 vendas).

## Metodologia

### Condição do carro

A condição foi calculada a partir das milhas rodadas:

| Condição | Milhas |
|---|---|
| Novo | 0 a 50 |
| Seminovo | 51 a 30.000 |
| Usado | acima de 30.000 |

Quatro valores de milhas vieram sem unidade (10, 11, 28 e 42) e foram tratados como milhas, portanto classificados como Novo.

### Grupos de pagamento

| Grupo | Formas de pagamento |
|---|---|
| À vista | Wire Transfer, Bank Transfer, ACH Payment, Cash, Debit Card e Crypto Payment |
| Parcelado | Financing e Lease |
| Cartão de crédito | Credit Card |

O cartão de crédito fica num grupo separado porque não dá para saber se a compra foi paga de uma vez ou parcelada.

### Indicadores

- **Receita e ticket médio** não contam as vendas com status de entrega "Cancelada". Os demais indicadores e gráficos contam todas as vendas do recorte. Para tirar as canceladas de tudo, use o filtro "Status de entrega".
- **Maior preço médio** considera só modelos com pelo menos 3 vendas no recorte. Sem esse mínimo, o indicador mostraria simplesmente a venda mais cara.
- **Empates** (na família ou no ano de modelo mais vendido) aparecem separados por "/".
- **Parcelamento por estado** é calculado como vendas parceladas ÷ vendas com forma de pagamento válida no estado. Estados com menos de 3 vendas aparecem em cinza-claro, porque o percentual deles é pouco confiável.

### Valores inválidos

Registros com valor `INVALID` em alguma coluna ficam fora apenas do gráfico ou indicador que depende dessa coluna e continuam em todos os outros.

## Limitações

- **Não há análise ao longo do tempo.** A base não traz a data de cada venda. Na origem, 76 vendas tinham data válida, 21 tinham data inválida e 3 tiveram a data recuperada por inversão de dia e mês.
- **A amostra é pequena.** Com 100 vendas, vários grupos têm poucos registros (por exemplo, 10 carros usados e estados com uma ou duas vendas), então as comparações entre eles são indicativas, não conclusivas.
- **Alguns carros com milhagem muito baixa podem estar classificados como Novo por engano.** Um Macan S 2021 com 28 milhas e um Panamera 2021 com 42 milhas, por exemplo, podem ter quilometragem registrada em outra unidade.

## Estrutura do repositório

```
├── index.html     # dashboard (dados embutidos no próprio arquivo)
├── preview.png    # captura de tela usada neste README
└── README.md
```

## Tecnologias

HTML, CSS e JavaScript puro. Os gráficos são desenhados em SVG, sem bibliotecas externas. O visual foi inspirado no site da Porsche dos EUA, mas usa fontes comuns (Helvetica/Arial) e não usa o logotipo da marca.

## Fonte dos dados

[Descreva aqui a origem da base: de onde veio, quem coletou e se é real ou fictícia.]

---

Este é um projeto independente de análise de dados, sem vínculo com a Porsche AG ou com a Porsche Cars North America.
