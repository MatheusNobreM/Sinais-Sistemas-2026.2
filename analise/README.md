# TD1 — Filtro RLC (Grupo G3): parte Python

Tudo fica num único notebook: [rlc_td1_g3.ipynb](rlc_td1_g3.ipynb). As funções, as contas, as tabelas e os gráficos
estão dentro dele. O notebook só lê os CSVs do osciloscópio em `Referencias/` e não grava nenhum arquivo.

## Como rodar (Windows)

Na raiz do repositório (`Sinais-Sistemas-2026.2`):

```
python -m venv .venv
.venv\Scripts\activate
pip install -r analise/requirements.txt
jupyter lab
```

Abra `analise/rlc_td1_g3.ipynb` e use **Run → Run All Cells**. A última célula (seção 8) roda as verificações
automáticas e termina com "todas as verificações passaram".

## Dados usados

| Pasta em `Referencias/` | Ensaio | Canais |
|---|---|---|
| `degrau/degrau/` | resposta ao degrau | CH1 = saída, CH2 = entrada |
| `impulso-10-micro/impulso-10-micro/` | pulso de 10 µs | CH1 = saída, CH2 = entrada |
| `planilha/planilha/<freq>/` | senoides de 600 Hz, 10,9 kHz e 40 kHz | `DSO00001` = CH1 = saída, `DSO00002` = CH2 = entrada |
