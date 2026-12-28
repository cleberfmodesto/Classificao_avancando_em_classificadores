# Aplicação Streamlit — Aula 6

1. Copie `app.py` para a raiz do projeto, ao lado de `requirements.txt` (pasta `KIT_NOTEBOOKS_E_AMBIENTE`).
2. Gere os artefatos executando os notebooks na sequência: `00_preparacao_base` e as Aulas 1, 3, 4 e 6. A aplicação lê dois arquivos criados pela Aula 6:
   - `models/modelo_inadimplencia.joblib`
   - `models/metricas_modelo.json`
3. Com a `.venv` ativa, na raiz do projeto:

```powershell
python -m streamlit run app.py
```

O navegador abre em `http://localhost:8501`, com as abas **Avaliação** e **Scoring individual**. Para encerrar, pressione `Ctrl+C` no terminal.

Se a aplicação informar que não encontrou o modelo, confira se a Aula 6 foi executada até a seção 6.4 e se `app.py` está na raiz do projeto, e não dentro de `notebooks`.
