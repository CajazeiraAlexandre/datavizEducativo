# Metodologia

**Trabalho:** Ciência e pós-graduação no Brasil, governo a governo
**Autor(a):** Prof. Alexandre Cajazeira · Tópicos Especiais I, IFPI/SRN, 2026.2 (exemplo preenchido)
**Página:** `index.html` desta pasta (também publicada em https://cajazeiraalexandre.github.io/pilotos/ciencia-e-pos-graduacao/)

## Pergunta e hipóteses

- Pergunta: o investimento público federal em pesquisa, ciência e tecnologia cresceu ao longo do tempo? Em quais governos? Além do orçamento, bolsas e titulados cresceram ou não?
- Hipótese 1 (e o que a contrariaria): o investimento, corrigido pela inflação, cresceu em todos os governos desde 2003. Contraria: pelo menos um governo com variação negativa.
- Hipótese 2 (e o que a contrariaria): as bolsas acompanham o dinheiro no mesmo período, e os doutores titulados, cerca de quatro anos depois. Contraria: bolsas em alta com o investimento em queda; ou titulados que não mudam de rumo quatro anos depois de uma queda do investimento.

## Fontes

| Base | Órgão | Endereço do arquivo | Baixada em |
|---|---|---|---|
| Indicadores Nacionais de CT&I, edição 2025 (116 tabelas: investimento federal 2000–2023, bolsas, programas, titulados, PIB) | MCTI | https://www.gov.br/mcti/pt-br/acesso-a-informacao/dados-abertos/dados-abertos/arquivos/indicadores_cti/INDICADORES_CTI_PUB_2025.zip | 15/10/2026 |
| Despesa por órgão (valores pagos pela CAPES, 2014–2025) | Portal da Transparência (CGU) | https://api.portaldatransparencia.gov.br/ | 15/10/2026 |
| Bolsas e programas | CAPES, dados abertos | https://dadosabertos.capes.gov.br/ | 14/10/2026 |
| IPCA mensal, para corrigir os valores | IBGE | https://sidra.ibge.gov.br/tabela/1737 | consulta guardada |
| População por estado, para a taxa por 100 mil | IBGE, Censo 2022 | https://censo2022.ibge.gov.br/ | 07/10/2026 |

As três tabelas de análise que o notebook lê estão em `dados/`: `investimento_anual.csv`, `bolsas_e_pos_anual.csv` e `doutores_por_uf_2024.csv`.

## Checagem

- O que é uma linha: um ano (investimento; bolsas e pós-graduação) ou um estado (doutores em 2024).
- Cobertura (anos, lugares): investimento de 2000 a 2023; bolsas e pós-graduação de 2000 a 2024; 27 estados.
- Ausentes: nenhuma célula vazia e nenhum ano repetido.
- Um total conferido com a fonte: as duas partes do investimento somam o total publicado (maior diferença: R$ 0,01); os 27 estados somam os 25.915 doutores titulados do Brasil em 2024.
- Problema encontrado nos dados e o que fiz com ele: na base oficial de 2024, o Amapá aparece com 1.198 titulados para 12 programas (99,8 por programa; nos outros estados, de 15 a 23) e o Amazonas, com 131 para 69. Os valores estavam trocados entre os dois: foram destrocados, com aviso na página. A soma do Brasil não muda. É a única correção do trabalho: nada foi estimado nem completado.
- Duas fontes oficiais, dois números: para o MCTI em 2014, uma tabela do ministério dá R$ 8,92 bilhões (empenhado) e o Portal da Transparência, R$ 11,63 bilhões (pago). A série do MCTI é o fio principal, e cada gráfico diz qual estágio da despesa usa.

## Decisões

- Unidade de análise e recorte: o ano, no governo federal, de 2000 a 2023 (investimento) e de 2000 a 2024 (bolsas e pós-graduação); 2002 é o ponto de partida. Cada ano fica com quem governou a maior parte dele; 2016 conta para o governo Temer.
- Indicador (o que vai em cima, o que vai embaixo, a unidade): variação percentual em cada governo = valor do último ano do mandato com dado ÷ valor do último ano do governo anterior − 1. Investimento em reais de setembro de 2026 (cada ano multiplicado pelo IPCA de setembro de 2026 dividido pelo IPCA médio do ano) e em % do PIB. Nos estados: doutores titulados ÷ população do Censo 2022 × 100 mil.
- O total do investimento é o do MCTI (valores empenhados), sem o crédito reembolsável do FNDCT (em 2024, R$ 6,4 bilhões dos R$ 12,7 bilhões do fundo eram empréstimos). Cerca de 40% do total é a estimativa do MCTI para a pós-graduação nas universidades; as duas partes aparecem separadas.
- Titulados comparados com o investimento de quatro anos antes, porque um doutorado dura cerca de quatro anos.
- Medida de localização e de dispersão, e por quê: nos estados, mediana (8,0) e IQR (8,9), porque a distribuição é assimétrica: a média (9,8) fica acima da mediana, puxada por poucos estados; desvio padrão de 6,7.
- Valores atípicos (quantos, quem são; ficaram na tabela): um, o Distrito Federal (27,9 por 100 mil; limite superior de 27,4 pela regra de 1,5 × IQR). Está sinalizado e ficou na tabela e no mapa.
- O governo iniciado em 2023 só tem parte do mandato na base; isso é dito em todo gráfico por governo.

## Resultado

- Hipótese 1: contrariada. O investimento corrigido caiu em dois dos cinco governos (−15,8% em 2016–2018 e −8,6% em 2019–2022).
- Hipótese 2: corroborada para as bolsas (nos cinco governos, andaram no mesmo sentido do investimento); para os titulados, compatível, mas inconclusiva (−5,9% entre 2019 e 2022, quatro anos depois da queda de 15,8% no investimento).
- O que os dados não permitem concluir: por que o investimento subiu ou caiu; quanto da queda dos titulados vem do orçamento e quanto da pandemia, já que quase toda ela está em 2020 (de 24.432 para 20.075). A última janela (2022–2024) tem só dois dos quatro anos. É descrição, não explicação.

## Como refazer

1. As três tabelas estão em `dados/` e no endereço público que o notebook usa.
2. Abra `analise.ipynb` no Colab e execute tudo: os números são os desta página.

Quem refizer a correção pela inflação com um IPCA mais recente vai encontrar outros valores em reais (todos um pouco maiores, na mesma proporção). As variações percentuais e o percentual do PIB não mudam.

## Uso de IA

O Claude (Claude Code, Anthropic) foi usado para levantar as fontes, escrever o código de preparo dos dados e redigir versões dos textos, sob revisão do autor. A pergunta, os recortes, as decisões de método, o roteiro e a verificação dos números são do autor. A responsabilidade pelo conteúdo é do autor; a IA não é autora.
