# NLP Sentiment Analysis (IMDB Reviews)

Проект: классификация отзывов на фильмы (sentiment analysis) на датасете IMDB.  
Цель — предсказать тональность отзыва: **positive (1)** или **negative (0)**.

## Стек
- Python 3.12+
- pandas, numpy
- scikit-learn
- nltk
- beautifulsoup4
- matplotlib, seaborn
- wordcloud

## Структура проекта (пример)
nlp/

├─ files/

│ └─ imdb.csv

├─ notebooks/

│ └─ nlp_imdb.ipynb

├─ requirements.txt

└─ README.md


## Данные
Ожидается файл:
- `files/imdb.csv`

Формат:
- `review` — текст отзыва
- `sentiment` — строка `positive/negative` (в ноутбуке маппится в `1/0`)

## Установка и запуск

### Создать и активировать виртуальное окружение
```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -U pip setuptools wheel
```

### Установка зависимостей
```bash
pip install -r requirements.txt
```

### Ресурсы NLTK (один раз)
```bash
import nltk
nltk.download("punkt")
nltk.download("wordnet")
```

### Запуск ноутбука
```bash
jupyter notebook
```