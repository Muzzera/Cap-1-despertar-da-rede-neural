# PBL Fase 6 — FarmTech Solutions · Visão Computacional com YOLO

> **Entrega preparada para Colab/Jupyter** • Data: 2025-10-15

Este repositório contém o material necessário para as **Entregas 1 e 2** da Fase 6:
- **Entrega 1**: Treino, validação e teste de um modelo **YOLO** com _dataset_ próprio (2 classes A/B).
- **Entrega 2**: Comparação crítica entre **YOLO adaptado** (Entrega 1), **YOLO padrão** (baseline, _zero-shot_),
  e uma **CNN treinada do zero** para classificação.

## Estrutura
```
.
├─ notebooks/
│  ├─ SEU_NOME_RM_pbl_fase6_entrega1.ipynb
│  └─ SEU_NOME_RM_pbl_fase6_entrega2.ipynb
├─ docs/
│  ├─ RESULTS_CHECKLIST.md
│  └─ VIDEO_SCRIPT_5min.md
└─ .gitignore
```

> **Substitua** `SEU_NOME_RM` nos nomes dos _notebooks_ pelo seu nome completo e RM, por ex. `JoaoSantos_rm76332_pbl_fase6_entrega1.ipynb`.

## Como usar
1. Abra o Colab e **faça upload** do `.ipynb` de cada entrega (ou abra direto via GitHub).
2. Siga as instruções passo a passo (células *Markdown* + código).
3. **Monte** seu Google Drive, organize o _dataset_ no padrão:
   ```
   /MyDrive/fase6_dataset/
   ├─ train/
   │  ├─ A/  (>=32 imagens)
   │  └─ B/  (>=32 imagens)
   ├─ val/
   │  ├─ A/  (4 imagens)
   │  └─ B/  (4 imagens)
   └─ test/
      ├─ A/  (4 imagens)
      └─ B/  (4 imagens)
   ```
4. Faça a **rotulação** das imagens de **treino** (A/B) no **Make Sense AI** e **exporte em formato YOLO** para o seu Drive.
5. Execute os treinos (p.ex. **30** e **60** épocas) e **compare métricas**.
6. Gere as **predições** em `test/` e **inclua *prints*** no repositório (na pasta `docs/` ou no próprio notebook).
7. Grave um **vídeo de até 5 minutos** (como *não listado* no YouTube) e cole o link no README/Notebook.

## Vídeo
Siga o roteiro em `docs/VIDEO_SCRIPT_5min.md` para uma demonstração objetiva.

## Observações
- Os _notebooks_ salvam os resultados em `yolov5/runs/...` (ou `runs/detect...` nas libs **ultralytics**).
- **Não faça *commit* após o prazo** de entrega oficial.
- **Deixe o repositório público** e cuide para não vazar links sensíveis.

Boa entrega! 🚜🤖
