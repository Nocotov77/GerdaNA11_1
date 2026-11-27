# Отчет по лабораторной работе №7: «Окружения, Review Apps и управление развертыванием в GitHub»

**Дисциплина:** Системы контроля версий  
**Курс:** 3  
**Семестр:** 5  
**Студент:** Герда Никита Андреевич

### **Ссылка на репозиторий с проектом**
```text
https://github.com/Nocotov77/GerdaNA_Gitwork/tree/main/lab07_environments
```

---

## 1. Цель работы
1. Изучить концепцию окружений (Environments) в GitHub Actions: `staging`, `production` и динамических `review/pr-<N>`.
2. Настроить статические окружения и защиту `production` (Required reviewers / Deployment branches).
3. Освоить механизм Review Apps для автоматического развертывания превью каждого Pull Request и его остановки при закрытии PR.
4. Отработать версионирование релизов тегами (`v1.0.0`) и генерацию Release Notes из истории коммитов.

---

## 2. Структура проекта
```text
lab07_environments/
├── .github/
│   └── workflows/
│       └── environments.yml  # Пайплайн с staging, production и Review Apps
├── Dockerfile                # Контейнеризация Node.js-приложения
├── index.js                  # HTTP-сервер (/, /health, /version)
├── package.json
├── README.md
└── test.js                   # Модульные тесты (assert)
```

---

## 3. Ход выполнения работы

### Часть 1. Приложение, Dockerfile и статические окружения
1. На Node.js (`v24.12.0`) реализовано приложение `index.js` с эндпоинтами `/`, `/health`, `/version` и тесты `test.js`.
2. Подготовлен `Dockerfile` на базе `node:20-alpine`.
3. В `.github/workflows/environments.yml` настроены окружения `staging` (автоматический деплой из `main`) и `production` (деплой после `staging` с защитой окружения в GitHub).
4. Выполнены тесты `node test.js`, создан тег `v1.0.0`.

![Тестирование Node.js и публикация тега](img/img_1.png)  
*Рис. 1 — Прогон `node test.js` и отправка ветки `main` с тегом `v1.0.0`.*

### Часть 2. Review Apps и генерация Release Notes
1. В workflow добавлена джоба `deploy_review` с динамическим именем окружения `review/pr-${{ github.event.pull_request.number }}` и джоба `stop_review` при событии `pull_request: types: [closed]`.
2. Создана ветка `feature/add-version-endpoint`, добавлен коммит и сформирован список изменений для Release Notes (`git log v1.0.0..HEAD --oneline`).

![Ветка Review App и Release Notes](img/img_2.png)  
*Рис. 2 — Публикация ветки для Pull Request и генерация Release Notes.*

---

## 4. Ответы на контрольные вопросы

1. **Что такое окружение (Environment) и какие типы окружений существуют?**  
   Именованная цель развертывания (`staging`, `production`, динамические `review/*`, защищённые). Платформа хранит историю деплоев и URL каждого окружения.
2. **Что такое Review Apps и какие задачи они решают?**  
   Временные тестовые стенды, автоматически создаваемые для каждого Pull Request, чтобы тестировать и просматривать изменения до слияния в `main`.
3. **Как настроить автоматическое создание Review App при создании PR?**  
   Использовать триггер `on: pull_request: types: [opened, synchronize, reopened]` и динамическое имя `environment: name: review/pr-${{ github.event.pull_request.number }}`.
4. **Как настроить ручной деплой в production?**  
   В настройках GitHub Environment `production` включить *Required reviewers* (подтверждение перед запуском джобы).
5. **Как обеспечить, чтобы в production могли деплоить только определённые пользователи?**  
   Настроить список *Required reviewers* и политику *Deployment branches* (только `main`) в защищённом окружении.
6. **Как остановить Review App после слияния или закрытия PR?**  
   Добавить джобу с условием `if: github.event_name == 'pull_request' && github.event.action == 'closed'`.
7. **Что такое динамические окружения?**  
   Окружения, имена и URL которых формируются динамически во время выполнения пайплайна (например, по номеру PR или имени ветки).
8. **Как настроить переменные окружения только для конкретного окружения?**  
   В GitHub: *Settings → Environments → <имя_окружения> → Environment variables / secrets*.
9. **Как просмотреть историю деплоев и выполнить откат?**  
   Во вкладке *Deployments* репозитория GitHub выбрать нужное окружение и повторно запустить workflow для предыдущего стабильного коммита/тега.
10. **В чём разница между Continuous Deployment и Continuous Delivery?**  
    При Continuous Delivery выкладка в production требует ручного подтверждения, а при Continuous Deployment происходит полностью автоматически после успешных тестов.

---

## 5. Заключение
Освоена настройка статических (`staging`, `production`) и динамических (`review/pr-*`) окружений в GitHub Actions, подготовлено контейнеризованное Node.js-приложение и автоматизирована очистка тестовых окружений.
