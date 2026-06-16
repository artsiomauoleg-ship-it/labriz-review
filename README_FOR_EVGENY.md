# LABRIZ: Schema.org / AI agents review

Ветка: `feature/labriz-schema-ai-agents`

Коммит: `01da641d feat(seo): add schema graph for AI agents`

База: `dev`, коммит `e5e669bf fix: remove duplicate breadcrumbs on documents pages`

## Что изменено

- Подключен общий Schema.org JSON-LD генератор в активных шаблонах:
  - `local/templates/labriz/header.php`
  - `local/templates/labriz-new/header.php`
  - `local/templates/labriz-adv/header.php`
- Добавлены include-файлы:
  - `local/templates/labriz/include/schema.php`
  - `local/templates/labriz-new/include/schema.php`
  - `local/templates/labriz-adv/include/schema.php`
- Добавлены/обновлены SEO/AI файлы:
  - `robots.txt`
  - `llms.txt`

## Типы Schema.org

- `Organization` + `MedicalOrganization`
- `LocalBusiness` + `MedicalBusiness` + `MedicalClinic`
- `WebSite` + `SearchAction`
- `BreadcrumbList`
- `MedicalService` / `MedicalProcedure` для `/services/`
- `Physician` для `/vrachi/`
- `BlogPosting` / `Article` для `/blog/` и `/news/`
- `FAQPage` только для услуг, где реально заполнено свойство `BLOCK_153`

Не добавлялись:

- `Review` / `AggregateRating`, потому что нужен реальный видимый блок отзывов.
- `Product` / `Offer` глобально, потому что цены должны размечаться только там, где они реально выводятся и структурно доступны.

## Как посмотреть patch

```bash
git apply --stat 0001-feat-seo-add-schema-graph-for-AI-agents.patch
git apply --check 0001-feat-seo-add-schema-graph-for-AI-agents.patch
```

## Как применить patch

```bash
git checkout dev
git checkout -b feature/labriz-schema-ai-agents
git am 0001-feat-seo-add-schema-graph-for-AI-agents.patch
```

## Как импортировать bundle

```bash
git fetch labriz-schema-ai-agents.bundle feature/labriz-schema-ai-agents:feature/labriz-schema-ai-agents
git checkout feature/labriz-schema-ai-agents
```

## Проверки после применения

```bash
git status
git show --stat --oneline HEAD
php -l local/templates/labriz/include/schema.php
php -l local/templates/labriz-new/include/schema.php
php -l local/templates/labriz-adv/include/schema.php
```

После деплоя проверить исходный HTML страниц:

- Главная: наличие `labriz-schema-graph`
- Услуга: наличие `MedicalService` и, если есть FAQ, `FAQPage`
- Врач: наличие `Physician`
- Блог/новости: наличие `BlogPosting` или `Article`
