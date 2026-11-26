# Executar o estudo completo em outra máquina (CPU)

Este guia reproduz o estudo end-to-end: texto clínico bruto → entidades →
candidatos → relações → Knowledge Graph, para todos os braços. Todos os
comandos rodam a partir da raiz do monorepo.

## 1. Ambiente

```bash
python -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate
pip install --index-url https://download.pytorch.org/whl/cpu torch==2.14.1
pip install -r requirements.txt
pip install -e .
```

A variante CPU do PyTorch evita baixar as bibliotecas CUDA. Nenhuma etapa usa
GPU.

## 2. Teste rápido sem dados clínicos

```bash
python -m project2_from_project1.scripts.run_full_study \
  --synthetic /tmp/mc896-synthetic --output-dir /tmp/mc896-synthetic-out --max-iterations 30
```

Esse comando gera uma fixture sintética de 12 relatos e percorre todos os
braços em poucos segundos. Ele verifica que as etapas se encaixam, não a
qualidade dos modelos. A mesma costura é testada em `tests/test_full_study.py`.

## 3. Dados

1. Baixe `CaseReportCorpus.pickle` do repositório da Ada Health para
   `project2_from_project1/data/secure/` e converta-o com o comando
   `convert_mcrc` do [README](../README.md), que confere o SHA-256 do pickle.
2. O `mcrc.jsonl` resultante deve ter SHA-256
   `28844ee5c2770024ace12c95026c03e59bd0708e34a16ed05b9bc418799b8050`. A
   O artefato de adjudicação usado no estudo está vinculado a esse hash, mas
   não é distribuído no fork público. Gere-o conforme
   [`gold-entity-projection.md`](gold-entity-projection.md) ou forneça uma cópia
   obtida com autorização. Um arquivo com outros bytes, por exemplo com
   quebras de linha CRLF, é recusado.
3. Gere as impressões digitais do MultiCaRe (`scripts.seal`) e o dataset
   congelado (`reproduce_first_milestone prepare`), também descritos no
   README. Os folds devem sair em
   `project2_from_project1/artifacts/first-milestone/frozen-dataset/`, e seu
   manifesto deve registrar o mesmo hash do corpus.

`data/`, `artifacts/` e a adjudicação final não são versionados porque podem
conter texto clínico ou derivados. O caminho passado em `--adjudication` deve
apontar para o arquivo local preparado na etapa anterior.

## 4. Estudo completo

```bash
python -m project2_from_project1.scripts.run_full_study \
  --corpus project2_from_project1/data/secure/mcrc.jsonl \
  --adjudication <caminho-para-adjudicacao-local.jsonl> \
  --frozen-dataset project2_from_project1/artifacts/first-milestone/frozen-dataset \
  --output-dir project2_from_project1/artifacts/study-v1 \
  --workers 5 --threads-per-worker 1
```

| Etapa | Saída | Tempo de referência (12 núcleos, 5 workers) |
| :--- | :--- | ---: |
| Projeção gold | `gold/` | segundos |
| Entidades (65 treinos do CRF + dicionário) | `entities/` | ~4 h |
| Relações (matriz fatorial + teto) | `relations/` | ~1 min |
| Grafo | `graph/` | segundos |

Ajuste `--workers` à memória disponível: cada worker usa entre 0,5 e 1 GB.
Treinos do CRF com 1 thread em paralelo rendem mais que um treino com várias
threads.

**Retomada:** os treinos internos do CRF e os modelos finais ficam em cache,
indexados pelos hashes das entradas e pela configuração. Ao repetir o mesmo
comando, só o que falta é treinado; qualquer mudança de dado ou configuração
força um novo treino.

### Treino da cascata CRF + k-NN

Acrescente `--relation-training crf-oof` ao comando do estudo e use um
diretório de saída próprio, por exemplo
`project2_from_project1/artifacts/study-crf-oof-v1`. Para verificar a execução
com dados fictícios, use a mesma opção no comando da seção 2.

Em cada fold externo, o CRF prevê as entidades dos documentos de treino em
subfolds. Cada previsão vem de um ajuste que deixou aquele documento fora.
Esses ajustes usam L2 fixo em `0.1`, sem selecionar hiperparâmetros com os
documentos que vão prever.
O k-NN do braço CRF + k-NN é ajustado com os candidatos dessas previsões.
Um par recebe rótulo positivo quando documento, limites, tipos, direção e
relação batem com a anotação projetada. Os demais recebem `NO_RELATION`.
Na validação do braço, o CRF é ajustado com todo o treino do fold externo e
usa o L2 selecionado pela validação interna, como no estudo histórico.

Por padrão, `--relation-training gold` reproduz o estudo histórico, que ajusta
o k-NN sobre candidatos de entidades anotadas. Para comparar os dois regimes,
use as mesmas partições e configurações do CRF nos dois comandos. Consulte o
macro-F1 estrito de `crf+knn` e as métricas por classe em
`relations/summary.json`. Os demais braços mantêm a configuração histórica.
O manifesto `relations/knn/fold-XX/crf/manifest.json` registra a origem do
treino, os IDs de ajuste e predição por subfold e os arquivos das previsões e
dos candidatos usados no ajuste do k-NN.

Quando uma hipótese tem menos candidatos de treino do que o valor configurado
de `k`, o classificador usa os vizinhos disponíveis. Para uma hipótese sem
candidatos de treino, retorna `NO_RELATION` e registra o motivo na previsão.
Se faltar uma rodada válida do CRF interno ou nenhum candidato for gerado no
treino, o resumo marca o braço `crf+knn` daquele fold como inválido.

## 5. Saídas

`manifest.json`, na raiz da saída, é gravado por último e registra:

- commit, versões de Python, PyTorch e demais dependências;
- configuração do CRF (grade L2, folds internos, 250 iterações) e dos
  classificadores;
- partições documentais usadas;
- tempo de cada etapa;
- SHA-256 dos artefatos válidos da execução. Arquivos de tentativas
  invalidadas podem permanecer no diretório fora do manifesto;
- `test_partition_read: false`. O estudo ajusta e avalia os modelos nos folds
  de desenvolvimento, com a partição fixa MCRC fora de todos os folds.

Os resumos de cada etapa ficam em `entities/summary.json`,
`relations/summary.json` e `graph/summary.json`. Os resultados estão
discutidos em [`entity-recognizer-comparison.md`](entity-recognizer-comparison.md),
[`relation-factorial-results.md`](relation-factorial-results.md) e
[`knowledge-graph-v2.md`](knowledge-graph-v2.md).

## 6. Falhas

- Não há limiar de desempenho: todos os braços aparecem nos resumos.
- Um CRF que termina as 250 iterações sem convergir é avaliado normalmente,
  com `converged=false`.
- Um CRF com objetivo ou gradiente `NaN`/infinito grava manifesto
  `failed_non_finite`, sem previsões. Apenas os braços `crf+*` daquele fold
  ficam `skipped_failed_recognizer`; dicionário, teto e os demais folds
  continuam. Nada substitui o CRF.
