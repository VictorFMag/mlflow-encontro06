# Evidências — Laboratório Encontro 06 (MLflow e Prefect)

Executado em 15/12/2026, Windows 11, Python 3.12.10, MLflow 3.18.1, Prefect 3.7.6.

| Passo | Evidência | Resultado |
|---|---|---|
| 1 — Ambiente | passo01_ambiente.txt | mlflow 3.18.1; PREFECT_HOME dentro do projeto |
| 2 — MLflow server | passo02_mlflow_inicial.png | server em http://127.0.0.1:5000 |
| 3 — Treino com tracking | passo03_pipeline_ml.txt | LR 1.000, RF 1.000, GB 0.944 |
| 4 — Comparar runs | passo04_runs_wine_classification.png (pais expandidos, accuracy/f1_score), passo04_compare_3_modelos.png, passo04_run_randomforest.png | 3 filhos lado a lado |
| 5 — Registry + @champion | passo05_registrar_modelo.txt, passo05_registry_wine_classifier.png | wine-classifier v1 = @champion (RandomForest) |
| 6 — Pandera | passo06_validar_dados.txt, passo06_runs_data_validation.png (coluna data_validation), passo06_run_data_validation_failed.png | válido / rejeitado com alcohol=99 |
| 7 — Autolog | passo07_autolog.txt, passo07_compare_autolog_vs_rf.png | RF-autolog com todos os parâmetros |
| 8 — MLflow Projects | passo08_mlflow_project.txt, passo08_runs_mlflow_project.png (n_estimators/max_depth, 11 runs), passo08_run_mlflow_project.png | run com n_estimators=200, max_depth=8 succeeded |
| 9 — API | passo09_api.txt | {"predictions":[0]} |
| 10 — Prefect + quality gate | passo10a_flow_limiar_095.txt, passo10b_flow_limiar_101.txt, passo10_prefect_runs.png, passo10_prefect_flow_run_paralelo.png, passo10_mlflow_runs_wine_prefect.png, passo10_mlflow_registry_champion_v2.png | limiar 0.95: APROVADO, v2 = @champion; limiar 1.01: REPROVADO |

Observações:
- Os prints foram tirados depois de todos os passos. Por isso o print do registry no Passo 5 já mostra a versão 2 com o @champion (no Passo 5 o alias estava na v1, como mostra o .txt).
- No Windows PowerShell 5.1, o `Add-Content` do Passo 1 coloca a linha do PREFECT_HOME depois do bloco de assinatura do Activate.ps1, e a ativação falha. A linha foi movida para antes de `# SIG # Begin signature block`.
