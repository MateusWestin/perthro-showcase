# ᛈ Perthro — Analisador de Loterias

> **Perthro** é a runa do acaso, do sorteio e do destino ainda não revelado: o copo de onde se lançavam as sortes.

Perthro é um analisador estatístico da **Lotofácil** e do **Dia de Sorte**. Ele baixa o histórico de concursos, guarda tudo num banco local, calcula estatísticas (frequência, atrasos, somas, pares, primos, entropia), dá um score para cada dezena com modelos de machine learning e gera apostas com filtros, cobertura máxima e fechamento com garantia. Tudo numa interface em Streamlit que abre com dois cliques.

![Tela inicial do Perthro](docs/screenshots/1-inicio.webp)

## Como funciona

1. **Escolha a loteria** na barra lateral (Lotofácil ou Dia de Sorte) e clique em **Baixar/Atualizar**. Só os concursos novos são buscados na API pública e salvos em SQLite.
2. **Estatísticas.** Médias de soma, pares, ímpares, primos e moldura; dezenas mais quentes e mais frias por período.
3. **Gráficos.** Frequência de cada dezena, distribuição das somas e um heatmap de frequência por posição.
4. **Cobertura Máxima.** Mostra a chance exata de cada faixa de prêmio e monta lotes em que nenhum sorteio premia dois jogos ao mesmo tempo, o que aproveita ao máximo cada aposta.
5. **Fechamento** (Dia de Sorte). O menor lote que garante G acertos se C sorteadas caírem no grupo escolhido.
6. **Gerar Jogos, Simular Aposta e Apostas Salvas.** Gera jogos pelo score de ML com filtros estatísticos, confere uma aposta contra todo o histórico e compara o último lote salvo com o último resultado.
7. **Estratégia Base** (Lotofácil). Base de 10 dezenas + grupos A1, A2 e A3.

| Gráficos | Gerar jogos |
|---|---|
| ![Gráficos](docs/screenshots/2-graficos.webp) | ![Gerar jogos](docs/screenshots/3-gerar.webp) |

| Cobertura Máxima |
|---|
| ![Cobertura Máxima](docs/screenshots/4-cobertura.webp) |

> Os prints usam um histórico de exemplo gerado localmente, não os resultados oficiais.

## Stack

- Python 3, **Streamlit** para a interface
- pandas e NumPy para os dados, SQLite para persistência
- scikit-learn (Random Forest, Gradient Boosting), statsmodels e SciPy para o score das dezenas
- matplotlib e seaborn para os gráficos
- Requests para a coleta na API pública de resultados

## ⚠️ Aviso

Sorteios são eventos independentes. As estatísticas e os modelos ajudam a montar e diversificar apostas com critério, mas não aumentam a probabilidade real de acerto.

---

> 🔒 **O código-fonte deste projeto é privado.** Este repositório é uma vitrine pública com a descrição e as telas do produto.
>
> Feito por **[Mateus Westin](https://github.com/MateusWestin)** · [Maw Tech](https://www.mawtech.com.br) · [mateuswestin.com](https://mateuswestin.com/)
