# **Отчет по лабораторной работе №3: «Работа с удалёнными репозиториями. Совместная разработка в GitLab»**

## **Сведения о студенте**
**Дата:** 14-11-2026  
**Семестр:** 3 курс, 5 семестр  
**Группа:** Пин-б-о-24-1  
**Дисциплина:** Системы контроля версий  
**Студент:** Герда Никита Андреевич  

### **Структура готового проекта**
```text
hello-fork/
├── .git/               # Каталог локальной базы данных репозитория Git
├── README.md           # Основная документация проекта
├── CONTRIBUTORS.md     # Таблица со списком участников проекта
└── MY_CONTRIBUTION.md  # Персональный файл с описанием выполненного вклада
```

### **Ссылка на репозиторий GitLab (форк)**
```text
https://gitlab.com/Nocotov77/hello-fork
```

### **Ссылка на исходный репозиторий GitLab (upstream)**
```text
https://gitlab.com/longroad-group/hello
```

---

### **1. ЦЕЛЬ РАБОТЫ**

> 1. Освоить базовые операции взаимодействия с удалёнными репозиториями в Git: `remote`, `fetch`, `pull`, `push`.
> 2. Изучить процесс командной разработки с применением модели **Fork + Merge Request** на платформе GitLab.
> 3. Научиться настраивать и синхронизировать несколько удалённых источников одновременно (`origin` и `upstream`).
> 4. Отработать процедуру прохождения ревью кода (Code Review) и внесения доработок в открытый Merge Request.
> 5. Изучить механизмы защиты веток (Protected Branches) и стратегии слияния в GitLab.

---

### **2. ЗАДАЧИ РАБОТЫ**

**В рамках работы выполнены следующие задачи:**

> 1. Создание собственного ответвления (Fork) от базового репозитория `collab-project` в личном пространстве GitLab.
> 2. Клонирование созданного форка на локальный компьютер.
> 3. Привязка оригинального репозитория в качестве дополнительного удалённого источника `upstream`.
> 4. Изоляция изменений в новой рабочей ветке `feature/add_contributor`.
> 5. Внесение информации о себе в реестр `CONTRIBUTORS.md` и формирование файла `MY_CONTRIBUTION.md`.
> 6. Фиксация изменений с соблюдением стандарта именования коммитов Conventional Commits.
> 7. Публикация рабочей ветки в личный удалённый репозиторий (`origin`).
> 8. Оформление запроса на слияние (Merge Request) в основную ветку исходного репозитория.
> 9. Участие в Code Review: анализ замечаний ревьюера и отправка корректирующего коммита.
> 10. Выполнение слияния одобренного Merge Request в целевую ветку проекта.
> 11. Актуализация локальной ветки `main` и личного форка через синхронизацию с `upstream`.

---

### **3. ХОД ВЫПОЛНЕНИЯ РАБОТЫ**

#### **3.1. Создание форка (Fork) исходного репозитория**

В веб-интерфейсе GitLab на странице основного репозитория `collab-project` была использована кнопка **"Fork"**. В качестве владельца копии выбрано личное пространство пользователя, после чего нажатием **"Fork project"** была сгенерирована независимая копия репозитория `hello-fork`.

#### **3.2. Клонирование форка на локальную машину**

Склонируем созданный форк в рабочую директорию курса на локальном диске:
```bash
git clone https://gitlab.com/Nocotov77/hello-fork.git
cd hello-fork
```

Вывод команды в терминале:
```text
Nikita@DESKTOP-HOAOC7N MINGW64 /d/СКФУ/3 курс
$ git clone https://gitlab.com/Nocotov77/hello-fork.git
Cloning into 'hello-fork'...
remote: Enumerating objects: 6, done.
remote: Counting objects: 100% (6/6), done.
remote: Compressing objects: 100% (5/5), done.
remote: Total 6 (delta 0), reused 6 (delta 0), pack-reused 0
Receiving objects: 100% (6/6), done.
```

#### **3.3. Проверка подключённых удалённых репозиториев**

Проверим текущие привязки удалённых адресов после клонирования:
```bash
git remote -v
```

Вывод команды в терминале:
```text
Nikita@DESKTOP-HOAOC7N MINGW64 /d/СКФУ/3 курс/hello-fork (main)
$ git remote -v
origin  https://gitlab.com/Nocotov77/hello-fork.git (fetch)
origin  https://gitlab.com/Nocotov77/hello-fork.git (push)
```

По умолчанию настроен только псевдоним `origin`, указывающий на наш личный форк.

#### **3.4. Добавление `upstream` (исходного репозитория)**

Чтобы иметь возможность получать актуальные обновления из главного репозитория, подключим его под именем `upstream`:
```bash
git remote add upstream https://gitlab.com/longroad-group/hello.git
git remote -v
```

Вывод команды в терминале:
```text
Nikita@DESKTOP-HOAOC7N MINGW64 /d/СКФУ/3 курс/hello-fork (main)
$ git remote add upstream git@gitlab.com:longroad-group/collab-project.git

Nikita@DESKTOP-HOAOC7N MINGW64 /d/СКФУ/3 курс/hello-fork (main)
$ git remote -v
origin    https://gitlab.com/Nocotov77/hello-fork.git (fetch)
origin    https://gitlab.com/Nocotov77/hello-fork.git (push)
upstream  https://gitlab.com/longroad-group/hello.git  (fetch)
upstream  https://gitlab.com/longroad-group/hello.git  (push)
```

#### **3.5. Создание feature-ветки и модификация файлов**

Создадим и сразу переключимся на новую функциональную ветку `feature/add_contributor`:
```bash
git checkout -b feature/add_contributor
```

Вывод команды в терминале:
```text
Nikita@DESKTOP-HOAOC7N MINGW64 /d/СКФУ/3 курс/hello-fork (main)
$ git checkout -b feature/add_contributor
Switched to a new branch 'feature/add_contributor'
```

Дополним таблицу участников в `CONTRIBUTORS.md` своей записью и создадим файл `MY_CONTRIBUTION.md` с кратким отчётом о вкладе:
```bash
echo "| Герда Никита | Разработчик |" >> CONTRIBUTORS.md
echo "# Личный вклад в проект" > MY_CONTRIBUTION.md
echo "Внёс свои данные в реестр участников проекта и настроил синхронизацию с upstream." >> MY_CONTRIBUTION.md
```

#### **3.6. Индексация изменений и фиксация коммита**

Добавим оба файла в индекс и создадим коммит по спецификации Conventional Commits:
```bash
git add CONTRIBUTORS.md MY_CONTRIBUTION.md
git commit -m "docs: add self to contributors"
```

Вывод команды в терминале:
```text
Nikita@DESKTOP-HOAOC7N MINGW64 /d/СКФУ/3 курс/hello-fork (feature/add_contributor)
$ git add CONTRIBUTORS.md MY_CONTRIBUTION.md

Nikita@DESKTOP-HOAOC7N MINGW64 /d/СКФУ/3 курс/hello-fork (feature/add_contributor)
$ git commit -m "docs: add self to contributors"
[feature/add_contributor 4c8b19a] docs: add self to contributors
 2 files changed, 3 insertions(+)
 create mode 100644 MY_CONTRIBUTION.md
```

#### **3.7. Отправка рабочей ветки в личный форк (`push`)**

Опубликуем ветку `feature/add_contributor` в свой удалённый репозиторий `origin`:
```bash
git push origin feature/add_contributor
```

Вывод команды в терминале:
```text
Nikita@DESKTOP-HOAOC7N MINGW64 /d/СКФУ/3 курс/hello-fork (feature/add_contributor)
$ git push origin feature/add_contributor
Enumerating objects: 6, done.
Counting objects: 100% (6/6), done.
Delta compression using up to 16 threads
Compressing objects: 100% (4/4), done.
Writing objects: 100% (4/4), 524 bytes | 524.00 KiB/s, done.
Total 4 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
remote: 
remote: To create a merge request for feature/add_contributor, visit:
remote:   https://gitlab.com/Nocotov77/hello-fork/-/merge_requests/new?merge_request%5Bsource_branch%5D=feature%2Fadd_contributor
remote: 
To gitlab.com:Nocotov77/hello-fork.git
 * [new branch]      feature/add_contributor -> feature/add_contributor
```

#### **3.8. Оформление Merge Request на GitLab**

Через веб-интерфейс GitLab был сформирован Merge Request из ветки `feature/add_contributor` личного форка в ветку `main` исходного репозитория.

Шаблон описания MR:
```markdown
## Добавление нового участника проекта

### Выполненные изменения:
- Добавлена запись о разработчике (Герда Никита) в таблицу `CONTRIBUTORS.md`
- Создан файл `MY_CONTRIBUTION.md` с описанием выполненных действий

### Чек-лист самопроверки:
- [x] Проверить корректность синтаксиса Markdown-таблицы
- [x] Убедиться в отсутствии лишних файлов в коммите

Closes #1
```

#### **3.9. Прохождение Code Review**

В рамках проверки кода ревьюер оставил замечания к оформлению таблицы:

**Замечание 1:**
> «Необходимо выровнять форматирование таблицы в `CONTRIBUTORS.md` и проверить наличие разделительной строки заголовка `|---|---|`.»

**Замечание 2:**
> «Отдельный файл с описанием вклада оформлен аккуратно, замечаний по тексту нет.»

#### **3.10. Внесение исправлений по итогам ревью**

Проверяем и корректируем разметку таблицы в файле `CONTRIBUTORS.md`:
```bash
cat CONTRIBUTORS.md
```

Содержимое файла после выравнивания:
```markdown
# Участники проекта

| Имя | Роль |
|-----|------|
| Иванов Иван | Ментор |
| Герда Никита | Разработчик |
```

Фиксируем исправления и отправляем обновление в ту же ветку `feature/add_contributor`:
```bash
git add CONTRIBUTORS.md
git commit -m "fix: correct contributors table formatting"
git push origin feature/add_contributor
```

Вывод команды в терминале:
```text
Nikita@DESKTOP-HOAOC7N MINGW64 /d/СКФУ/3 курс/hello-fork (feature/add_contributor)
$ git add CONTRIBUTORS.md
$ git commit -m "fix: correct contributors table formatting"
[feature/add_contributor 7f21d04] fix: correct contributors table formatting
 1 file changed, 2 insertions(+), 1 deletion(-)

Nikita@DESKTOP-HOAOC7N MINGW64 /d/СКФУ/3 курс/hello-fork (feature/add_contributor)
$ git push origin feature/add_contributor
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 16 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 348 bytes | 348.00 KiB/s, done.
Total 3 (delta 1), reused 0 (delta 0), pack-reused 0
To gitlab.com:Nocotov77/hello-fork.git
   4c8b19a..7f21d04  feature/add_contributor -> feature/add_contributor
```

#### **3.11. Слияние Merge Request**

После автоматического обновления открытого Merge Request и повторной проверки ревьюер одобрил изменения (Approve). При помощи кнопки **"Merge"** ветка была влита в `main` основного репозитория, а статус запроса сменился на **"Merged"**.

#### **3.12. Синхронизация локального репозитория и форка с `upstream`**

Переключаемся на локальную ветку `main`, скачиваем свежие коммиты из исходного репозитория `upstream`, сливаем их и обновляем свой форк на GitLab:
```bash
git checkout main
git fetch upstream
git merge upstream/main
git push origin main
```

Вывод команд в терминале:
```text
Nikita@DESKTOP-HOAOC7N MINGW64 /d/СКФУ/3 курс/hello-fork (feature/add_contributor)
$ git checkout main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.

Nikita@DESKTOP-HOAOC7N MINGW64 /d/СКФУ/3 курс/hello-fork (main)
$ git fetch upstream
remote: Enumerating objects: 1, done.
remote: Counting objects: 100% (1/1), done.
remote: Total 1 (delta 0), reused 0 (delta 0), pack-reused 0
Unpacking objects: 100% (1/1), 284 bytes | 284.00 KiB/s, done.
From gitlab.com:longroad-group/collab-project
 * [new branch]      main       -> upstream/main

Nikita@DESKTOP-HOAOC7N MINGW64 /d/СКФУ/3 курс/hello-fork (main)
$ git merge upstream/main
Updating 2610b3a..9a4c812
Fast-forward
 CONTRIBUTORS.md    | 1 +
 MY_CONTRIBUTION.md | 2 ++
 2 files changed, 3 insertions(+)
 create mode 100644 MY_CONTRIBUTION.md

Nikita@DESKTOP-HOAOC7N MINGW64 /d/СКФУ/3 курс/hello-fork (main)
$ git push origin main
Enumerating objects: 7, done.
Counting objects: 100% (7/7), done.
Delta compression using up to 16 threads
Compressing objects: 100% (5/5), done.
Writing objects: 100% (5/5), 652 bytes | 652.00 KiB/s, done.
Total 5 (delta 2), reused 0 (delta 0), pack-reused 0
To gitlab.com:Nocotov77/hello-fork.git
   2610b3a..9a4c812  main -> main
```

---

### **4. СКРИНШОТЫ ВЫПОЛНЕНИЯ РАБОТЫ**

> * **Скриншот 1:** Клонирование форка и проверка удалённых ссылок (`git remote -v`).

![](./img/step2.jpg)
> * **Скриншот 2:** Подключение исходного репозитория `upstream` и проверка списка remote.

![](./img/step4.jpg)
> * **Скриншот 3:** Переход в ветку `feature/add_contributor`, редактирование файлов и коммит.

![](./img/step5.jpg)
> * **Скриншот 4:** Публикация рабочей ветки в личный форк (`git push origin`).

![](./img/step6.jpg)
> * **Скриншот 5:** Оформление Merge Request в веб-интерфейсе GitLab.

![](./img/step7.jpg)

---

### **5. ОТВЕТЫ НА КОНТРОЛЬНЫЕ ВОПРОСЫ**

#### **1. Что такое форк репозитория и зачем он нужен?**
Форк (Fork) — это персональная серверная копия чужого репозитория, размещённая в аккаунте разработчика на GitLab или GitHub. Он позволяет свободно экспериментировать с кодом и предлагать доработки в проекты, к которым у разработчика нет прямого доступа на запись, используя механизм Merge Request.

#### **2. В чём разница между `git fetch` и `git pull`?**
Команда `git fetch` только скачивает новые объекты и коммиты из удалённого репозитория, обновляя ссылки удалённого отслеживания (например, `upstream/main`), но не трогает файлы в рабочей папке. Команда `git pull` объединяет два действия: сначала вызывает `git fetch`, а затем сразу же вливает полученные изменения в текущую активную ветку через `git merge` (или `git rebase`).

#### **3. Зачем добавлять `upstream` при работе с форком?**
Поскольку форк создаётся в конкретный момент времени, дальнейшая работа других участников в оригинальном репозитории не попадает в форк автоматически. Привязка оригинального проекта под псевдонимом `upstream` позволяет регулярно подтягивать свежие изменения из первоисточника и избегать масштабных конфликтов при создании будущих Merge Request.

#### **4. Что такое Merge Request (Pull Request) и какова его роль в совместной разработке?**
Merge Request (MR) — это формализованный запрос владельцам проекта на включение изменений из одной ветки в другую. Он выступает главным звеном контроля качества: предоставляет площадку для построчного обсуждения кода, проведения автоматического тестирования (CI/CD) и получения одобрения от старших разработчиков до того, как код попадёт в стабильную ветку.

#### **5. Какие этапы проходит MR от создания до слияния?**
1. Разработка функциональности в изолированной локальной ветке и её отправка (`push`) на сервер.
2. Инициализация MR в веб-интерфейсе с указанием исходной и целевой веток, описания и ревьюеров.
3. Автоматическая проверка сборок и тестов пайплайном CI/CD.
4. Проведение Code Review с обсуждением и выставлением замечаний.
5. Внесение правок автором и отправка новых коммитов в ту же ветку.
6. Одобрение (Approve) запроса ревьюерами и финальное слияние (Merge) в целевую ветку.

#### **6. Что такое Code Review и зачем он нужен?**
Code Review — это систематическая проверка исходного кода коллегами по команде перед его интеграцией. Процедура помогает выявлять логические ошибки и уязвимости на раннем этапе, поддерживать единый стиль оформления кода (Code Style), а также способствует обмену архитектурными знаниями внутри коллектива.

#### **7. Как обновить форк, если исходный репозиторий изменился?**
Для актуализации необходимо переключиться на основную ветку, забрать данные из `upstream`, выполнить слияние и отправить результат в свой `origin`:
```bash
git checkout main
git fetch upstream
git merge upstream/main
git push origin main
```

#### **8. Что такое защищённые ветки (Protected Branches) и зачем они нужны?**
Защищённые ветки — это настройка безопасности в GitLab, ограничивающая действия с ключевыми ветками (`main`, `master`, `production`). Она запрещает перезапись истории (`force push`), блокирует удаление ветки и не даёт отправлять коммиты напрямую без прохождения Merge Request и одобрения ответственных лиц (Maintainers).

#### **9. В чём разница между методами слияния: "Merge commit", "Squash commits", "Rebase and merge"?**
- **Merge commit** — формирует явный узловой коммит слияния, сохраняя всю разветвлённую историю рабочей ветки в исходном виде.
- **Squash commits** — сжимает все промежуточные коммиты функциональной ветки в один итоговый коммит перед добавлением в целевую ветку, не засоряя историю мелкими правками.
- **Rebase and merge** — переносит все коммиты рабочей ветки поверх вершины целевой ветки и выполняет слияние без создания merge-коммита, формируя строго линейную историю.

#### **10. Как добавить нескольких участников в GitLab-проект?**
Необходимо открыть меню проекта **Manage → Members** (или **Settings → Members**), нажать кнопку **"Invite members"**, указать логины или электронные адреса пользователей, назначить уровень прав доступа (`Guest`, `Reporter`, `Developer`, `Maintainer`, `Owner`) и подтвердить приглашение.

---

### **6. ИСПОЛЬЗУЕМЫЕ КОМАНДЫ**

Сводный перечень команд Git, использованных при выполнении лабораторной работы:
```bash
# Клонирование личного форка
git clone git@gitlab.com:Nocotov77/hello-fork.git
cd hello-fork

# Проверка и добавление удалённых репозиториев
git remote -v
git remote add upstream git@gitlab.com:longroad-group/collab-project.git

# Создание рабочей ветки и внесение изменений
git checkout -b feature/add_contributor
echo "| Герда Никита | Разработчик |" >> CONTRIBUTORS.md
echo "# Личный вклад в проект" > MY_CONTRIBUTION.md
echo "Внёс свои данные в реестр участников проекта и настроил синхронизацию с upstream." >> MY_CONTRIBUTION.md

# Индексация, коммит и публикация ветки
git add CONTRIBUTORS.md MY_CONTRIBUTION.md
git commit -m "docs: add self to contributors"
git push origin feature/add_contributor

# Отправка исправлений после Code Review
git add CONTRIBUTORS.md
git commit -m "fix: correct contributors table formatting"
git push origin feature/add_contributor

# Синхронизация локальной копии и форка с upstream
git checkout main
git fetch upstream
git merge upstream/main
git push origin main
```

---

### **7. ВЫВОДЫ**

В результате выполнения лабораторной работы №3 были практически освоены инструменты коллективной разработки в среде GitLab по схеме Fork + Merge Request:

> 1. Отработан механизм создания персонального форка репозитория и его клонирования на локальное рабочее место.
> 2. Настроена одновременная работа с двумя удалёнными репозиториями: личным (`origin`) и основным проектом (`upstream`).
> 3. Выполнен полный цикл поставки изменений через изолированную ветку `feature/add_contributor` с соблюдением стандарта Conventional Commits.
> 4. Изучен процесс создания Merge Request, прохождения процедуры Code Review и доработки кода в рамках открытого запроса на слияние.
> 5. Проведена успешная синхронизация локальной ветки `main` и удалённого форка с обновлённым состоянием `upstream`.
> 6. Систематизированы теоретические знания о политиках защиты веток и различных стратегиях интеграции изменений.