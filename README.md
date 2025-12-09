# FinalProjectCLI - Projeto expcli – Materiais fornecidos

Este diretório contém:

- `enunciado.md` – enunciado em português para a estudante.
- `expstats.py` – módulo de apoio ("caixa preta") para análise de ficheiros CSV com dados de tempo de reação.
- Pasta `examples/` – 4 ficheiros CSV de exemplo, já no formato esperado.

Formato dos CSVs:

- Colunas: `participant_id, condition, trial, rt, correct`.

Exemplo rápido de utilização de expstats em Python:

```python
import expstats

summary = expstats.compute_summary("examples/condA_P001.csv")
print(summary)

participants = expstats.list_participants("examples")
print(participants)
```

O projeto a desenvolver consiste em criar um CLI (por exemplo, `expcli.py`) que usa este módulo sem o alterar.
