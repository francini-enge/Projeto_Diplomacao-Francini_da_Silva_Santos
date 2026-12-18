# Comparação de Heurística e Meta-heurísticas para Roteamento de Circuitos

Código do Trabalho de Conclusão de Curso em Engenharia Elétrica (UFRGS, 2026).

- **Autora:** Francini da Silva Santos
- **Orientador:** Prof. Dr. Tiago Oliveira Weber

O trabalho compara o roteamento de fios em uma grade multicamada feito por:
- **Meta-heurísticas:** Simulated Annealing (SA), Algoritmo Genético (GA) e Particle Swarm Optimization (PSO).
- **Heurística:** A*.
- **Híbridos:** A* + SA e A* ordenado pelo SA.

O roteamento é avaliado em duas versões do problema:
- **Versão simplificada (V1):** 3 níveis × 50 grades, com obstáculos e pinos sorteados.
- **Versão aplicada (V2):** 2 níveis × 50 grades, com os componentes do amplificador Miller e do folded cascode.

Cada grade é roteada em 3 repetições, com pesos fixos e com pesos dinâmicos. Depois, um Random Forest prevê o desempenho a partir das características da grade.

## Estrutura

| Pasta | Notebooks | O que fazem |
|---|---|---|
| `1_simulacao` | `Versao_Simplificada_pesos_fixos`, `Versao_Simplificada_pesos_dinamicos`, `Versao_Aplicada_pesos_fixos`, `Versao_Aplicada_pesos_dinamicos` | Geram as grades e as roteiam com SA, GA, PSO e A* |
| `2_hibridos` | `*_hibrido_teste_fracoes` | Teste preliminar das frações do A* + SA (30%, 50% e 70%) |
| | `*_hibrido_AstarSA` | A* + SA (30%) em todas as grades |
| | `*_Astar_ordenado_SA` | A* ordenado pelo SA em todas as grades |
| `3_consolidacao` | `juntar_repeticoes` | Junta as 3 repetições de cada experimento |
| | `consolidar_repeticoes` | Gera os resultados por grade, os normalizados para o Random Forest e a tabela-resumo |
| `4_analise` | `avaliacao_estatistica` | Estatística descritiva, Friedman e Wilcoxon com correção de Holm |
| | `pesos_fixos_x_dinamicos` | Compara as duas variantes de peso |
| | `violacoes_todos_metodos` | Tipos de violação nas execuções inviáveis |
| | `analise_falhas_Astar` | Natureza das violações do A* e figura das grades sem solução |
| `5_random_forest` | `random_forest` | Treino e avaliação do Random Forest (80/20 e validação cruzada) |

## Como executar

Os notebooks foram feitos para o **Google Colab**:

1. Copie a pasta do repositório para o Google Drive.
2. Em cada notebook, ajuste `PASTA_PROJETO` para o caminho dessa pasta dentro do Drive (padrão: `MyDrive/roteamento-circuitos`).
3. O notebook monta o Drive e grava tudo em `resultados/`, criada na raiz do repositório.

Fora do Colab (Jupyter local), a raiz do repositório é usada no lugar do Drive.

### Ordem de execução

1. **Simulação (`1_simulacao`):** rode cada notebook com `REP = 1`, `2` e `3`.
2. **Híbridos (`2_hibridos`):**
   - `hibrido_AstarSA` e `Astar_ordenado_SA`: com `REP = 1`, `2` e `3`.
   - `hibrido_teste_fracoes`: uma vez, depois da repetição 1 de pesos fixos.
3. **Consolidação:** `juntar_repeticoes`, depois `consolidar_repeticoes`.
4. **Análises (`4_analise`) e Random Forest:** em qualquer ordem.
   - `analise_falhas_Astar` lê o código dos notebooks de pesos fixos em `1_simulacao`.

Os notebooks de simulação salvam o CSV a cada grade. Se a sessão do Colab cair, basta rodar de novo: a execução retoma de onde parou.

### Pastas de resultados

| Pasta | Conteúdo |
|---|---|
| `resultados/simulacao/` | Um CSV por experimento e repetição (`V1_pesos_fixos_rep1.csv`, `hibrido_todos_V1_rep1.csv`, `sa_ordem_astar_V1_rep1.csv`, ...) |
| `resultados/consolidados/` | Um CSV por experimento, com as 3 repetições (coluna `rep`) |
| `resultados/consolidados/agregados/` | Resultados por grade, arquivos normalizados e tabela-resumo |
| `resultados/avaliacao/`, `violacoes/`, `analise_falhas_Astar/`, `random_forest/`, `hibridos/` | Saídas das análises |
| `resultados/imagens/` | Figuras das grades |

### Tempo de execução

Tempo por repetição, medido no computador da autora:

| Notebook | Versão simplificada | Versão aplicada |
|---|---|---|
| Simulação, pesos fixos | ~23 h (+ ~1 h do A*, só na repetição 1) | ~12 h (+ ~0,6 h do A*) |
| Simulação, pesos dinâmicos | ~20 h | ~11 h |
| A* + SA | ~4 h | ~2 h |
| A* ordenado pelo SA | ~9 h | ~3,6 h |

## Reprodutibilidade

- **Semente base:** `SEED = 42`.
- **Grades:** cada grade usa a semente `42·10⁶ + 10⁴·nível + (grade − 1)`. Essa semente é a mesma nas 3 repetições, então as grades são idênticas.
- **Métodos:** usam a semente da grade + 1, + 1001 e + 2001 nas repetições 1, 2 e 3.
- **A\*:** é determinístico. Roda só na repetição 1, e o `juntar_repeticoes` copia o resultado para as repetições 2 e 3.
- **A\* ordenado pelo SA:** para por tempo (`ORD_TIME_BUDGET`), então o número de avaliações, e com ele o resultado, depende da velocidade do computador.
- **SA, GA, PSO, A\* e A\* + SA:** com essas sementes, reproduzem os resultados do TCC.

## Dependências

Python 3 com as bibliotecas de `requirements.txt` (todas já vêm instaladas no Colab).

O Random Forest do TCC foi treinado com o **scikit-learn 1.6.1**. Nas versões mais novas, a acurácia do classificador com `class_weight="balanced"` muda. Para reproduzir no Colab:
1. Rode `!pip install scikit-learn==1.6.1`.
2. Reinicie a sessão antes de executar o notebook.
