## Preparação do Ambiente

Crie e ative um ambiente virtual:

```bash
python3 -m venv venv
```
No Windows:
```bash
venv\Scripts\activate
```

No Linux ou macOS:

```bash
source venv/bin/activate
```

Instale as bibliotecas utilizadas:
(requirements.txt foi gerado utilizando o comando pip freeze > requirements.txt)

```bash
pip install -r requirements.txt
```

## Exploração Inicial, Estrutura e Características dos Dados

A base fornecida contém 63 notícias, com os seguintes campos:

| Campo | Descrição |
|---|---|
| `id` | Identificador da notícia |
| `titulo` | Título da notícia |
| `texto` | Conteúdo textual |
| `categoria` | Categoria temática |
| `data` | Data de publicação |
| `fonte` | Fonte da notícia |

Na exploração inicial, foram identificadas:

- 63 notícias no total;
- 50 notícias com categorias definidas;
- 13 notícias sem categoria;
- 6 categorias distintas.

Distribuição das notícias categorizadas:

| Categoria | Quantidade |
|---|---:|
| Inflação | 9 |
| Atividade Econômica | 9 |
| Contas Públicas | 8 |
| Mercado de Trabalho | 8 |
| Política Monetária | 8 |
| Setor Externo e Câmbio | 8 |

Apesar da quantidade pequena de dados, a distribuição é relativamente equilibrada entre as classes.

## Etapa 1: Limpeza e tratamento dos textos

Inicialmente, foi implementada a função `limpar_texto()` para padronizar os textos e remover tudo o que poderia gerar ruído.

As operações realizadas foram:

- Decodificação de entidades HTML, como `&ndash;` e `&agrave;`;
- Remoção de tags HTML com `BeautifulSoup`;
- Normalização Unicode utilizando NFKC para padronização adequada a leitura natural e para facilitar os próximos passos;
- Remoção de URLs;
- Remoção de caracteres de controle;
- Normalização de espaços em branco;
- Remoção de espaços nas extremidades.

A intenção foi reduzir ruídos de formatação e preparar os textos para as etapas seguintes.

O resultado foi salvo em `dados/noticias_limpas.json`, preservando os demais campos da base.

## Etapa 2: Geração de Embeddings

Para a busca semântica, foi utilizado o modelo:

`sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2`

A escolha de um modelo multilíngue permite trabalhar com textos e consultas em português.

Os embeddings foram gerados a partir do conteúdo textual das 63 notícias, utilizando:

- `batch_size=32`;
- `convert_to_numpy=True`;
- `normalize_embeddings=True`.

Os parâmetros acima foram escolhidos meramente seguindo alguns exemplos encontrados na internet e na documentação.

O resultado foi uma matriz de dimensões **(63, 384)**, ou seja, um vetor de 384 dimensões para cada notícia.

Os embeddings foram normalizados e armazenados em `dados/embeddings.npz`, juntamente com os identificadores das notícias.

A normalização permite calcular a similaridade de cosseno por meio do produto interno entre os vetores.

## Etapa 3: Motor de Busca Semântico

A função `busca_semantica()` recebe uma consulta textual, gera seu embedding e calcula a similaridade de cosseno em relação aos embeddings das notícias.

A operação central é:

```python
scores = embeddings @ consulta_embedding
```

Em seguida, são recuperados os documentos com os maiores valores de similaridade.

O parâmetro `top_k` determina a quantidade de resultados retornados. Foi utilizado `top_k=3` nos experimentos conforme orientado no desafio.

A função também realiza algumas validações:
- A consulta deve ser uma string não vazia.
- `top_k` deve ser maior que zero.
- A quantidade de documentos deve corresponder à quantidade de embeddings.

## Etapa 4 — Classificação de Temas

Para a classificação, os dados foram divididos em dois conjuntos:

- **Treinamento:** 50 notícias com categorias conhecidas.
- **Previsão:** 13 notícias sem categoria.

Foi utilizado o conteúdo do campo `texto` como variável de entrada (`x`) e o campo `categoria` como variável-alvo (`y`).

A representação textual utilizada foi o TF-IDF, configurado com:

```python
TfidfVectorizer(
    lowercase=True,
    strip_accents="unicode",
    ngram_range=(1, 2),
    sublinear_tf=True
)
```

As principais decisões foram:

- `lowercase=True`: converte os textos para letras minúsculas.
- `strip_accents="unicode"`: remove acentos.
- `ngram_range=(1, 2)`: considera unigramas e bigramas.
- `sublinear_tf=True`: aplica escala logarítmica à frequência dos termos.

Foram comparados três classificadores:

**LinearSVC**

Escolhido por seu desempenho em problemas de classificação textual, especialmente em espaços vetoriais de alta dimensionalidade.

**LogisticRegression**

Incluído como alternativa linear, com capacidade de fornecer probabilidades de classe por meio de `predict_proba()`.

**MultinomialNB**

Incluído por ser um algoritmo tradicional de classificação de textos e uma alternativa interessante em conjuntos de dados pequenos.

Os modelos foram configurados com `class_weight="balanced"` nos casos de LinearSVC e Regressão Logística.

## Etapa 4.1: Estratégia de validação

Como a base possui apenas 50 exemplos categorizados, foi utilizada validação cruzada estratificada com cinco folds:

```python
StratifiedKFold(
    n_splits=5,
    shuffle=True,
    random_state=42
)
```

Essa estratégia foi escolhida em vez de uma divisão simples entre treinamento, validação e teste, pois uma divisão tradicional reduziria ainda mais a quantidade de exemplos disponíveis para treinamento e avaliação.

Em cada rodada, aproximadamente 40 notícias são utilizadas para treinamento e 10 para validação.

A estratificação procura preservar a proporção das categorias em cada fold.

O TF-IDF foi colocado dentro de um `Pipeline` junto com o classificador. Dessa maneira, o vocabulário e os pesos IDF são ajustados exclusivamente com os dados de treinamento de cada fold, evitando vazamento de informação da validação.

Foram utilizadas duas métricas:

- **Accuracy:** proporção de classificações corretas.
- **F1-macro:** média aritmética do F1-score das classes, atribuindo o mesmo peso a cada categoria.

O F1-macro foi considerado especialmente importante porque permite avaliar o desempenho do classificador em todas as categorias, sem deixar que uma classe com mais exemplos domine o resultado e assim, assegura que o modelo seja útil de forma uniforme para classificar notícias ou textos de qualquer um desses temas.

## Resultados obtidos

### Resultados da busca semântica

Foram realizadas quatro consultas para avaliar a capacidade de recuperação de notícias relacionadas ao significado da pesquisa.

#### Consulta 1 — déficit fiscal e endividamento do governo

| Posição | Notícia | Categoria | Similaridade |
|---|---|---|---:|
| 1 | Despesa com juros da dívida pública chega a 6,2% do PIB em doze meses | Contas Públicas | 0,7468 |
| 2 | Governo central tem déficit primário de R$ 18,4 bilhões em maio | Contas Públicas | 0,7426 |
| 3 | Projeção de déficit primário para 2025 sobe para 0,7% do PIB, mostra consenso de mercado | Contas Públicas | 0,6991 |

Foi o resultado mais consistente. As três notícias recuperadas pertencem à categoria Contas Públicas e apresentam relação direta com a consulta.

#### Consulta 2 — queda da atividade industrial

| Posição | Notícia | Categoria | Similaridade |
|---|---|---|---:|
| 1 | Indústria fecha vagas em dois meses seguidos, mostram dados do Caged | Mercado de Trabalho | 0,7532 |
| 2 | INCC-M sobe 0,62% e custo da construção reflete reajuste da mão de obra | Sem categoria | 0,5987 |
| 3 | Produção industrial recua 0,9% em abril e interrompe sequência de altas | Atividade Econômica | 0,5920 |

A terceira notícia é diretamente relacionada à consulta, mas apareceu somente na terceira posição. A primeira notícia trata do mercado de trabalho na indústria, o que demonstra que o modelo consegue identificar relações contextuais, mas nem sempre prioriza o aspecto principal da pesquisa.

#### Consulta 3 — valorização do dólar e impacto nas exportações

| Posição | Notícia | Categoria | Similaridade |
|---|---|---|---:|
| 1 | Dólar fecha acima de R$ 5,50 com aversão a risco no exterior | Sem categoria | 0,6089 |
| 2 | Nota curta | Sem categoria | 0,5786 |
| 3 | Real tem a maior desvalorização entre moedas emergentes em 2024 | Setor Externo e Câmbio | 0,5700 |

O primeiro resultado possui relação com o comportamento do dólar. A segunda notícia, intitulada apenas "Nota curta" e contendo apenas a palavra "Dólar" foi recupareda, mas não sei se seria adequado. A terceira notícia está relacionada ao tema, mas não aparece entre os primeiros resultados.

#### Consulta 4 — empregos no setor de serviço

| Posição | Notícia | Categoria | Similaridade |
|---|---|---|---:|
| 1 | Indústria fecha vagas em dois meses seguidos, mostram dados do Caged | Mercado de Trabalho | 0,5384 |
| 2 | Setor de serviços lidera a abertura de vagas e responde por 60% do saldo do ano | Mercado de Trabalho | 0,5114 |
| 3 | Subutilização da força de trabalho cai para 15,7% e é a menor desde 2015 | Mercado de Trabalho | 0,4578 |

Embora os três resultados pertençam à categoria Mercado de Trabalho, a notícia mais diretamente relacionada à consulta apareceu na segunda posição. Isso indica que a similaridade semântica não garante necessariamente a melhor ordenação das notícias.

### Comparação dos classificadores

Os resultados médios da validação cruzada foram:

| Modelo | Accuracy | F1-macro | Desvio-padrão do F1 |
|---|---:|---:|---:|
| LogisticRegression | 0,56 | **0,537778** | 0,094634 |
| LinearSVC | 0,56 | 0,533333 | **0,077220** |
| MultinomialNB | 0,38 | 0,378333 | 0,127734 |

A Regressão Logística apresentou o maior F1-macro médio, enquanto o LinearSVC apresentou o menor desvio-padrão entre os folds.

A diferença entre os F1-macro dos dois modelos lineares foi pequena, aproximadamente 0,0044.

O LinearSVC foi escolhido para o treinamento final considerando sua menor variação entre os folds. Essa decisão privilegia a estabilidade observada, embora não seja possível afirmar que o modelo seja estatisticamente superior à Regressão Logística.

O MultinomialNB apresentou desempenho inferior aos demais modelos.

### Avaliação do LinearSVC

Para analisar o desempenho por categoria, foram geradas previsões out-of-fold utilizando `cross_val_predict`.

O relatório de classificação foi:

| Categoria | Precision | Recall | F1-score | Support |
|---|---:|---:|---:|---:|
| Atividade Econômica | 0,00 | 0,00 | 0,00 | 9 |
| Contas Públicas | 1,00 | 0,62 | 0,77 | 8 |
| Inflação | 0,50 | 0,67 | 0,57 | 9 |
| Mercado de Trabalho | 0,75 | 0,75 | 0,75 | 8 |
| Política Monetária | 0,67 | 0,75 | 0,71 | 8 |
| Setor Externo e Câmbio | 0,45 | 0,62 | 0,53 | 8 |
| **Macro average** | **0,56** | **0,57** | **0,55** | **50** |

A acurácia geral foi de 0,56.

Um ponto crítico é o desempenho da categoria Atividade Econômica, que apresentou precision, recall e F1-score iguais a zero. Isso significa que o modelo não acertou nenhuma das nove notícias dessa categoria nas previsões out-of-fold.

Em contrapartida, Contas Públicas apresentou precision de 1,00, indicando que todas as notícias classificadas pelo modelo nessa categoria estavam corretas, embora o recall de 0,62 demonstre que parte das notícias reais dessa classe não foi recuperada.

### 5.4. Modelo final e previsões

Após a comparação, o LinearSVC foi ajustado utilizando todas as 50 notícias categorizadas.

O pipeline completo foi salvo em:

```text
melhor_modelo_LinearSVC.pkl
```

O arquivo contém tanto o vetorizador TF-IDF quanto o classificador.

As 13 notícias sem categoria foram então classificadas, e suas previsões foram exportadas para:

```text
resultado/previsoes.json
```
Id	Categoria prevista
4	Mercado de Trabalho
16	Política Monetária
22	Setor Externo e Câmbio
27	Contas Públicas
29	Mercado de Trabalho
31	Atividade Econômica
33	Mercado de Trabalho
37	Política Monetária
41	Inflação
42	Inflação
47	Mercado de Trabalho
60	Contas Públicas
61	Setor Externo e Câmbio

## Avaliação crítica

# Pontos Positivos

- A limpeza dos textos conseguiu remover elementos de formatação HTML, URLs e caracteres de controle, deixando os documentos mais adequados para as etapas de PLN.

- A utilização de embeddings permitiu recuperar notícias relacionadas ao significado das consultas, e não apenas à ocorrência literal das palavras.

- A comparação entre três algoritmos permitiu observar diferenças de desempenho e evitar a escolha arbitrária de um único classificador.

- A validação cruzada estratificada aproveitou melhor a pequena quantidade de exemplos disponíveis. O uso de um pipeline também evitou que o TF-IDF fosse ajustado utilizando dados dos folds de validação.

- A utilização de `random_state=42`, o armazenamento dos embeddings e a exportação do modelo treinado facilitam a repetição dos experimentos e a utilização posterior da solução.

# Pontos Negativos

- Algumas consultas não apresentaram uma ordenação satisfatória. Em alguns casos, notícias não relacionadas diretamente ao assunto apareceram antes de documentos mais relevantes.

- O F1-macro próximo de 0,54 indica desempenho moderado. A categoria Atividade Econômica apresentou resultado ruim, com F1-score igual a zero. Seria mais prudente tratar as previsões finais com sugestões automatizadas, e não classificações finais.


## Possíveis melhorias

- A principal melhoria seria aumentar a quantidade de notícias categorizadas, buscando exemplos mais variados e representativos de cada classe.

- Poderia ser interessante incorporar os títulos aos textos utilizados na classificação, já que eles costumam resumir bem o tema principal da notícia.

Na busca semântica seria interessante:

- Comparar diferentes modelos de embeddings;
- Avaliar modelos específicos para português;
- Testar diferentes valores de `top_k`;

Também seria interessante avaliar as notícias recuperados com julgamento humano, já que o score de similaridade não representa diretamente uma 



