# Project 3 — comparação de extração

A versão A usa o semi-Markov CRF já treinado no Project 2; a versão B usa o
encoder congelado `microsoft/BiomedNLP-BiomedBERT-base-uncased-abstract-fulltext`
e uma cabeça linear BIO treinada no `flat-gold-v1`. As duas usam os mesmos
folds de desenvolvimento e o mesmo k-NN de relações treinado com gold. As
métricas de entidades e relações são estritas; grafos seguem JSONL v2. Os
resultados são exploratórios e não usam o teste MCRC reservado para ajuste ou
avaliação. A projeção gold foi adjudicada por modelos, não por humanos.

Instale o extra opcional `.[biomedbert]` em ambiente apropriado e prepare
previamente um diretório local com o checkpoint oficial (revisão usada na
verificação: `e1354b7a3a09615f6aba48dfad4b7a613eef7062`). O carregamento usa
`local_files_only=True`, CPU e não baixa arquivos. Subwords de cada token são
promediados. Sentenças longas são divididas em janelas por token sem truncamento.
Janelas são processadas em lotes, com máscara para as posições de preenchimento.
Se o tokenizer remover um token, o encoder usa `[UNK]` e conserva sua posição
e seus offsets originais. Um token maior que a janela gera erro.

```powershell
python -m project3.scripts.run_extraction_comparison `
  --corpus CAMINHO/corpus.jsonl `
  --projection CAMINHO/gold-projection.jsonl `
  --projection-manifest CAMINHO/manifest.json `
  --frozen-dataset CAMINHO/frozen `
  --crf-entity-study CAMINHO/entities `
  --checkpoint CAMINHO/checkpoint-local `
  --output-dir project3/artifacts/comparacao `
  --folds 1 2 3 4 5
```

A saída precisa estar vazia; contém previsões e grafos potencialmente sensíveis,
métricas e manifesto com hashes, partições e identificação do encoder. Use
acesso controlado. `--folds` é opcional; sem ele, executa todos os folds
congelados de desenvolvimento. O encoder é ajustado apenas na cabeça BIO e não
é um modelo de reconhecimento pré-ajustado para este corpus.

O manifesto identifica a revisão oficial apenas quando os quatro arquivos
essenciais coincidem com seus hashes e não existem outros arquivos que possam
alterar o carregamento (metadados de download, README, licença e
`source-revision.txt` são permitidos). Outros checkpoints
locais compatíveis são registrados como identidade local não verificada. Os
hashes das entradas externas e do código são conferidos novamente ao final.

### Resultado nos folds de desenvolvimento

A comparação cobriu 42 documentos do MCRC distribuídos em cinco folds de
validação. Os valores são médias por fold, em porcentagem.

| Métrica | A · Semi-Markov CRF | B · BiomedBERT + BIO |
| --- | ---: | ---: |
| F1 macro estrito de entidades | 28,57 | 29,07 |
| F1 macro de relações | 15,55 | 13,31 |
| F1 micro de arestas conceituais | 20,48 | 19,76 |

A versão B ganhou 0,51 ponto percentual nas entidades e perdeu 2,24 pontos
nas relações com o mesmo k-NN treinado com gold. O CRF segue como extrator
da busca por texto. A comparação mede extração e construção de grafos. A
relevância dos resultados da busca ainda precisa de avaliação própria.

## Graph embedding

```powershell
python -m project3.scripts.run_graph_embedding `
  --index indice.jsonl --graphs casos.jsonl consulta.jsonl `
  --output-dir project3/artifacts/vetores
```

O vocabulário é ajustado uma vez nos grafos do índice e reutilizado em todos os
arquivos de transformação. Cada vetor esparso normalizado contém conceitos por
tipo e superfície normalizada e, por padrão, relações dirigidas com seus
extremos. `--entity-only` ignora relações; `--edge-weight` altera seu peso antes
da normalização. O diretório de saída deve estar vazio. Matrizes `.npz`, IDs em
ordem de linha, vocabulário e manifesto com hashes são gravados separadamente.
Casos sem features conhecidas geram linhas zero e são contados no manifesto.
O vocabulário pode conter texto clínico e requer acesso controlado.

## Decodificação experimental do CRF

O checkpoint do Project 2 pode ser reutilizado sem novo treino. A penalidade
não negativa reduz o score de cada segmento OUTSIDE durante Viterbi e pode
recuperar entidades omitidas, ao custo potencial de mais falsos positivos.
Zero reproduz o caminho original. Os marginais nas previsões continuam sendo
posteriores não calibrados do modelo original.

```powershell
python -m project3.scripts.run_crf_recall --model fold/model.json `
  --corpus corpus.jsonl --document-ids ID1 ID2 --outside-penalty 0.5 `
  --output-dir project3/artifacts/crf-experimental
```

Use diretório vazio e IDs apropriados à partição; o manifesto registra hashes,
IDs e penalidade. Uma grade fixada antes da avaliação pode ser apresentada
exploratoriamente; escolher um valor na própria validação e relatá-lo como
resultado final produz estimativa otimista.

Nos cinco folds de desenvolvimento do MCRC, a penalidade de 0,5 aumentou o
recall de entidades em 4,56 pontos percentuais, com queda de 8,12 pontos na
precisão e de 0,38 ponto no F1 macro. A penalidade de 1,0 teve queda maior de
precisão. Os valores abaixo são médias por fold, em porcentagem. O default
permanece zero. O teste fixo ficou reservado.

| Penalidade | Precisão micro | Recall micro | F1 macro |
| --- | ---: | ---: | ---: |
| 0,0 | 33,65 | 19,27 | 28,57 |
| 0,5 | 25,53 | 23,83 | 28,18 |
| 1,0 | 17,06 | 24,18 | 23,43 |

## Busca local de casos

```powershell
python -m project3.scripts.search_cases --index indice.jsonl --case-id ID
python -m project3.scripts.search_cases --index indice.jsonl --query-graph consulta.jsonl
python -m project3.scripts.search_cases --index indice.jsonl --query-text-file consulta.txt `
  --model fold/model.json --training-corpus treino.jsonl --training-candidates candidatos.jsonl
```

O índice e a consulta são projetados no mesmo vocabulário ajustado no índice.
O resultado em JSON contém cosseno, até dez features compartilhadas com suas
contribuições, hashes de entrada e configuração; empates seguem ID e scores
zero são omitidos. Consulta por ID exclui o próprio caso; consulta externa
exclui coincidências de ID. `--metadata` aceita JSON de ID para metadados de
artigo, incorporados aos resultados. `--entity-only` e `--edge-weight` têm a
mesma interpretação do embedding.

Para texto, a consulta usa o CRF salvo e treina o k-NN de relações com o corpus
e candidatos gold informados (`--neighbors` e `--ngram-order`, defaults 1).
Use os mesmos modelos, dados e parâmetros da construção do índice para uma
comparação coerente; não há verificação automática dessa compatibilidade.
O texto, as features e os metadados podem ser sensíveis. A API `CaseSearch`
também aceita grafo e ID, e `graph_from_text` aceita os objetos já carregados.

## Busca de artigos no PubMed

O PubMed recupera candidatos a partir dos termos públicos fornecidos em
`--pubmed-terms`. O BiomedBERT local reordena os candidatos comparando a
consulta com títulos e resumos. Os resultados trazem PMID, link e posições
antes e depois da reordenação. O cosseno é um escore de similaridade. A
qualidade desse ranqueamento precisa ser medida com julgamentos de relevância.

```powershell
python -m project3.scripts.search_articles --pubmed-terms 'rare disease case report' `
  --email SEU_EMAIL_DE_CONTATO --query-text-file consulta.txt `
  --checkpoint CAMINHO/checkpoint-local --retmax 25
```

O arquivo `consulta.txt` é processado localmente; somente os termos públicos
informados no comando seguem para o PubMed. Para executar sem rede, substitua
`--pubmed-terms` e `--email` por `--articles artigos.jsonl`. Cada linha do
catálogo contém `pmid` e `title` como strings e pode conter `abstract`. A ordem
do catálogo funciona como ranking de referência. [NCBI E-utilities](https://www.ncbi.nlm.nih.gov/books/NBK25499/)
