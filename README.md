# Как запустить src/code.ipynb
1. Открой проект Avito_Bootcamp
2. Убедись, что в окружении скачаны pathlib, pandas, catboost
3. Выполни ячейки сверху вниз. Ноутбук обучит CatBoost и сохранит прогнозы в src/results/submission_catboost.csv. Последняя ячейка упакует их в submission-top10-v2.txt или добавит числовой суффикс, если файл уже существует.
# Как создать submission_top10.txt
Если CSV с прогнозами уже готов, запусти из корня Avito_Bootcamp:
` ./venv/bin/python pack_submission.py \
  src/results/submission_catboost.csv \
  --candidates databases/test.csv \
  --output src/results/submission_top10.txt `
