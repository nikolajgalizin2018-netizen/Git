# Домашнее задание «Ветвление, merge и rebase»

**Выполнил:** Галицин Николай
**Репозиторий:** <https://github.com/nikolajgalizin2018-netizen/Git>
**Схема сети:** <https://github.com/nikolajgalizin2018-netizen/Git/network>

## Цель

Изучить ветвление в Git: `merge`, `rebase` (включая интерактивный), разрешение конфликтов и `push --force` для переписанной истории.

## Ход выполнения

### 1. Подготовка

В ветке `main` создан каталог `branching` с файлами `merge.sh` и `rebase.sh` — скрипт вывода параметров запуска через `"$*"` (все аргументы склеиваются в одну строку, поэтому цикл выполняется один раз).

```bash
git add branching/
git commit -m "prepare for merge and rebase"   # 46eb706
git push origin main
```

### 2. Ветка `git-merge`

```bash
git checkout -b git-merge
```

- `098d9d2 merge: @ instead *` — в `merge.sh` `"$*"` заменено на `"$@"`;
- `885bd71 merge: use shift` — скрипт переписан через `while [[ -n "$1" ]]` и `shift`.

```bash
git push -u origin git-merge
```

### 3. Параллельное изменение `main`

В `main` исправлен `rebase.sh` (использован `"$@"`, добавлен `echo "====="`) и отправлен коммит `96b45c5 main: fix rebase.sh`. Истории `main` и `git-merge` разошлись.

### 4. Ветка `git-rebase` от старого коммита

```bash
git checkout 46eb706           # detached HEAD
git checkout -b git-rebase
```

- `51c144b git-rebase 1` — в `rebase.sh` добавлены `"$@"`, `echo "Parameter: $param"`, `echo "====="`;
- `c5e82ad git-rebase 2` — строка вывода заменена на `echo "Next parameter: $param"`.

```bash
git push -u origin git-rebase
```

### 5. Merge `git-merge` в `main`

```bash
git checkout main
git merge git-merge            # без конфликтов: ветка меняла только merge.sh
git push origin main
```

Создан merge-коммит `d9152df Merge branch 'git-merge'`.

### 6. Rebase `git-rebase` на `main`

```bash
git checkout git-rebase
git rebase -i main
```

В редакторе у нижнего коммита `pick` заменён на `fixup` — два коммита объединяются в один. Далее два конфликта в `branching/rebase.sh`:

1. **Конфликт 1** (`git-rebase 1` против `main`): оставлено `echo "\$@ Parameter #$count = $param"`.
2. **Конфликт 2** (`fixup`-коммит): оставлено `echo "Next parameter: $param"`.

Для каждого конфликта:

```bash
git add branching/rebase.sh
git rebase --continue
```

Результат: `Successfully rebased and updated refs/heads/git-rebase` — ветка переписана в один коммит `b45adb9 git-rebase 1` поверх `main`.

### 7. Push переписанной ветки

Обычный `git push` отклонён (`non-fast-forward`), так как история переписана:

```text
 ! [rejected]  git-rebase -> git-rebase (non-fast-forward)
```

Отправка выполнена с `-f` (ветка личная, история переписана осознанно):

```bash
git push -u origin git-rebase -f
```

### 8. Merge `git-rebase` в `main`

```bash
git checkout main
git merge git-rebase           # Fast-forward, без конфликтов и merge-коммита
git push origin main
```

## Итог

```text
* d09e1c9 (HEAD -> main, origin/main) add report for branching/merge/rebase task
* b45adb9 (origin/git-rebase, git-rebase) git-rebase 1
*   d9152df Merge branch 'git-merge'
|\
| * 885bd71 (origin/git-merge, git-merge) merge: use shift
| * 098d9d2 merge: @ instead *
* | 96b45c5 main: fix rebase.sh
|/
* 46eb706 prepare for merge and rebase
* 57a40d1 Initial commit
```

Итоговые скрипты:

`branching/merge.sh` (из ветки `git-merge`):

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

`branching/rebase.sh` (из ветки `git-rebase`, после разрешения конфликтов):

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

- `merge` сохраняет историю и создаёт merge-коммит при расхождении веток; если ветка — прямой потомок, слияние идёт по `fast-forward`.
- `rebase` выстраивает линейную историю, но переписывает хеши коммитов; конфликты решаются по одному коммиту: правка → `git add` → `git rebase --continue`.
- Переписанную ветку отправляют только через `push --force` и только если ветка личная.
- `git rebase -i` с `fixup`/`squash` позволяет объединять коммиты перед слиянием.
