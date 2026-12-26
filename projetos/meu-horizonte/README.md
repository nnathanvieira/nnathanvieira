[← Nathan Vieira](https://github.com/nnathanvieira) · [Todos os projetos](https://nnathanvieira.github.io/gestao-operacional-bi/portfolio/)

[![Modelo visual de Meu Horizonte](../../assets/meu-horizonte.svg)](https://nnathanvieira.github.io/gestao-operacional-bi/portfolio/meu-horizonte/)

# Meu Horizonte

**Como conferir o mês sem contar uma compra duas vezes?**

Criei um fluxo de conferência de extratos e faturas. A pessoa revisa lançamentos em um rascunho e pode retomar a revisão antes de confirmar as despesas.

**[Experimentar a demonstração →](https://nnathanvieira.github.io/gestao-operacional-bi/portfolio/meu-horizonte/)**

Marque e desmarque movimentos. Observe o efeito da duplicidade e do pagamento no total.

> Dados fictícios. A simulação foi criada para o portfólio e funciona localmente no navegador. Para testar sem internet, salve [demo.html](demo.html) e abra o arquivo.

## Decisão de projeto

Um pagamento de fatura e as compras que ele liquida aparecem em fontes diferentes. Separei a movimentação da conta da análise de despesas para evitar uma segunda contagem.

### Conferência do cenário fictício

| Movimento | Valor | Tratamento |
| --- | ---: | --- |
| Mercado e transporte | R$ 240 | Compras no cartão |
| Livraria | R$ 90 | Compra no débito |
| Mercado repetido | R$ 180 | Conferir antes de incluir |
| Pagamento de fatura | R$ 240 | Liquidação das compras |

A seleção inicial soma R$ 330 em despesas. Ao incluir tudo, o total sobe para R$ 750. A diferença de R$ 420 ajuda a localizar os dois itens que exigem revisão.

## O que mudou

A conferência ficou reversível. Itens suspeitos podem ser avaliados separadamente, sem alterar os lançamentos já confirmados.

**Indicadores de acompanhamento**  
Duplicidades confirmadas, itens que exigem intervenção e tempo para fechar o mês.

**Ferramentas do projeto**  
JavaScript · Apps Script · HTML e CSS

---

[Próximo projeto · Programa 5S →](https://github.com/nnathanvieira/nnathanvieira/tree/main/projetos/programa-5s)
