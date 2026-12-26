[← Nathan Vieira](https://github.com/nnathanvieira) · [Todos os projetos](https://nnathanvieira.github.io/gestao-operacional-bi/portfolio/)

[![Modelo visual de Inteligência Logística](../../assets/inteligencia-logistica.svg)](https://nnathanvieira.github.io/gestao-operacional-bi/portfolio/inteligencia-logistica/)

# Inteligência Logística

**Mais ocorrências significam mais viagens afetadas?**

Estruturei uma análise que relaciona registros de desvios às viagens. O objetivo é identificar onde investigar recorrências, considerando o volume transportado e a cobertura dos vínculos.

**[Experimentar a demonstração →](https://nnathanvieira.github.io/gestao-operacional-bi/portfolio/inteligencia-logistica/)**

Compare duas rotas com volumes diferentes e identifique onde os desvios se repetem.

> Dados fictícios. A simulação foi criada para o portfólio e funciona localmente no navegador. Para testar sem internet, salve [demo.html](demo.html) e abra o arquivo.

## Decisão de projeto

Duas ocorrências podem pertencer à mesma viagem. Para medir alcance, conto viagens distintas. Para medir intensidade, conto registros. Mantenho os casos sem vínculo separados até a conciliação.

### Exemplo de leitura

| Rota | Viagens | Afetadas | Ocorrências | Afetadas (%) | Registros por 100 viagens |
| --- | ---: | ---: | ---: | ---: | ---: |
| A | 40 | 4 | 8 | 10% | 20 |
| B | 60 | 6 | 6 | 10% | 10 |

As duas rotas têm o mesmo alcance. Na rota A, a intensidade é duas vezes maior. Eu começaria conferindo os registros concentrados em uma viagem para separar falhas distintas de possíveis duplicidades.

## O que mudou

O estudo de viabilidade separou frequência de registros e alcance sobre as viagens. Atribuir custo ou ganho financeiro ainda exige conferir a causa e o tempo de retrabalho.

**Indicadores de acompanhamento**  
Viagens afetadas, ocorrências por 100 viagens e proporção de registros conciliados.

**Ferramentas do projeto**  
SQL · Google Sheets · JavaScript

---

[Próximo projeto · Gestão industrial →](https://github.com/nnathanvieira/gestao-operacional-bi)
