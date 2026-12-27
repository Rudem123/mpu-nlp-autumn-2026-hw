# Домашние задания — Обработка естественного языка (МПУ, осень 2026)

Выполненные домашние задания по курсу [evgenydarkhanov/mpu_nlp_autumn_2026](https://github.com/evgenydarkhanov/mpu_nlp_autumn_2026).

## Содержание

1. **ДЗ #01 — Attention. Transformer (Рефакторинг обучения BERT на Hugging Face)**
   - Ноутбук с сохранёнными выводами: [`lesson-01/hw01_bert_hf.ipynb`](lesson-01/hw01_bert_hf.ipynb)
   - Открыть в Google Colab: [Open in Colab](https://colab.research.google.com/github/Rudem123/mpu-nlp-autumn-2026-hw/blob/main/lesson-01/hw01_bert_hf.ipynb)
   - Зависимости: [`lesson-01/requirements.txt`](lesson-01/requirements.txt)
   - Стек: `datasets`, `evaluate`, `transformers` (`load_dataset`, `DatasetDict`, `.map()`, `DataCollatorWithPadding`, `TrainingArguments`, `Trainer`, `pipeline`).
   - Итоговое качество на тестовой выборке IMDB: **Accuracy = 91.20%** (`>= 91%`), **F1 = 0.9121**.

2. **ДЗ #02 — Large Language Models (Микросервис для запросов к LLM)**
   - Отдельный репозиторий с `Dockerfile` в корне (для сборки `docker build -t <image-name> .`): [Rudem123/mpu-nlp-hw02-llm-microservice](https://github.com/Rudem123/mpu-nlp-hw02-llm-microservice).

3. **ДЗ #03 — Retrieval-Augmented Generation (Рефакторинг RAG на фреймворке)**
   - Ноутбук с сохранёнными выводами: [`lesson-03/hw03_rag_framework.ipynb`](lesson-03/hw03_rag_framework.ipynb)
   - Открыть в Google Colab: [Open in Colab](https://colab.research.google.com/github/Rudem123/mpu-nlp-autumn-2026-hw/blob/main/lesson-03/hw03_rag_framework.ipynb)
   - Зависимости: [`lesson-03/requirements.txt`](lesson-03/requirements.txt)
   - Стек: `LangChain 1.x` (`BaseLoader`, `RecursiveCharacterTextSplitter`, `BM25Retriever`, `HuggingFaceEmbeddings`, `QdrantVectorStore`, `EnsembleRetriever` с RRF, `ChatPromptTemplate`, LCEL, `ChatOpenAI` / локальный `ChatLlamaCpp`).
   - Полный корпус `nextdppr/russian-medical-10k` (8 500 документов в Qdrant без дубликатов).
