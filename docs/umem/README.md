# UMEM: Unified Memory Extraction and Management

> Конспект фреймворка самоэволюционирующего агента, который **совместно оптимизирует извлечение (extraction) и управление (management) памятью**, чтобы получать **обобщаемые** долговременные воспоминания.

- **Оригинальный проект:** [ATH-MaaS/Marco-DeepResearch / UMEM](https://github.com/ATH-MaaS/Marco-DeepResearch/tree/main/Marco-DeepResearch-Family/UMEM)
- **Авторы:** MarcoPolo Team, Alibaba Group
- **Статья:** [arXiv:2602.10652](https://arxiv.org/abs/2602.10652)
- **Лицензия оригинала:** Apache-2.0
- **Релиз:** 2026-02-11 (initial code release)

## Проблема

Большинство self-evolving memory систем оптимизируют только *management* (select / retain / replace), а *extraction* оставляют статическим промптом. Это ведёт к ловушке **«Rote Memorization»**: агент накапливает шумные, узкоспециализированные «шорткаты», которые загрязняют банк памяти и ухудшают обобщение со временем.

## Идея

Обучается политика **Mem-Optimizer**, которая учится:

- **дистиллировать** переиспользуемый опыт в записи памяти;
- решать, как обновить банк памяти — **ADD / UPDATE**.

Обобщение обеспечивается через:

- **Semantic Neighborhood Modeling (SNM)** — оценка кандидатов на семантически близких запросах;
- **Marginal Utility Reward** на уровне окрестности + **GRPO**;
- **Online Memory Evolution** — лучший rollout коммитится в банк памяти прямо во время обучения.

![UMEM intro](assets/umem_intro.png)

## Компоненты

| Компонент | Роль |
|---|---|
| **Executor** (frozen) | Замороженный LLM/агент, решает задачи с опорой на извлечённые воспоминания |
| **Memory Bank** (evolvable) | Непараметрическое key-value хранилище опыта, обновляется со временем |
| **Mem-Optimizer** (learned policy) | Читает траектории исполнителя и выдаёт структурированные действия памяти (ADD/UPDATE) |

![UMEM overview](assets/umem_overview.png)

## Метод

### Semantic Neighborhood Modeling (SNM)

Для каждого обучающего запроса `q` строится семантическая окрестность $\mathcal{N}_N(q)$:

- все запросы эмбеддятся предобученным энкодером (например, **BGE-M3**);
- извлекаются **Top-N** ближайших соседних запросов (в статье **N = 3**).

Кандидатные обновления памяти оцениваются **по всей окрестности** — это заставляет извлекаемые воспоминания быть переиспользуемыми на семантически близких запросах.

### Marginal Utility Reward (neighborhood-level)

Для каждого соседа $q' \in \mathcal{N}_N(q)$ сравниваются:

- **reference execution** — без применения кандидатного обновления;
- **memory-augmented execution** — с применённым обновлением.

Награда:

- **Success Gain** — награда за исправление неверных кейсов и штраф за порчу верных;
- **Efficiency Regularization** — награда за более короткие траектории, но только при сохранении корректности;
- **Format reward** — строгое соблюдение XML-схемы выходов.

### GRPO + Online Memory Evolution

Во время обучения:

1. сэмплируется **G** кандидатных действий памяти на запрос (в статье **G = 8**);
2. считаются rewards на уровне окрестности;
3. Mem-Optimizer обновляется через **GRPO**;
4. действие с лучшим reward **коммитится** в банк памяти (online evolution).

## Формат действий памяти

Mem-Optimizer выдаёт действия в строгом XML:

```xml
<experience>
  <value>...</value>
  <operation>ADD</operation>
</experience>
```

```xml
<experience>
  <value>...</value>
  <operation>UPDATE 3</operation>
</experience>
```

## Быстрый старт

### Структура репозитория

```text
UMEM/
├── assets/                 # Статические ассеты (изображения, логотипы)
├── data/                   # Датасеты (.parquet, .json) и скрипты препроцессинга
├── umem_scripts/           # Скрипты запуска обучения и оценки
│   ├── eval_umem.py        # Основная логика оценки
│   ├── run_eval.sh         # Запуск оценки
│   └── run_train.sh        # Запуск обучения
├── verl/                   # Основная библиотека
│   ├── trainer/            # Циклы обучения и алгоритмы (main_ppo.py и др.)
│   ├── umem/               # Компоненты UMEM
│   │   ├── llm_agent/      # Executor и Extractor
│   │   └── memory/         # Vector DB и KV Cache
│   ├── workers/            # Ray-воркеры (в т.ч. retriever)
│   └── utils/              # Утилиты
├── requirements.txt
└── setup.py                # pip install -e .
```

### Установка

```bash
git clone https://github.com/ATH-MaaS/Marco-DeepResearch.git
cd Marco-DeepResearch/Marco-DeepResearch-Family/UMEM

conda create -n umem python=3.10 -y
conda activate umem

pip install -r requirements.txt
pip install -e .
```

> В оригинальном README в `cd` указан устаревший путь `Marco-DeepWideSearch-Agent/UMEM`.

## Обучение Mem-Optimizer

1. **Подготовка данных (MMLU)**

   ```bash
   python scripts/prepare_mmlu.py \
     --output data/mmlu_ori.jsonl \
     --num_samples 2000
   ```

2. **Построение семантических окрестностей (SNM)**

   ```bash
   python scripts/build_neighborhoods.py \
     --input data/mmlu_ori.jsonl \
     --encoder bge-m3 \
     --top_n 3 \
     --output data/mmlu.jsonl
   ```

3. **GRPO-обучение + Online Memory Evolution**

   ```bash
   bash umem_scripts/run_train.sh
   ```

## Оценка

Стриминговый протокол: задачи обрабатываются последовательно, **банк памяти не сбрасывается**.

```bash
bash umem_scripts/run_eval.sh
```

![Cumulative performance](assets/cumulative_curves.png)

## Цитирование

```bibtex
@misc{ye2026umemunifiedmemoryextraction,
      title={UMEM: Unified Memory Extraction and Management Framework for Generalizable Memory},
      author={Yongshi Ye and Hui Jiang and Feihu Jiang and Tian Lan and Yichao Du and Biao Fu and Xiaodong Shi and Qianghuai Jia and Longyue Wang and Weihua Luo},
      year={2026},
      eprint={2602.10652},
      archivePrefix={arXiv},
      primaryClass={cs.CL},
      url={https://arxiv.org/abs/2602.10652},
}
```
