<p align="center">
  <img src="docs/assets/banner.svg" alt="Data Quality Engine" width="100%">
</p>

<p align="center">
  <a href="https://github.com/silvano-moraes-de-souza/data-quality-engine/actions/workflows/ci.yml"><img src="https://github.com/silvano-moraes-de-souza/data-quality-engine/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <img src="https://img.shields.io/badge/python-3.11%2B-2a78d6" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/Polars-lazy-cd792c?logo=polars&logoColor=white" alt="Polars">
  <img src="https://img.shields.io/badge/license-MIT-52514e" alt="MIT">
  <a href="https://github.com/silvano-moraes-de-souza/30-days-data-eng"><img src="https://img.shields.io/badge/30%20dias-dia%2002-0b0b0b" alt="30 Dias de Dados e Engenharia de Software"></a>
</p>

> Checagens de dados declaradas em YAML, uma nota de qualidade ponderada e um código de saída que interrompe um pipeline quando uma regra de nível error quebra. Em vez de ser avaliado no olho, o motor é pontuado contra dados em que cada problema injetado foi contado.

<table>
<tr>
<td align="center"><b>6 / 6</b><br/>tipos de problema injetados encontrados<br/>com a contagem exata de linhas</td>
<td align="center"><b>19,5M linhas</b><br/>30 checagens em 9,6 s<br/>(mediana de 3)</td>
<td align="center"><b>100% vs 20%</b><br/>precisão da regra de negócio<br/>vs outliers estatísticos (k=3)</td>
<td align="center"><b>20 testes</b><br/>98% de cobertura</td>
</tr>
</table>

<sub>Todos os números vêm de <a href="bench/run.py">bench/run.py</a> e de <a href="results/">results/</a>.</sub>

**Conteúdo:** [Problema](#problema) · [O que ele checa](#o-que-ele-checa) · [Quickstart](#quickstart) · [Resultados](#resultados) · [Como funciona](#como-funciona) · [Decisões de engenharia](#decisoes-de-engenharia) · [Testes](#testes) · [Limitações](#limitacoes)

## Problema

Um pipeline que carrega dados ruins não quebra. Ele carrega, e o erro aparece semanas depois num dashboard em que alguém confiou. Checagens de qualidade capturam isso, mas costumam ser avaliadas no olho: uma checagem "parece funcionar" numa amostra. Raramente há um jeito de dizer quantos dos problemas reais ela encontra e quantos alarmes são falsos.

O [shopflow-datagen](https://github.com/silvano-moraes-de-souza/shopflow-datagen), o dataset compartilhado desta série, tem um modo sujo que injeta nulos, duplicatas, preços fora da curva, chaves órfãs e uma mudança de esquema, e registra exatamente quantas linhas de cada ele escreveu. Isso permite avaliar um motor de qualidade do mesmo jeito que se avalia um modelo.

## O que ele checa

```
DATA QUALITY SCORE

████████████████░░░░ 82%

Rows analyzed                394,856
Tables / columns            5 / 38
Checks                            30  (23 pass, 3 warn, 4 fail)
Null violations                  999
Duplicate rows                   505
Orphan references                175
Schema drift rows             20,101
Value mismatches                 160
Statistical outliers           1,109
Elapsed                        0.32s

STATUS: FAIL
```

<sub>Saída real do shopflow-datagen na escala 1, modo sujo. Relatório completo por checagem: <a href="docs/sample-report.md">docs/sample-report.md</a>.</sub>

| Checagem | Encontra | Exemplo de [`rules/shopflow.yml`](rules/shopflow.yml) |
|---|---|---|
| `schema` | arquivos com colunas faltando ou inesperadas | `columns: [order_id, customer_id, ...]` |
| `not_null` | nulos, opcionalmente só onde uma condição vale | `delivered_at` precisa estar preenchido só quando `status` é delivered ou returned |
| `unique` | linhas além da primeira por chave | `order_id` |
| `foreign_key` | valores sem correspondência em outra tabela | `order_items.product_id → products.product_id` |
| `accepted_values` | valores fora de um domínio | `status in [pending, shipped, delivered, canceled, returned]` |
| `range` | valores abaixo de um mínimo ou acima de um máximo | `quantity` entre 1 e 100 |
| `matches_reference` | valores que diferem de uma tabela de referência para a mesma chave | o preço da linha precisa ser igual ao preço de tabela do produto |
| `outlier_iqr` | valores fora das cercas de Tukey, opcionalmente em escala log | `unit_price_cents`, k = 3 |

Cada checagem tem uma severidade (`error` ou `warn`) e uma tolerância opcional `max_ratio`. A execução falha, e a CLI sai com código 1, apenas quando uma checagem de nível error quebra.

## Quickstart

```bash
uv sync
uv run shopflow-datagen --scale 1 --out data/sf1-dirty --dirty
uv run dq-engine check data/sf1-dirty --rules rules/shopflow.yml
uv run dq-engine check data/sf1-dirty --rules rules/shopflow.yml --json report.json --md report.md
uv run dq-engine evaluate data/sf1-dirty --rules rules/shopflow.yml   # avalia contra a verdade de referência
uv run pytest
```

Com Docker:

```bash
docker build -t dq-engine .
docker run --rm -v "$PWD/data:/data" dq-engine check /data/sf1-dirty --rules rules/shopflow.yml
```

## Resultados

Medido com [`bench/run.py`](bench/run.py) em um laptop (Intel Tiger Lake-H, 6 núcleos / 12 threads, 23,8 GB de RAM, Windows 11), 1 aquecimento e 3 execuções cronometradas. Números brutos em [`results/`](results/).

### Acurácia contra a verdade injetada

| Problema injetado | Checagem | Escala 1: injetado / encontrado | Escala 10: injetado / encontrado |
|---|---|---:|---:|
| e-mails nulos | `not_null(customers.email)` | 211 / 211 | 1.988 / 1.988 |
| canais nulos | `not_null(orders.channel)` | 788 / 788 | 8.990 / 8.990 |
| pedidos duplicados | `unique(orders.order_id)` | 505 / 505 | 4.921 / 4.921 |
| ids de produto órfãos | `foreign_key(order_items.product_id)` | 175 / 175 | 1.697 / 1.697 |
| preços x100 | `matches_reference(order_items.unit_price_cents)` | 160 / 160 | 1.789 / 1.789 |
| linhas com drift (coluna renomeada) | `schema(orders)` | 20.101 / 20.101 | 100.499 / 100.499 |
| nulos dentro da coluna renomeada | nenhuma: a coluna está fora do contrato | 189 / - | 991 / - |

A última linha é deliberada. No arquivo com drift, `channel` virou `sales_channel`, que não está no contrato, então nenhuma regra de nulo se aplica a ela; essas linhas já são sinalizadas pela checagem de esquema.

Esta avaliação também encontrou um bug na própria verdade de referência. A primeira versão do shopflow-datagen reportava 975 canais nulos, mas o motor encontrou 788. O gerador contava nulos antes de duplicar as linhas (duplicatas copiam seus nulos) e antes do arquivo com drift renomear a coluna (189 nulos foram para `sales_channel`). 788 + 189 = 977 = 975 + 2 linhas nulas duplicadas. A contagem foi corrigida em [shopflow-datagen](https://github.com/silvano-moraes-de-souza/shopflow-datagen/commit/10830d4).

### Regra de negócio contra estatística para preços fora da curva

Dados limpos do shopflow sempre vendem uma linha pelo preço de tabela do produto (um invariante testado no shopflow-datagen), então qualquer linha cujo preço difere do preço de tabela é um erro injetado. Isso dá verdade por linha para medir um detector estatístico contra a regra exata, na escala 10 (1,7 milhão de itens de pedido, 1.789 preços errados):

| Método | Verdadeiros positivos | Falsos positivos | Perdidos | Precisão | Recall |
|---|---:|---:|---:|---:|---:|
| `matches_reference` (preço de tabela) | 1.789 | 0 | 0 | 100% | 100% |
| IQR sobre log10(preço), k = 1,5 | 1.789 | 59.921 | 0 | 2,9% | 100% |
| IQR, k = 2 | 1.789 | 36.147 | 0 | 4,7% | 100% |
| IQR, k = 3 | 1.619 | 6.337 | 170 | 20,3% | 90,5% |
| IQR, k = 4 | 822 | 791 | 967 | 51,0% | 45,9% |
| IQR, k = 5 | 178 | 0 | 1.611 | 100% | 9,9% |

![regra vs IQR](docs/assets/outlier_methods.png)

Nenhum valor de k consegue os dois. Preços reais têm cauda pesada (um notebook caro é legítimo), então cercas largas perdem erros e cercas estreitas sinalizam os itens caros do catálogo. Em dados limpos a checagem com k = 3 ainda sinaliza 969 linhas na escala 1. É por isso que `outlier_iqr` é um aviso no arquivo de regras e a regra de preço de tabela é um erro: quando existe uma regra de negócio, ela vence uma distribuição.

### Tempo de execução

| Escala | Linhas | Mediana | Mín / máx | Linhas por segundo | Pico de RSS |
|---:|---:|---:|---:|---:|---:|
| 1 | 394.856 | 0,29 s | 0,27 / 0,35 s | 1,38M | 487 MB |
| 10 | 3.920.084 | 1,67 s | 1,66 / 1,71 s | 2,35M | 1.052 MB |
| 50 | 19.556.822 | 9,62 s | 9,43 / 10,19 s | 2,03M | 1.758 MB |

![tempo de execução](docs/assets/runtime_by_scale_median_s.png)

30 checagens sobre 19,5 milhões de linhas em menos de 10 segundos, em um único processo.

## Como funciona

**Leitura.** Cada pasta de tabela (`<table>/part-*.parquet` ou `.csv`) é lida de forma preguiçosa com Polars. Os part files são concatenados na diagonal, então arquivos com colunas diferentes (drift de esquema) ainda carregam, e cada linha carrega o nome do seu arquivo numa coluna `_part`. Uma checagem sobre a coluna `x` só olha as linhas dos arquivos que têm `x`. Sem isso, as 20.101 linhas com drift apareceriam como 20.101 canais nulos, e um problema seria relatado duas vezes com o nome errado.

**Checagem.** Cada checagem vira uma consulta Polars que conta as linhas em falha e guarda até 5 valores de amostra: um anti join para chaves estrangeiras, `is_duplicated` para unicidade, um inner join e uma comparação para `matches_reference`, quantis para as cercas de IQR.

**Pontuação.** Checagens de nível error pesam 3 e avisos pesam 1. A nota é a fração ponderada de checagens que passam. O status é FAIL se alguma checagem de erro falha, WARNING se só avisos falham, PASS caso contrário.

**Avaliação.** `dq-engine evaluate` mapeia cada problema no `_manifest.json` do shopflow-datagen para a checagem que deveria capturá-lo e compara as contagens, depois calcula precisão e recall das cercas de IQR para vários valores de k.

## Decisões de engenharia

| Decisão | Alternativas | Motivo |
|---|---|---|
| Regras em YAML, motor em código | Great Expectations, Soda, testes dbt | Essas são a escolha certa em produção. Construir o motor mostra o que elas fazem por baixo: como drift, nulos e joins interagem, e por que severidade e tolerância importam. |
| Lazy frames do Polars | pandas | Leituras preguiçosas leem só as colunas necessárias, e joins e agregações rodam multi-threaded: 2 milhões de linhas por segundo aqui. |
| Rastrear o arquivo de origem de cada linha | Tratar coluna ausente como nulos | Mantém drift de esquema e violações de nulo separados, então cada problema é relatado uma vez, pela checagem certa. |
| Severidade mais tolerância | Só passa ou falha | Nem toda regra merece parar um pipeline. Outliers estatísticos são aviso, chaves quebradas são erro. |
| Código de saída 1 em erro | Só relatório | O motor pode barrar uma carga em CI ou num orquestrador sem código extra. |
| Avaliar contra verdade injetada | Olhar uma amostra | Dá contagens exatas e precisão/recall, e capturou um bug de contagem no próprio gerador. |

## Testes

20 testes, 98% de cobertura:

| Teste | O que prova |
|---|---|
| parsing de regras | arquivos malformados falham com mensagem clara (tipo ausente, checagem desconhecida, severidade inválida, sem coluna) |
| cada checagem sobre dados feitos à mão | contagens e amostras exatas para drift de esquema, not_null condicional, unique, foreign key, accepted values, range, matches_reference, IQR |
| severidade e tolerância | warn vs fail, `max_ratio`, colunas ausentes relatadas como falhas |
| dados shopflow limpos | nenhuma checagem de nível error falha |
| dados shopflow sujos | os 6 problemas cobertos encontrados com a contagem exata |
| regra vs estatística | cercas frouxas capturam tudo mas são quase só falsos alarmes; cercas mais apertadas trocam recall por precisão |
| relatórios e CLI | saída em texto, Markdown e JSON; códigos de saída 0 em dados limpos, 1 em sujos, 2 sem verdade de referência |

O CI roda os testes em Python 3.11, 3.12 e 3.13, depois constrói a imagem Docker e roda o motor dentro dela: dados limpos precisam passar e dados sujos precisam falhar o gate.

## Limitações

- Cada checagem varre os dados de novo. Na escala 50 isso significa 1,8 GB de pico de memória; agrupar checagens por tabela em uma única consulta cortaria tempo e memória.
- A checagem de IQR calcula quantis sobre a coluna inteira; outliers dentro de uma categoria (um livro caro contra um notebook caro) precisariam de cercas agrupadas.
- Sem histórico: uma execução não se compara com a anterior, então uma taxa de nulos subindo devagar passa despercebida. Tendências e alertas são o dia 11.
- As regras cobrem estrutura e valores, não frescor ou volume (uma tabela que parou de crescer).

## Estrutura do projeto

```
src/data_quality_engine/
  dataset.py     leitura preguiçosa, concatenação ciente de drift
  rules.py       parsing e validação de regras YAML
  checks.py      os oito tipos de checagem
  engine.py      executa checagens, calcula nota e status
  report.py      saída em terminal, Markdown e JSON
  evaluate.py    comparação com verdade de referência, precisão/recall do IQR
  cli.py         comando dq-engine
rules/shopflow.yml   contrato e regras para o dataset shopflow
bench/               scripts de benchmark
results/             JSON bruto do benchmark
docs/                relatório de amostra e gráficos
```

## Parte da série

Dia 02 de [30 Dias de Dados e Engenharia de Software](https://github.com/silvano-moraes-de-souza/30-days-data-eng). Anterior: dia 01, [ecommerce-data-pipeline](https://github.com/silvano-moraes-de-souza/ecommerce-data-pipeline). Próximo: dia 03, Incremental ETL / CDC.

## Autor

Silvano Moraes de Souza · [GitHub](https://github.com/silvano-moraes-de-souza) · [Portfólio](https://silvanomsouza.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/silvano-moraes-de-souza)
