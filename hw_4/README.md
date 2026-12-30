# ДЗ 4. Классификация отзывов о фильмах

[Ноутбук](hw_4.ipynb) содержит [решение задания](https://github.com/pacifikus/itmo_dl_course/blob/master/HW/itmo_dl_course_hw_4.md) с графиками и результатами на тестовой выборке.

На [Rotten Tomatoes](https://huggingface.co/datasets/cornell-movie-review-data/rotten_tomatoes) сравниваем три способа обучения [BERT](https://huggingface.co/google/bert_uncased_L-2_H-128_A-2). Модель определяет тональность отзыва. В таблицах показаны качество, время обучения и число обновляемых параметров.

## Запуск

1. Откройте папку `hw_4` в VS Code с расширениями Python и Jupyter.
2. Установите [uv](https://docs.astral.sh/uv/) и выполните в этой папке `uv sync --locked --python 3.12`.
3. Выберите ядро из `.venv` в ноутбуке и нажмите **Run All**. Для первой загрузки нужен интернет. Обучение выполняется на CPU.

Файлы для повторного запуска сохраняются в `data/`, веса моделей — в `runs/`. Библиотеки перечислены в `pyproject.toml`, версии закреплены в `uv.lock`.
