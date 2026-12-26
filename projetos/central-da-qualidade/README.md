[← Nathan Vieira](https://github.com/nnathanvieira) · [Todos os projetos](https://nnathanvieira.github.io/gestao-operacional-bi/portfolio/)

[![Modelo visual de Central da Qualidade](../../assets/central-da-qualidade.svg)](https://nnathanvieira.github.io/gestao-operacional-bi/portfolio/central-da-qualidade/)

# Central da Qualidade

**Quem ainda precisa corrigir o processo?**

Acompanhei a rotina de auditoria e desenvolvi uma central que reúne prazos, responsáveis e evidências. A liderança registra a correção pelo celular. A equipe de qualidade pode aprovar o envio ou devolver uma orientação específica na mesma tela.

**[Experimentar a demonstração →](https://nnathanvieira.github.io/gestao-operacional-bi/portfolio/central-da-qualidade/)**

Aprove uma evidência, solicite um ajuste e acompanhe o efeito de cada decisão na fila.

> Dados fictícios. A simulação foi criada para o portfólio e funciona localmente no navegador. Para testar sem internet, salve [demo.html](demo.html) e abra o arquivo.

## Decisão de projeto

Uma mesma correção pode envolver várias pessoas. Separei o registro individual do encerramento coletivo para que a primeira resposta não esconda uma pendência.

### Teste de aceitação

| Passo | Resultado esperado |
| --- | --- |
| Iniciar a simulação | Um posto aprovado e dois em análise |
| Aprovar o posto B e pedir ajuste ao C | Dois aprovados e uma pendência de correção |
| Simular o reenvio do C | O retorno volta à análise e a ação continua aberta |
| Aprovar a nova evidência | Três aprovações e conclusão coletiva |

## O que mudou

A gestão passou a distinguir quem precisa agir de quem já enviou a evidência e aguarda análise. O histórico de revisões permite conferir o que mudou entre os envios.

**Indicadores de acompanhamento**  
Tempo até a validação, devoluções para ajuste e recorrência do desvio após a conclusão.

**Ferramentas do projeto**  
Apps Script · JavaScript · Google Sheets

[Ler o estudo de caso sobre gestão da qualidade](https://github.com/nnathanvieira/nnathanvieira/blob/main/projetos/gestao-da-qualidade.md)

---

[Próximo projeto · Meu Horizonte →](https://github.com/nnathanvieira/nnathanvieira/tree/main/projetos/meu-horizonte)
