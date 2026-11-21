# OEA - Práctica 2

- `P2_enunciado.ipynb`: enunciado original, sin modificar.
- `P2_resuelto.ipynb`: solución, ejecutada con salidas.

Entorno gestionado con [uv](https://docs.astral.sh/uv/):

```bash
uv sync
uv run jupyter nbconvert --to notebook --execute --inplace P2_resuelto.ipynb
```

O abrir el notebook en VS Code / Jupyter con el kernel de `.venv`.
