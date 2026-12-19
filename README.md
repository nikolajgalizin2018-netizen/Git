# Домашнее задание «Ветвление, merge и rebase»

**Выполнил:** Галицин Николай

**Репозиторий:** <https://github.com/nikolajgalizin2018-netizen/Git>

**Схема сети репозитория (GitHub Network):** <https://github.com/nikolajgalizin2018-netizen/Git/network>

---

## Цель работы

На практике изучить работу с ветками в Git: создание веток, коммиты в них, слияние через `merge`, переписывание истории через `rebase` (в том числе интерактивный), разрешение конфликтов и особенности отправки переписанной истории в удалённый репозиторий (`push --force`).

## Теоретическая справка

| Команда | Назначение |
|---|---|
| `git branch <имя>` / `git checkout -b <имя>` | создать ветку (соответственно, без и с переключением на неё) |
| `git switch <ветка>` / `git checkout <ветка>` | переключиться на ветку |
| `git checkout <хеш>` | перейти в состояние коммита (detached HEAD) |
| `git merge <ветка>` | слить ветку в текущую: создаётся merge-коммит (при расхождении историй) либо выполняется fast-forward (если текущая ветка — предок сливаемой) |
| `git rebase <ветка>` | перенести коммиты текущей ветки поверх указанной ветки, переписывая их хеши |
| `git rebase -i <ветка>` | интерактивный rebase: можно менять порядок, объединять (`squash`/`fixup`), удалять и переименовывать коммиты |
| `git add <файл>` + `git rebase --continue` | отметить конфликт разрешённым и продолжить rebase |
| `git rebase --abort` | отменить rebase и вернуться в исходное состояние |
| `git push -f` | отправить в удалённый репозиторий переписанную историю (только для своих веток!) |

**Merge vs rebase:**

- `merge` сохраняет реальную историю разработки, но создаёт дополнительные merge-коммиты и «разветвлённую» сеть;
- `rebase` выстраивает историю линейно и без лишних merge-коммитов, но переписывает хеши коммитов, поэтому требует `push --force` и недопустим для общих (уже разошедшихся к другим разработчикам) веток.

---

## Ход выполнения

### 1. Подготовка: общий коммит в ветке `main`

Создан каталог `branching` с двумя одинаковыми скриптами `merge.sh` и `rebase.sh`, выводящими параметры запуска:

```bash
#!/bin/bash
# display command line options

count=1
for param in "$*"; do
    echo "\$* Parameter #$count = $param"
    count=$(( $count + 1 ))
done
```

Конструкция `"$*"` склеивает все аргументы в одну строку, поэтому цикл выполняется один раз и скрипт выводит все параметры одной строкой — именно это далее «чинится» в двух разных ветках.

```bash
git add branching/
git commit -m "prepare for merge and rebase"
git push origin main
```

Коммит: `46eb706 prepare for merge and rebase`.

### 2. Ветка `git-merge`

Создана ветка от `main`:

```bash
git checkout -b git-merge
```

**Коммит 1 — `merge: @ instead *`** (`098d9d2`): `"$*"` заменено на `"$@"`, чтобы параметры обрабатывались по отдельности:

```bash
#!/bin/bash
# display command line options

count=1
for param in "$@"; do
    echo "\$@ Parameter #$count = $param"
    count=$(( $count + 1 ))
done
```

**Коммит 2 — `merge: use shift`** (`885bd71`): скрипт переписан через `while` и `shift`:

```bash
#!/bin/bash
# display command line options

count=1
while [[ -n "$1" ]]; do
    echo "Parameter #$count = $1"
    count=$(( $count + 1 ))
    shift
done
```

Оба коммита отправлены в удалённый репозиторий (`git push -u origin git-merge`).

### 3. Параллельное изменение `main`

Пока велась работа в `git-merge`, в ветке `main` изменён файл `branching/rebase.sh` — исправлен на `"$@"` и добавлен разделитель:

```bash
#!/bin/bash
# display command line options

count=1
for param in "$@"; do
    echo "\$@ Parameter #$count = $param"
    count=$(( $count + 1 ))
done

echo "====="
```

Коммит: `96b45c5 main: fix rebase.sh`, отправлен в `origin/main`. Таким образом, истории `main` и `git-merge` разошлись.

### 4. Ветка `git-rebase` от старого коммита

Смоделирована ситуация, когда разработчик ответвился не от последнего состояния `main`, а от коммита `prepare for merge and rebase`. По `git log` найден хеш `46eb706`, выполнен переход в detached HEAD и создана ветка:

```bash
git checkout 46eb706
git checkout -b git-rebase
```

**Коммит 1 — `git-rebase 1`**: `branching/rebase.sh` исправлен в «своём» стиле:

```bash
#!/bin/bash
# display command line options

count=1
for param in "$@"; do
    echo "Parameter: $param"
    count=$(( $count + 1 ))
done

echo "====="
```

**Коммит 2 — `git-rebase 2`**: строка вывода заменена на `echo "Next parameter: $param"`.

Обе ветки (`git-merge` и `git-rebase`) отправлены в `origin` и разошлись относительно `main`. Состояние веток до выполнения `merge`/`rebase`:

```text
* c5e82ad (origin/git-rebase, git-rebase) git-rebase 2
* 51c144b git-rebase 1
| * 885bd71 (origin/git-merge, git-merge) merge: use shift
| * 098d9d2 merge: @ instead *
* | 96b45c5 (origin/main, main) main: fix rebase.sh
|/
* 46eb706 prepare for merge and rebase
* 57a40d1 Initial commit
```

### 5. Merge ветки `git-merge` в `main`

```bash
git checkout main
git merge git-merge
```

Конфликтов не возникло, так как ветка `git-merge` меняла только `merge.sh`, а `main` — только `rebase.sh`. Git создал merge-коммит `d9152df Merge branch 'git-merge'`, изменения отправлены в `origin/main`.

### 6. Rebase ветки `git-rebase` на `main`

```bash
git checkout git-rebase
git rebase -i main
```

В открывшемся редакторе — два коммита ветки. Чтобы объединить их в один, у нижнего коммита `pick` заменён на `fixup`:

```text
pick  51c144b git-rebase 1
fixup c5e82ad git-rebase 2
```

При переносе первого коммита ветки `git-rebase` на вершину `main` возник конфликт в файле `branching/rebase.sh` — обе ветки правили одну и ту же строку вывода (`main` — `echo "\$@ Parameter #$count = $param"`, ветка `git-rebase` — `echo "Parameter: $param"`). Git оставил в файле стандартные маркеры конфликта:

```text
<<<<<<< HEAD
    echo "\$@ Parameter #$count = $param"
=======
    echo "Parameter: $param"
>>>>>>> 51c144b (git-rebase 1)
```

**Конфликт 1.** Маркеры и лишний вариант удалены, оставлена строка из `main`:

```bash
    echo "\$@ Parameter #$count = $param"
```

```bash
git add branching/rebase.sh
git rebase --continue
```

**Конфликт 2.** При применении второго коммита (`fixup`) Git снова остановился на той же строке — на этот раз с вариантом `echo "Next parameter: $param"`. Конфликт разрешён в пользу этого варианта:

```bash
    echo "Next parameter: $param"
```

```bash
git add branching/rebase.sh
git rebase --continue
```

После этого Git применил `fixup`-коммит к первому и объединил оба коммита в один с сообщением `git-rebase 1`:

```text
Successfully rebased and updated refs/heads/git-rebase
```

В результате ветка `git-rebase` переписана (`51c144b`/`c5e82ad` → один коммит `b45adb9 git-rebase 1`) и лежит поверх `main`.

### 7. Отправка переписанной ветки (`push --force`)

Обычный `git push` был отклонён:

```text
 ! [rejected]        git-rebase -> git-rebase (non-fast-forward)
error: failed to push some refs
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart.
```

Причина — переписанная история: новые коммиты не являются продолжением старых, отправленных ранее. Поскольку ветка `git-rebase` личная и история переписана осознанно, отправка выполнена с флагом `--force`:

```bash
git push -u origin git-rebase -f
```

```text
 + c5e82ad...b45adb9 git-rebase -> git-rebase (forced update)
branch 'git-rebase' set up to track 'origin/git-rebase'.
```

### 8. Merge ветки `git-rebase` в `main`

```bash
git checkout main
git merge git-rebase
```

Так как после rebase ветка `git-rebase` является прямым продолжением `main`, слияние прошло без конфликтов и без дополнительного merge-коммита — простой перемоткой:

```text
Обновление d9152df..b45adb9
Fast-forward
 branching/rebase.sh | 3 +--
 1 file changed, 1 insertion(+), 2 deletions(-)
```

Изменения отправлены в `origin/main`.

---

## Итоговое состояние репозитория

- Ветки `git-merge` и `git-rebase` созданы от одного коммита `46eb706 prepare for merge and rebase` и отправлены в `origin`.
- `git-merge` влита в `main` обычным `merge` (создан merge-коммит `d9152df`) — без конфликтов.
- `git-rebase` перед слиянием подвергнута `rebase -i` на `main`: конфликты в `branching/rebase.sh` разрешены, два коммита объединены через `fixup` в один (`b45adb9 git-rebase 1`), переписанная ветка отправлена через `push -f`, затем влита в `main` по `fast-forward`.
- Итоговая ветка `main` (`b45adb9`) включает наработки обеих веток:

```text
* b45adb9 (HEAD -> main, origin/main, origin/git-rebase, git-rebase) git-rebase 1
*   d9152df Merge branch 'git-merge'
|\
| * 885bd71 (origin/git-merge, git-merge) merge: use shift
| * 098d9d2 merge: @ instead *
* | 96b45c5 main: fix rebase.sh
|/
* 46eb706 prepare for merge and rebase
* 57a40d1 Initial commit
```

Итоговое содержимое скриптов:

`branching/merge.sh` — вариант с `while` и `shift` (из ветки `git-merge`):

```bash
#!/bin/bash
# display command line options

count=1
while [[ -n "$1" ]]; do
    echo "Parameter #$count = $1"
    count=$(( $count + 1 ))
    shift
done
```

`branching/rebase.sh` — вариант с `"$@"`, выводом `Next parameter: $param` и разделителем `=====` (из ветки `git-rebase`, после разрешения конфликтов):

```bash
#!/bin/bash
# display command line options

count=1
for param in "$@"; do
    echo "Next parameter: $param"
    count=$(( $count + 1 ))
done

echo "====="
```

## Выводы

1. Ветка в Git — это всего лишь указатель на коммит; создание ветки не копирует файлы и выполняется мгновенно.
2. `merge` сохраняет обе линии истории и при расхождении создаёт merge-коммит; если же сливаемая ветка — прямой потомок текущей, слияние идёт по `fast-forward` без нового коммита.
3. `rebase` переносит коммиты ветки на новую базу, делая историю линейной, но изменяет хеши коммитов. Конфликты при `rebase` решаются по одному коммиту за раз: правка файла → `git add` → `git rebase --continue`.
4. Переписанную ветку нельзя отправить обычным `push` — Git защищает удалённую историю от неявной перезаписи. Флаг `--force` допустим только для собственных веток, история которых ещё не используется другими разработчиками.
5. Интерактивный `git rebase -i` позволяет «причесать» историю перед слиянием — объединять коммиты (`fixup`/`squash`), менять их порядок и сообщения.

## Ссылки

- Репозиторий: <https://github.com/nikolajgalizin2018-netizen/Git>
- Отчёт (этот файл): <https://github.com/nikolajgalizin2018-netizen/Git/blob/main/README.md>
- Схема сети: <https://github.com/nikolajgalizin2018-netizen/Git/network>
