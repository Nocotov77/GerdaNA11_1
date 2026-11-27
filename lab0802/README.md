# Отчет по лабораторной работе №8: «Git Submodules, Git LFS и Container Registry в GitHub»

**Дисциплина:** Системы контроля версий  
**Курс:** 3  
**Семестр:** 5  
**Студент:** Герда Никита Андреевич

### **Ссылка на репозиторий с проектом**
```text
https://github.com/Nocotov77/GerdaNA_Gitwork/tree/main
```

---

## 1. Цель работы
1. Освоить работу с Git Submodules для подключения внешних репозиториев-зависимостей.
2. Изучить Git LFS (Large File Storage) для эффективного хранения бинарных файлов.
3. Настроить публикацию Docker-образов в GitHub Container Registry (`ghcr.io`) через GitHub Actions.
4. Сравнить подходы Git Submodules и Git Subtree.

---

## 2. Структура проектов
```text
lab08_parent/
├── .gitmodules
├── README.md
└── libs/
    └── shared/              # Submodule (lab08_shared)

lab08_lfs/
├── .gitattributes           # Правила отслеживания Git LFS
├── document.pdf             # Бинарный файл под управлением LFS
└── sample.png               # Бинарный файл под управлением LFS

lab08_registry/
├── .github/workflows/ghcr.yml
├── app.py
└── Dockerfile
```

---

## 3. Ход выполнения работы

### Часть 1. Git Submodules
1. Создан репозиторий библиотеки `lab08_shared` с модулем `utils.py`.
2. В родительском проекте `lab08_parent` подключён сабмодуль в `libs/shared` (`git submodule add`).
3. Проверено рекурсивное клонирование `git clone --recursive` в `lab08_parent_clone`.
4. В сабмодуле добавлена функция `multiply`, изменения зафиксированы, после чего обновлена ссылка на коммит сабмодуля в родительском проекте.

![Работа с Git Submodules](img/img_1.png)  
*Рис. 1 — Подключение, рекурсивное клонирование и обновление Git Submodule.*

### Часть 2. Git LFS
1. Выполнена инициализация `git lfs install` и настроено отслеживание `*.png`, `*.pdf`, `*.mp4`.
2. Добавлены тестовые бинарные файлы `sample.png` и `document.pdf` (по 1 МБ).
3. Командами `git lfs ls-files` и `git lfs status` подтверждено, что файлы хранятся в LFS, а в основном Git-репозитории находятся только указатели.

![Работа с Git LFS](img/img_2.png)  
*Рис. 2 — Настройка отслеживания и проверка объектов Git LFS.*

### Часть 3. GitHub Container Registry (`ghcr.io`)
1. Создан `Dockerfile` на базе `python:3.11-slim` для `app.py`.
2. Настроен workflow `.github/workflows/ghcr.yml` с авторизацией через `secrets.GITHUB_TOKEN` (`docker/login-action@v3`) и сборкой/публикацией образа (`docker/build-push-action@v5`) в `ghcr.io`.
3. Проверена локальная версия Docker (`28.5.2`) и отправлены изменения в репозиторий.

![Container Registry GHCR](img/img_3.png)  
*Рис. 3 — Проверка Docker и публикация конфигурации GHCR workflow.*

---

## 4. Ответы на контрольные вопросы

1. **Что такое Git Submodule и для чего он используется?**  
   Механизм включения одного Git-репозитория внутрь другого с фиксацией конкретного хеша коммита. Используется для общих библиотек и зависимостей.
2. **Как добавить submodule в существующий репозиторий?**  
   Командой `git submodule add <url> <путь>`.
3. **Как клонировать репозиторий со всеми submodule?**  
   `git clone --recursive <url>` (или после обычного клонирования выполнить `git submodule update --init --recursive`).
4. **Что такое Git LFS и для чего он предназначен?**  
   Расширение Git для хранения больших бинарных файлов вне основной истории (в репозитории хранятся лёгкие текстовые указатели).
5. **Как настроить Git LFS в проекте?**  
   Выполнить `git lfs install`, затем `git lfs track "<маска>"` и закоммитить `.gitattributes`.
6. **Какие типы файлов рекомендуется хранить в LFS?**  
   Изображения (`.png`, `.psd`), видео (`.mp4`), аудио, архивы (`.zip`), модели ML, документы (`.pdf`).
7. **Что такое Container Registry и как он интегрируется с CI/CD?**  
   Реестр Docker-образов (`ghcr.io` в GitHub), куда CI/CD пайплайн автоматически пушит собранные образы.
8. **Как опубликовать Docker-образ в Container Registry?**  
   Авторизоваться (`docker login ghcr.io`), собрать образ (`docker build -t ghcr.io/<user>/<app>:latest .`) и выполнить `docker push`.
9. **В чём разница между Git Submodules и Git Subtree?**  
   Submodule хранит ссылку на внешний репозиторий и отдельный `.git`, а Subtree копирует код прямо в историю основного репозитория.
10. **Как использовать образ из Container Registry в другом проекте?**  
    Указать его в `FROM ghcr.io/<user>/<app>:<tag>` в `Dockerfile` или загрузить через `docker pull`.

---

## 5. Заключение
Отработаны практические сценарии работы с Git Submodules, Git LFS и настройкой публикации Docker-образов в GitHub Container Registry (`ghcr.io`).
