# Desafio 02 — Análise sensorial de biscoito de polvilho

Projeto desenvolvido para o desafio **Investigue uma pergunta com Python**. Analisamos cinco formulações de biscoito de polvilho, também conhecido como peta, para identificar qual teve maior aceitação, quais atributos sensoriais se associaram à avaliação geral e se houve diferença estatística entre as amostras com maior e menor média.

## Equipe

- **Francisco Leonel Ferreira dos Santos** — Escolha da base, definição das perguntas e preparação dos dados (seções 1 a 3).
- **Evelly Victory Vieira Pinto** — Análise exploratória das duas primeiras perguntas (seção 4).
- **Alêsca Kamilly dos Reis Roque** — Estatística descritiva, visualizações da terceira pergunta e teste de hipótese (seções 5 e 6).

As conclusões, a reflexão e o README ficaram a cargo do trio.

## Base de dados

A análise utilizou **490 avaliações válidas** de **98 provadores**. Cada provador avaliou as cinco formulações, identificadas como **P1, P2, P3, P4 e P5**. Escolhemos essa base porque ela reúne notas de aceitação, intenção de compra e descritores sensoriais que ajudam a comparar as formulações.

| Arquivo | Conteúdo |
|---|---|
| `ACEITAÇÃO.csv` | Notas de aparência, aroma, sabor, textura e impressão global, além da intenção de compra. |
| `CATA.csv` | Termos sensoriais marcados pelos provadores para cada amostra. |
| `TERMOS.csv` | Contagem de marcações de cada termo por amostra. |

Os três CSVs originais estão na pasta `dados/`. Na preparação, removemos linhas auxiliares, padronizamos nomes e rótulos e convertemos as notas para valores numéricos. Os arquivos tratados foram gerados separadamente.

## Perguntas e principais resultados

| Pergunta | Resultado |
|---|---|
| **1. Qual amostra teve a maior aceitação geral e a maior intenção de compra?** | A **P5** liderou nos dois indicadores, com média de **6,38 de 9** na impressão global e **4,00 de 5** na intenção de compra. A **P3** ficou em segundo lugar nos dois indicadores. |
| **2. Qual atributo sensorial mais se relacionou com a impressão global e quais termos descreveram as amostras mais bem avaliadas?** | **Sabor** teve a maior correlação de Pearson (**r = 0,802**), seguido por **textura** (**r = 0,768**). **Textura crocante** foi o termo mais marcado na P5 e na P3 e também na P1, que teve a menor média de impressão global. |
| **3. A impressão global diferiu entre a P5, com a maior média, e a P1, com a menor?** | O **teste de Wilcoxon pareado** indicou diferença estatisticamente significativa (**p = 0,0017** e **p ajustado = 0,017** após a correção de Bonferroni). Em média, a P5 ficou **0,68 ponto** acima da P1, com tamanho de efeito pequeno. |

## Conclusões e limitações

A **P5** é a principal candidata para uma nova rodada de testes com consumidores. A **P3** pode ser incluída em uma comparação direta, pois ficou em segundo lugar tanto na impressão global quanto na intenção de compra. Sabor e textura são atributos a acompanhar em testes de ajustes na receita.

Os resultados se referem aos 98 provadores participantes. A comparação entre P5 e P1 deixa em aberto como a P5 se compara individualmente a P2, P3 e P4. As correlações descrevem associações nas notas. Para medir o efeito de alterar um atributo da receita, seria necessário um novo experimento. Devido a inconsistências de identificação na aba CATA, usamos as contagens agregadas da aba TERMOS para descrever as amostras.

## Como executar

1. Baixe ou clone o repositório.
2. Mantenha o arquivo `desafio02_biscoito_polvilho.ipynb` e a pasta `dados/` no mesmo diretório.
3. Abra o notebook no Jupyter ou no Google Colab. Se estiver no Colab, configure a pasta de trabalho para o diretório do projeto, de modo que os caminhos relativos `dados/...` funcionem.
4. Use **Reiniciar e executar tudo** para rodar a análise do início ao fim.

A análise usa **Python**, **pandas**, **NumPy**, **Matplotlib** e **SciPy**.
