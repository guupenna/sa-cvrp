# sa-cvrp

Simulated Annealing para o Problema de Roteamento de Veículos Capacitados (CVRP).

Trabalho 2 da disciplina de Meta-heurísticas (DI/UFES, 2026/2), feito por Gustavo Penna e
Antônio Ferreira.

## O que tem aqui

```
T2_CVRP_SA.ipynb     notebook com todo o código, os testes e os experimentos
instancias/          instâncias dos conjuntos A, B e F da CVRPLIB (53 no total)
resultados/          CSVs gerados pelos experimentos
  antigos/           resultados da primeira versão, sem o fator 5 no lambda
figuras/             gráficos usados no artigo e nos slides
```

Arquivos em `resultados/`:

- `calibracao.csv`: as 81 execuções da calibração (27 combinações x 3 instâncias)
- `execucoes.csv`: as 265 execuções finais (53 instâncias x 5 sementes)
- `historicos.csv`: evolução da melhor solução em cada execução final
- `resultados.csv`: tabela final por instância (Min5, Média5, tempos e gaps)
- `ttt.csv` e `ttt_sem_reaquecimento.csv`: as 100 execuções do TTT-plot na B-n50-k7, com e sem
  reaquecimento

## O algoritmo

- Solução representada como lista de rotas, com o depósito implícito e sempre K rotas
- Capacidade tratada por penalidade: f = distância + λ · excesso, com
  λ = 5 · distância média / demanda média
- Solução inicial pelo vizinho mais próximo adaptado para K rotas
- Vizinhança com relocate, swap e 2-opt (1/3 de chance cada), avaliados em O(1)
- Temperatura inicial T0 = -Δmédio / ln(p0), resfriamento geométrico e reaquecimento quando
  T < 0,01
- Parada com 20 milhões de iterações ou 5 milhões sem melhora

Parâmetros escolhidos na calibração: p0 = 0,6, α = 0,99 e SAmax = 20n.

## Como rodar

Usamos Python 3.13. O algoritmo usa só a biblioteca padrão, e pandas e matplotlib servem para as
tabelas e os gráficos:

```
pip install jupyter pandas matplotlib
jupyter notebook T2_CVRP_SA.ipynb
```

Algumas observações:

- As execuções rodam em paralelo com `multiprocessing` (6 processos, modo `fork`), então o
  notebook precisa de Linux ou macOS. No Windows dá para usar o WSL ou o Google Colab.
- Cada execução é gravada no CSV assim que termina. Se o CSV já existir, o notebook pula as
  execuções que já estão nele. Para refazer tudo do zero, apague os CSVs de `resultados/`.
- Tempos aproximados na nossa máquina (Ryzen 7 5825U, 6 processos): calibração uns 40 min,
  execução final uns 25 min e TTT poucos minutos.
- As sementes são fixas (a execução i usa a semente i), então os resultados podem ser repetidos.

## Resultados

Nas 53 instâncias, a melhor das 5 execuções ficou em média a 0,65% do ótimo e a média das
execuções a 1,33%. O ótimo foi encontrado em 24 instâncias. A tabela completa está em
`resultados/resultados.csv`.

| Conjunto | Instâncias | gap Min5 | gap Média5 | Ótimo no Min5 |
|----------|-----------:|---------:|-----------:|--------------:|
| A        | 27         | 0,71%    | 1,16%      | 13            |
| B        | 23         | 0,41%    | 1,25%      | 10            |
| F        | 3          | 1,87%    | 3,32%      | 1             |
| Total    | 53         | 0,65%    | 1,33%      | 24            |

## Referências das instâncias

- Augerat, P. et al. (1995). Computational results with a branch and cut code for the capacitated
  vehicle routing problem. Relatório RR 949-M, Université Joseph Fourier, Grenoble.
- Fisher, M. L. (1994). Optimal solution of vehicle routing problems using minimum K-trees.
  Operations Research, 42(4), 626-642.
- CVRPLIB: https://galgos.inf.puc-rio.br/cvrplib/index.php/en/instances
