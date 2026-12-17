# AI-mega

Открытый проект об **эффективной локальной работе с AI-агентами**: держать воркспейс, правила, знания и память под своим контролем, превращать удачные приёмы в переиспользуемые скиллы и не давать памяти превращаться в свалку.

## Зачем

- **Локальный контроль.** Агент работает в вашем рабочем окружении и с вашими файлами, а не в чужом облаке; конфиги, агенты и скиллы лежат рядом с кодом и версионируются.
- **Скиллы как код.** Повторяемая процедура один раз описывается в `SKILL.md` и подключается по необходимости, вместо того чтобы каждый раз заново объяснять её в промпте.
- **Память с обобщением.** Долговременная память должна хранить переиспользуемые уроки, а не шум конкретных задач — иначе она деградирует (ловушка «Rote Memorization»).
- **Разделение знания и памяти.** Обобщённые знания и инструменты открыты; сырой дамп памяти остаётся приватным.

## Принципы

1. **Воркспейс — это репозиторий.** Конфиг OpenCode, агенты и скиллы версионируются вместе и воспроизводятся на любой машине.
2. **Процедура → скилл.** Если приём сработал дважды, он становится скиллом с чётким описанием, когда его применять.
3. **Память пишется осознанно.** Каждая запись проходит проверку на обобщение: поможет ли она на семантически близкой, но другой задаче?
4. **Публичное — отдельно, приватное — отдельно.** Открытый проект содержит методологию и инструменты; дамп памяти живёт в приватном репозитории `AI-mega-memory`.

## Что в репозитории

| Путь | Что это |
|---|---|
| [`docs/umem/`](docs/umem/README.md) | Конспект [UMEM](https://github.com/ATH-MaaS/Marco-DeepResearch/tree/main/Marco-DeepResearch-Family/UMEM) — фреймворка самоэволюционирующей памяти агента: совместная оптимизация extraction и management, Semantic Neighborhood Modeling, GRPO + online memory evolution |
| [`skills/umem-memory/`](skills/umem-memory/SKILL.md) | Скилл для OpenCode: ведение банка памяти по принципам UMEM — `ADD` / `UPDATE`, тест на rote memorization, marginal utility check |

## Быстрый старт

Скопируйте скилл в проект (`.opencode/skills/`) или в глобальную папку скиллов OpenCode (`~/.config/opencode/skills/`):

```powershell
git clone https://github.com/Crymer91/AI-mega.git
New-Item -ItemType Directory -Force "$HOME\.config\opencode\skills" | Out-Null
Copy-Item -Recurse .\AI-mega\skills\umem-memory "$HOME\.config\opencode\skills\"
```

```bash
git clone https://github.com/Crymer91/AI-mega.git
mkdir -p ~/.config/opencode/skills
cp -r ./AI-mega/skills/umem-memory ~/.config/opencode/skills/
```

После этого скилл доступен как `umem-memory`: упомяните его через `@umem-memory` или просто попросите агента сохранить извлечённый из задачи урок в память.

## Связанные проекты

- [Crymer91/opencode_workspace](https://github.com/Crymer91/opencode_workspace) — воркспейс OpenCode: конфиг, агенты и скиллы (включая `umem-memory`).
- `AI-mega-memory` *(private)* — приватный дамп памяти: Obsidian-хранилище с заметками и историей.
- [ATH-MaaS/Marco-DeepResearch / UMEM](https://github.com/ATH-MaaS/Marco-DeepResearch/tree/main/Marco-DeepResearch-Family/UMEM) — оригинальный фреймворк UMEM и его код.

## Лицензия

[Apache-2.0](LICENSE). Материалы по UMEM в `docs/umem/` — конспект и изображения — основаны на оригинальном репозитории UMEM, распространяемом под Apache-2.0.
