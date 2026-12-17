# Painel do Setor de Móveis — CNAE 31 (fabricação)

Painel executivo estático (sem framework, sem build step de JS) sobre a
fabricação de móveis no Brasil. O comércio de móveis (atacado e varejo) não
entra. Construído a partir do painel de calçados, com o mesmo código.

| Recorte | Código no painel | O que soma |
|---|---|---|
| Móveis - Total | `total` | as 4 classes (divisão 31 inteira) |
| Móveis de madeira | `3101` | classe 31.01 |
| Móveis de metal | `3102` | classe 31.02 |
| Móveis de outros materiais | `3103` | classe 31.03 (plástico, bambu, vime etc.) |
| Colchões | `3104` | classe 31.04 |

Móveis são uma divisão CNAE própria: PIM-PF (3.31), IPP, PINTEC e PIA-Empresa da
divisão 31 são exatamente do setor.

**Versão preliminar:** a faixa do topo vem do campo `aviso_preliminar` de
`config_painel.json`. Para tirá-la, apague o campo. O setor não tem diagnóstico
setorial, então a aba correspondente fica oculta.

## Cesta de produtos (comércio exterior e produção)

Não existe correspondência oficial entre atividade (CNAE) e produto (NCM). A
cesta segue o algoritmo por produto da FIESP, setor "Móveis", componentes 2105 a
2124, mais as NCMs sucessoras do SH 2022. Cada componente está na classe do seu
material. A lista completa está em `cesta_componentes.csv` e as regras em
`../Setor Moveis/2_Scripts/config_setor.R`.

**A validar com quem conhece o setor:** as partes de móveis e de assentos de outras
matérias (9403.99 e 9401.99) ficam em Móveis de metal (componente 2112 do algoritmo).

**Decidido em 17/12/2026:** os móveis médicos e odontológicos e as cadeiras de salão
(NCM 9402, componente 2113) entram na cesta, em Móveis de metal. A produção entra
junto (PRODLIST 3102.2090, 3102.2200 e 3250.2240), então o mercado doméstico compara
os mesmos produtos. O 3250.2240 é da classe 32.50: emprego, receita e crédito do
painel são da divisão 31 e não o incluem.

**Decidido em 16/12/2026:** as partes de assentos que não são de madeira (9401.90.90
e 9401.99) entram na cesta, como no algoritmo. Cuidado ao ler: a NCM não separa as
peças de bancos de veículos, que parecem ser a maior parte (em 2025, US$ 328 milhões
de importação, com 17% entrando por Pernambuco e só 6% por Santa Catarina). A
produção dessas peças é da classe 29.49 e não está na cesta PRODLIST, então a
penetração da importação em Móveis de metal fica superestimada.

Os assentos prontos para veículos (9401.10 e 9401.20), os painéis de madeira (4410,
4411) e as máquinas para madeira (8465) aparecem como produtos relacionados, fora do
setor.

O comércio por município usa só a posição 9403, porque o arquivo do MDIC não abre
o SH4: o 9401 traria bancos de veículos e o 9404, travesseiros e edredons.

## Aba Cadeia Produtiva

Contas Nacionais do IBGE (TRU nível 68, 2010–2021, e MIP 2015), configurada em
`cadeia_config.json`: produto 31801 (móveis) e atividade 3180 (móveis e indústrias
diversas). Em 2021, 71% dos móveis foram para o consumo das famílias, 16% para
investimento de empresas e governos e 5% para exportação.

## Estrutura

```
config_painel.json      Tudo o que é específico do setor (divisão, CNAEs, totais, rótulos, prefixos de arquivo, notas)
cadeia_config.json      Aba Cadeia Produtiva e pesos do cenário de demanda do simulador
cesta_componentes.csv   NCM e PRODLIST de cada produto (componente do algoritmo da FIESP) e a classe CNAE dele
3_Dados_Tratados_CSV/   CSVs tratados, separador ';' e decimal ','
build_data.py           Lê os CSVs e gera data/data.json, data/setores/*.json e data/energia/*.json
build_downloads.py      Lê os CSVs e gera data/downloads/*.xlsx (botão "Baixar dados" de cada seção)
extrair_cadeia.py       Gera os CSVs Cadeia_* a partir das tabelas do IBGE (TRU/MIP)
index.html, css/, js/   O site (js/charts.js: gráficos SVG; js/main.js: filtros, cálculos e gráficos)
tests/test_build_data.py Testes de fumaça do pipeline (pytest)
ATUALIZACAO.md          Como atualizar os dados, fonte por fonte
```

A coleta fica ao lado, em `../Setor Moveis/` (fora do git): `2_Scripts/` com os
scripts em R e Python e `config_setor.R`, o único arquivo que muda de um setor
para outro. Os caches de microdados grandes (Comex Stat bruto, TRU, PIA-Produto,
PINTEC) são compartilhados com a pasta do painel de celulose e papel por junção
de diretório; a RAIS e o CAGED baixam numa pasta própria.

## Como regenerar os dados

Pré-requisito: Python 3.10+.

```powershell
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
.venv\Scripts\python build_data.py
.venv\Scripts\python build_downloads.py
```

## Como rodar localmente

```powershell
.venv\Scripts\python -m http.server 8799
```

Abre em `http://localhost:8799`.

## Testes

```powershell
.venv\Scripts\python -m pytest
```

## Fontes de dados

| Bloco | Base | Cobertura |
|---|---|---|
| Produção física | IBGE — PIM-PF, divisão 3.31 (índice) | mensal, desde 2002 |
| Financeiro | IBGE — PIA-Empresa (divisão 31; por classe em 2007–2024) | anual |
| Emprego formal | RAIS (microdados públicos do PDET, FTP) | 2006 em diante (anual) |
| CAGED | CAGED + Novo CAGED (microdados públicos do PDET, FTP) | jan/2008 em diante (mensal) |
| Comércio exterior | MDIC — Comex Stat, por cesta de NCM | 2006 em diante (anual, ano corrente parcial) |
| Comércio exterior (contexto mundial) | UN Comtrade (proxy por HS) | 2015–2024 (anual) |
| Mercado doméstico | IBGE — PIA-Produto + Comex Stat | 2007–2024 (anual) |
| Inovação | IBGE — PINTEC Semestral (divisão 31) | 2021 em diante |
| Energia Industrial | EPE (consumo) + MME/ANEEL (tarifa média faturada) | 2012 em diante (mensal) |
| BNDES | Desembolsos por UF/porte/instrumento | anual |
| Cadeia Produtiva | IBGE — TRU nível 68 + MIP 2015 | 2010–2021 (anual) |

## Publicação (GitHub Pages)

`.github/workflows/build.yml` roda os testes, regenera `data/` e publica o site
a cada push na branch `main`. Ainda não há repositório no GitHub para este painel.
