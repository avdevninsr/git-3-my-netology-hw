# Домашнее задание к занятию «Ветвления в Git»

Схема коммитов на GitHub снова работает некорректно (слишком поздно отображаются изменения), поэтому используется схема из GitLab.</br>
Также многие моменты описаны кодом, а не скриншотами.</br>
[Репозиторий devops-netology на GitHub](https://github.com/avdevninsr2/devops-netology).</br>
[Репозиторий devops-netology на GitLab](https://gitlab.com/netology-group2/devops-netology).</br>
Создал каталог branching и файлы merge.sh и rebase.sh с содержимым:</br>
```
tankist@course-project:~/devops-netology$ mkdir branching
tankist@course-project:~/devops-netology$ cd branching
tankist@course-project:~/devops-netology/branching$ nano merge.sh

#!/bin/bash
# display comand line options

count=1
for param in "$*"; do
        echo "\$* Parametr #$count = $param"
        count=$(( $count + 1 ))
done

tankist@course-project:~/devops-netology/branching$ nano rebase.sh

#!/bin/bash
# display comand line options

count=1
for param in "$*"; do
        echo "\$* Parametr #$count = $param"
        count=$(( $count + 1 ))
done
```
Создал коммит с описанием prepare for merge and rebase и отправим его в ветку main:</br>
```
tankist@course-project:~/devops-netology/branching$ cd ..
tankist@course-project:~/devops-netology$ git add .
tankist@course-project:~/devops-netology$ git commit -m 'prepare for merge and rebase'
[main b4000fe] prepare for merge and rebase
 3 files changed, 17 insertions(+)
 create mode 100644 .README.md
 create mode 100644 branching/merge.sh
 create mode 100644 branching/rebase.sh
tankist@course-project:~/devops-netology$ git push origin main
Username for 'https://github.com': avdevninsr2
Password for 'https://avdevninsr2@github.com':
Enumerating objects: 7, done.
Counting objects: 100% (7/7), done.
Compressing objects: 100% (5/5), done.
Writing objects: 100% (6/6), 683 bytes | 341.00 KiB/s, done.
Total 6 (delta 1), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (1/1), done.
To https://github.com/avdevninsr2/devops-netology
   683f848..b4000fe  main -> main
tankist@course-project:~/devops-netology$ git push gitlab main
Enumerating objects: 7, done.
Counting objects: 100% (7/7), done.
Compressing objects: 100% (5/5), done.
Writing objects: 100% (6/6), 683 bytes | 341.00 KiB/s, done.
Total 6 (delta 1), reused 0 (delta 0), pack-reused 0
To gitlab.com:netology-group2/devops-netology.git
   683f848..b4000fe  main -> main
```

### Подготовка файла merge.sh

Создал ветку git-merge:</br>
```
tankist@course-project:~/devops-netology$ git checkout -b git-merge
Switched to a new branch 'git-merge'
tankist@course-project:~/devops-netology$ git branch
  fix
* git-merge
  main
```
Заменил содержимое файла merge.sh на указанный в задании скрипт:</br>
```
tankist@course-project:~/devops-netology$ nano branching/merge.sh

#!/bin/bash
# display command line options

count=1
for param in "$@"; do
    echo "\$@ Parameter #$count = $param"
    count=$(( $count + 1 ))
done

tankist@course-project:~/devops-netology$ git status
On branch git-merge
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   branching/merge.sh
no changes added to commit (use "git add" and/or "git commit -a")
```
Создал коммит "merge: @ instead *" и запушил изменения в репозиторий:</br>
```
tankist@course-project:~/devops-netology$ git add branching/merge.sh
tankist@course-project:~/devops-netology$ git commit -m 'merge: @ instead *'
[git-merge be4312e] merge: @ instead *
 1 file changed, 4 insertions(+), 4 deletions(-)
tankist@course-project:~/devops-netology$ git push --set-upstream origin git-merge
Username for 'https://github.com': avdevninsr2
Password for 'https://avdevninsr2@github.com':
Enumerating objects: 7, done.
Counting objects: 100% (7/7), done.
Compressing objects: 100% (4/4), done.
Writing objects: 100% (4/4), 457 bytes | 457.00 KiB/s, done.
Total 4 (delta 1), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
remote:
remote: Create a pull request for 'git-merge' on GitHub by visiting:
remote:      https://github.com/avdevninsr2/devops-netology/pull/new/git-merge
remote:
To https://github.com/avdevninsr2/devops-netology
 * [new branch]      git-merge -> git-merge
Branch 'git-merge' set up to track remote branch 'git-merge' from 'origin'.
tankist@course-project:~/devops-netology$ git push --set-upstream gitlab git-merge
Enumerating objects: 7, done.
Counting objects: 100% (7/7), done.
Compressing objects: 100% (4/4), done.
Writing objects: 100% (4/4), 457 bytes | 457.00 KiB/s, done.
Total 4 (delta 1), reused 0 (delta 0), pack-reused 0
remote:
remote: To create a merge request for git-merge, visit:
remote:   https://gitlab.com/netology-group2/devops-netology/-/merge_requests/new?merge_request%5Bsource_branch%5D=git-merge
remote:
To gitlab.com:netology-group2/devops-netology.git
 * [new branch]      git-merge -> git-merge
Branch 'git-merge' set up to track remote branch 'git-merge' from 'gitlab'.
```
Вношу изменения в файл merge.sh и создаю коммит merge: use shift и отправляю изменения в репозиторий:</br>
```
tankist@course-project:~/devops-netology$ nano branching/merge.sh

#!/bin/bash
# display command line options

count=1
while [[ -n "$1" ]]; do
    echo "Parameter #$count = $1"
    count=$(( $count + 1 ))
    shift
done

tankist@course-project:~/devops-netology$ git add branching/merge.sh
tankist@course-project:~/devops-netology$ git commit -m 'merge: use shift'
[git-merge dc41138] merge: use shift
 1 file changed, 3 insertions(+), 2 deletions(-)
tankist@course-project:~/devops-netology$ git push --set-upstream origin git-merge
Username for 'https://github.com': avdevninsr2
Password for 'https://avdevninsr2@github.com':
Enumerating objects: 7, done.
Counting objects: 100% (7/7), done.
Compressing objects: 100% (4/4), done.
Writing objects: 100% (4/4), 459 bytes | 459.00 KiB/s, done.
Total 4 (delta 1), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To https://github.com/avdevninsr2/devops-netology
   be4312e..dc41138  git-merge -> git-merge
Branch 'git-merge' set up to track remote branch 'git-merge' from 'origin'.
tankist@course-project:~/devops-netology$ git push --set-upstream gitlab git-merge
Enumerating objects: 7, done.
Counting objects: 100% (7/7), done.
Compressing objects: 100% (4/4), done.
Writing objects: 100% (4/4), 459 bytes | 459.00 KiB/s, done.
Total 4 (delta 1), reused 0 (delta 0), pack-reused 0
remote:
remote: To create a merge request for git-merge, visit:
remote:   https://gitlab.com/netology-group2/devops-netology/-/merge_requests/new?merge_request%5Bsource_branch%5D=git-merge
remote:
To gitlab.com:netology-group2/devops-netology.git
   be4312e..dc41138  git-merge -> git-merge
Branch 'git-merge' set up to track remote branch 'git-merge' from 'gitlab'.
```

### Изменение ветки main

Вернулся в ветку main и иземнил содержимое файла rebase.sh:</br>
```
tankist@course-project:~/devops-netology$ git checkout main
Switched to branch 'main'
Your branch is up to date with 'gitlab/main'.
tankist@course-project:~/devops-netology$ git branch
  fix
  git-merge
* main
tankist@course-project:~/devops-netology$ nano branching/rebase.sh

#!/bin/bash
# display command line options

count=1
for param in "$@"; do
    echo "\$@ Parameter #$count = $param"
    count=$(( $count + 1 ))
done

echo "====="
```
Отправил изменения в ветку main:</br>
```
tankist@course-project:~/devops-netology$ git add branching/rebase.sh
tankist@course-project:~/devops-netology$ git commit -m 'Отправил изменения в ветку main'
[main 1fc5a8b] Отправил изменения в ветку main
 1 file changed, 6 insertions(+), 4 deletions(-)
tankist@course-project:~/devops-netology$ git push origin main
Username for 'https://github.com': avdevninsr2
Password for 'https://avdevninsr2@github.com':
Enumerating objects: 7, done.
Counting objects: 100% (7/7), done.
Compressing objects: 100% (4/4), done.
Writing objects: 100% (4/4), 507 bytes | 507.00 KiB/s, done.
Total 4 (delta 1), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To https://github.com/avdevninsr2/devops-netology
   b4000fe..1fc5a8b  main -> main
tankist@course-project:~/devops-netology$ git push gitlab main
Enumerating objects: 7, done.
Counting objects: 100% (7/7), done.
Compressing objects: 100% (4/4), done.
Writing objects: 100% (4/4), 507 bytes | 507.00 KiB/s, done.
Total 4 (delta 1), reused 0 (delta 0), pack-reused 0
To gitlab.com:netology-group2/devops-netology.git
   b4000fe..1fc5a8b  main -> main
```

### Подготовка файла rebase.sh

С помощью команды git log нахожу хеш коммита prepare for merge and rebase и выполняю git checkout на него:</br>
```
tankist@course-project:~/devops-netology$ git log 1>gitlog.txt && cat gitlog.txt
commit 1fc5a8b9a13cf6f94b50922afda8f84ba13902c5
Author: avdevninsr2 <jockasr9771@gmail.com>
Date:   Sat Apr 4 01:56:43 2026 +0400
    Отправил изменения в ветку main
commit b4000fe5ba1fcd5181a1eb1d6b7d4b5eddef72d4
Author: avdevninsr2 <jockasr9771@gmail.com>
Date:   Sat Apr 4 01:31:32 2026 +0400
    prepare for merge and rebase
commit 683f84803d6bdde6f304e59c0d6a83589b10e0ef
Author: avdevninsr2 <jockasr9771@gmail.com>
Date:   Wed Apr 1 23:23:42 2026 +0400
    Yatzi
commit deac2e5f23836d0265d570fe6677af12b54b8daa
Author: avdevninsr2 <jockasr9771@gmail.com>
Date:   Wed Mar 25 01:14:02 2026 +0400
    Moved and deleted
commit 972e0cec542e93ce0037f3992d05860b00f4bee1
Author: avdevninsr2 <jockasr9771@gmail.com>
Date:   Wed Mar 25 01:03:07 2026 +0400
    Prepare to delete and move
commit f84fd84c770a7e1117f88894b951cdb6944bf480
Author: avdevninsr2 <jockasr9771@gmail.com>
Date:   Wed Mar 25 00:52:24 2026 +0400
    Add gitignore
commit 04fb1ec1c8e2058bdd01c7a641d39b435202a2c5
Author: avdevninsr2 <jockasr9771@gmail.com>
Date:   Tue Mar 24 22:52:40 2026 +0400
    First commit
commit 38ccfbc95fa38a05cc86fc05098520d3eef7ce8f
Author: avdevninsr2 <jockasr9771@gmail.com>
Date:   Mon Mar 23 19:37:25 2026 +0400
    Initial commit
```
Создал ветку git-rebase, основываясь на текущем коммите:</br>
```
tankist@course-project:~/devops-netology$ git checkout b4000fe5ba1fcd5181a1eb1d6b7d4b5eddef72d4
Note: switching to 'b4000fe5ba1fcd5181a1eb1d6b7d4b5eddef72d4'.
You are in 'detached HEAD' state. You can look around, make experimental
changes and commit them, and you can discard any commits you make in this
state without impacting any branches by switching back to a branch.
If you want to create a new branch to retain commits you create, you may
do so (now or later) by using -c with the switch command. Example:
  git switch -c <new-branch-name>
Or undo this operation with:
  git switch -
Turn off this advice by setting config variable advice.detachedHead to false
HEAD is now at b4000fe prepare for merge and rebase

tankist@course-project:~/devops-netology$ git switch -c git-rebase
Switched to a new branch 'git-rebase'
```
Изменил содержимое файла rebase.sh:</br>
```
tankist@course-project:~/devops-netology$ nano branching/rebase.sh

#!/bin/bash
# display command line options

count=1
for param in "$@"; do
    echo "Parameter: $param"
    count=$(( $count + 1 ))
done

echo "====="
```
Отправил эти изменения в ветку git-rebase с комментарием git-rebase 1:</br>
```
tankist@course-project:~/devops-netology$ git add branching/rebase.sh
tankist@course-project:~/devops-netology$ git commit -m 'git-rebase 1'
[git-rebase c31db87] git-rebase 1
 1 file changed, 6 insertions(+), 4 deletions(-)
tankist@course-project:~/devops-netology$ git push origin git-rebase
Username for 'https://github.com': avdevninsr2
Password for 'https://avdevninsr2@github.com':
Enumerating objects: 7, done.
Counting objects: 100% (7/7), done.
Compressing objects: 100% (4/4), done.
Writing objects: 100% (4/4), 449 bytes | 449.00 KiB/s, done.
Total 4 (delta 1), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
remote:
remote: Create a pull request for 'git-rebase' on GitHub by visiting:
remote:      https://github.com/avdevninsr2/devops-netology/pull/new/git-rebase
remote:
To https://github.com/avdevninsr2/devops-netology
 * [new branch]      git-rebase -> git-rebase
tankist@course-project:~/devops-netology$ git push gitlab git-rebase
Enumerating objects: 7, done.
Counting objects: 100% (7/7), done.
Compressing objects: 100% (4/4), done.
Writing objects: 100% (4/4), 449 bytes | 449.00 KiB/s, done.
Total 4 (delta 1), reused 0 (delta 0), pack-reused 0
remote:
remote: To create a merge request for git-rebase, visit:
remote:   https://gitlab.com/netology-group2/devops-netology/-/merge_requests/new?merge_request%5Bsource_branch%5D=git-rebase
remote:
To gitlab.com:netology-group2/devops-netology.git
 * [new branch]      git-rebase -> git-rebase
```
Сделал ещё один коммит git-rebase 2 с пушем, заменив echo "Parameter: $param" на echo "Next parameter: $param":</br>
```
tankist@course-project:~/devops-netology$ nano branching/rebase.sh

#!/bin/bash
# display command line options

count=1
for param in "$@"; do
    echo "Next parameter: $param"
    count=$(( $count + 1 ))
done

echo "====="

tankist@course-project:~/devops-netology$ git add branching/rebase.sh
tankist@course-project:~/devops-netology$ git commit -m 'git-rebase 2'
[git-rebase 02ad9e8] git-rebase 2
 1 file changed, 1 insertion(+), 1 deletion(-)
tankist@course-project:~/devops-netology$ git push origin git-rebase
Username for 'https://github.com': avdevninsr2
Password for 'https://avdevninsr2@github.com':
Enumerating objects: 7, done.
Counting objects: 100% (7/7), done.
Compressing objects: 100% (4/4), done.
Writing objects: 100% (4/4), 371 bytes | 371.00 KiB/s, done.
Total 4 (delta 2), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (2/2), completed with 2 local objects.
To https://github.com/avdevninsr2/devops-netology
   c31db87..02ad9e8  git-rebase -> git-rebase
tankist@course-project:~/devops-netology$ git push gitlab git-rebase
Enumerating objects: 7, done.
Counting objects: 100% (7/7), done.
Compressing objects: 100% (4/4), done.
Writing objects: 100% (4/4), 371 bytes | 371.00 KiB/s, done.
Total 4 (delta 2), reused 0 (delta 0), pack-reused 0
remote:
remote: To create a merge request for git-rebase, visit:
remote:   https://gitlab.com/netology-group2/devops-netology/-/merge_requests/new?merge_request%5Bsource_branch%5D=git-rebase
remote:
To gitlab.com:netology-group2/devops-netology.git
   c31db87..02ad9e8  git-rebase -> git-rebase
```

## Промежуточный итог

Схема коммитов после выполнения приведённых выше действий показана на рисунке 1.</br>

<img src="img/%D0%A1%D1%85%D0%B5%D0%BC%D0%B0%20%D0%BA%D0%BE%D0%BC%D0%BC%D0%B8%D1%82%D0%BE%D0%B2%20GitLab.PNG" alt="Рисунок 1" width="auto" height="auto"></br>
Рисунок 1. Схема коммитов.</br>

### Merge

Переключаюсь на ветку main. Сливаем ветку git-merge в main и отправляем изменения в репозиторий:</br>
```
tankist@course-project:~/devops-netology$ git checkout main
Switched to branch 'main'
Your branch is up to date with 'gitlab/main'.
tankist@course-project:~/devops-netology$ git merge git-merge
Merge made by the 'ort' strategy.
 branching/merge.sh | 9 +++++----
 1 file changed, 5 insertions(+), 4 deletions(-)
tankist@course-project:~/devops-netology$ git push origin
Username for 'https://github.com': avdevninsr2
Password for 'https://avdevninsr2@github.com':
Enumerating objects: 7, done.
Counting objects: 100% (7/7), done.
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 368 bytes | 368.00 KiB/s, done.
Total 3 (delta 1), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To https://github.com/avdevninsr2/devops-netology
   1fc5a8b..cdeed0e  main -> main
tankist@course-project:~/devops-netology$ git push gitlab
Enumerating objects: 7, done.
Counting objects: 100% (7/7), done.
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 368 bytes | 368.00 KiB/s, done.
Total 3 (delta 1), reused 0 (delta 0), pack-reused 0
To gitlab.com:netology-group2/devops-netology.git
   1fc5a8b..cdeed0e  main -> main
```
Схема коммитов после слияния представлена на рисунке 2.</br>

<img src="img/%D0%A1%D1%85%D0%B5%D0%BC%D0%B0%20%D0%BA%D0%BE%D0%BC%D0%BC%D0%B8%D1%82%D0%BE%D0%B2%20GitLab%20%D0%BF%D0%BE%D1%81%D0%BB%D0%B5%20%D1%81%D0%BB%D0%B8%D1%8F%D0%BD%D0%B8%D1%8F.PNG" alt="Рисунок 2" width="auto" height="auto"></br>
Рисунок 2. Схема коммитов после слияния.</br>

### Rebase

Выполнил rebase ветки git-rebase на main, создав конфликт:</br>
```
tankist@course-project:~/devops-netology$ git checkout git-rebase
Switched to branch 'git-rebase'
tankist@course-project:~/devops-netology$ git rebase main
Auto-merging branching/rebase.sh
CONFLICT (content): Merge conflict in branching/rebase.sh
error: could not apply c31db87... git-rebase 1
hint: Resolve all conflicts manually, mark them as resolved with
hint: "git add/rm <conflicted_files>", then run "git rebase --continue".
hint: You can instead skip this commit: run "git rebase --skip".
hint: To abort and get back to the state before "git rebase", run "git rebase --abort".
Could not apply c31db87... git-rebase 1
tankist@course-project:~/devops-netology$ git rebase -i main
fatal: It seems that there is already a rebase-merge directory, and
I wonder if you are in the middle of another rebase.  If that is the
case, please try
        git rebase (--continue | --abort | --skip)
If that is not the case, please
        rm -fr ".git/rebase-merge"
and run me again.  I am stopping in case you still have something
valuable there.
```
Смотрю содержимое файла rebase.sh и действительно, вижу метки, оставленные Git для решения конфликта:</br>
```
tankist@course-project:~/devops-netology$ cat branching/rebase.sh
#!/bin/bash
# display command line options

count=1
for param in "$@"; do
<<<<<<< HEAD
    echo "\$@ Parameter #$count = $param"
=======
    echo "Parameter: $param"
>>>>>>> c31db87 (git-rebase 1)
    count=$(( $count + 1 ))
done

echo "====="
```
Удаляю метки, выбираю вариант echo "$@ Parameter #$count = $param", сообщаю Git, что конфликт решён и продолжаю rebase и опять получаю конфликт:</br>
```
tankist@course-project:~/devops-netology$ nano branching/rebase.sh

#!/bin/bash
# display command line options

count=1
for param in "$@"; do
    echo \$@ Parameter #$count = $param"
    count=$(( $count + 1 ))
done

echo "====="

tankist@course-project:~/devops-netology$ git add branching/rebase.sh
tankist@course-project:~/devops-netology$ git rebase --continue

git-rebase 1

# Please enter the commit message for your changes. Lines starting
# with '#' will be ignored, and an empty message aborts the commit.
#
# interactive rebase in progress; onto cdeed0e
# Last command done (1 command done):
#    pick c31db87 git-rebase 1
# Next command to do (1 remaining command):
#    pick 02ad9e8 git-rebase 2
# You are currently rebasing branch 'git-rebase' on 'cdeed0e'.
#
# Changes to be committed:
#       modified:   branching/rebase.sh
#

[detached HEAD c2fbbdb] git-rebase 1
 1 file changed, 1 insertion(+), 1 deletion(-)
Auto-merging branching/rebase.sh
CONFLICT (content): Merge conflict in branching/rebase.sh
error: could not apply 02ad9e8... git-rebase 2
hint: Resolve all conflicts manually, mark them as resolved with
hint: "git add/rm <conflicted_files>", then run "git rebase --continue".
hint: You can instead skip this commit: run "git rebase --skip".
hint: To abort and get back to the state before "git rebase", run "git rebase --abort".
Could not apply 02ad9e8... git-rebase 2
```
Редактирую файл rebase.sh, оставляю строчку echo "Next parameter: $param":</br>
```
tankist@course-project:~/devops-netology$ nano branching/rebase.sh

#!/bin/bash
# display command line options

count=1
for param in "$@"; do
    echo "Next parameter: $param"
    count=$(( $count + 1 ))
done

echo "====="
```
Снова сообщаю Git о том, что конфликт разрешён и продолжаю rebase:</br>
```
tankist@course-project:~/devops-netology$ git add branching/rebase.sh
tankist@course-project:~/devops-netology$ git rebase --continue

git-rebase 2

# Please enter the commit message for your changes. Lines starting
# with '#' will be ignored, and an empty message aborts the commit.
#
# interactive rebase in progress; onto cdeed0e
# Last commands done (2 commands done):
#    pick c31db87 git-rebase 1
#    pick 02ad9e8 git-rebase 2
# No commands remaining.
# You are currently rebasing branch 'git-rebase' on 'cdeed0e'.
#
# Changes to be committed:
#       modified:   branching/rebase.sh
#

[detached HEAD 7bcfbbe] git-rebase 2
 1 file changed, 1 insertion(+), 1 deletion(-)
Successfully rebased and updated refs/heads/git-rebase.
```
Пытаюсь выполнить пуш и вижу, что команда завершается с ошибкой:</br>
```
tankist@course-project:~/devops-netology$ git push -u origin git-rebase
Username for 'https://github.com': avdevninsr2
Password for 'https://avdevninsr2@github.com':
To https://github.com/avdevninsr2/devops-netology
 ! [rejected]        git-rebase -> git-rebase (non-fast-forward)
error: failed to push some refs to 'https://github.com/avdevninsr2/devops-netology'
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart. Integrate the remote changes (e.g.
hint: 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```
Это происходит потому, что я пытаюсь перезаписать историю.</br>
Пытаюсь выполнить пуш с флагом force и это удается сделать:</br>
```
tankist@course-project:~/devops-netology$ git push -u origin git-rebase -f
Username for 'https://github.com': avdevninsr2
Password for 'https://avdevninsr2@github.com':
Enumerating objects: 11, done.
Counting objects: 100% (11/11), done.
Compressing objects: 100% (8/8), done.
Writing objects: 100% (8/8), 723 bytes | 361.00 KiB/s, done.
Total 8 (delta 4), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (4/4), completed with 2 local objects.
To https://github.com/avdevninsr2/devops-netology
 + 02ad9e8...7bcfbbe git-rebase -> git-rebase (forced update)
Branch 'git-rebase' set up to track remote branch 'git-rebase' from 'origin'.
tankist@course-project:~/devops-netology$ git push -u gitlab git-rebase -f
Enumerating objects: 11, done.
Counting objects: 100% (11/11), done.
Compressing objects: 100% (8/8), done.
Writing objects: 100% (8/8), 723 bytes | 361.00 KiB/s, done.
Total 8 (delta 4), reused 0 (delta 0), pack-reused 0
remote:
remote: To create a merge request for git-rebase, visit:
remote:   https://gitlab.com/netology-group2/devops-netology/-/merge_requests/new?merge_request%5Bsource_branch%5D=git-rebase
remote:
To gitlab.com:netology-group2/devops-netology.git
 + 02ad9e8...7bcfbbe git-rebase -> git-rebase (forced update)
Branch 'git-rebase' set up to track remote branch 'git-rebase' from 'gitlab'.
```
Смержу ветку git-rebase в main простой перемоткой:</br>
```
tankist@course-project:~/devops-netology$ git checkout main
Switched to branch 'main'
Your branch is up to date with 'gitlab/main'.
tankist@course-project:~/devops-netology$ git merge git-rebase
Updating cdeed0e..7bcfbbe
Fast-forward
 branching/rebase.sh | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```
Итоговая схема коммитов представлена на рисунке 3.</br>

<img src="img/%D0%A1%D1%85%D0%B5%D0%BC%D0%B0%20%D0%BA%D0%BE%D0%BC%D0%BC%D0%B8%D1%82%D0%BE%D0%B2%20GitLab%20%D0%BF%D0%BE%D1%81%D0%BB%D0%B5%20%D1%80%D0%B5%D1%88%D0%B5%D0%BD%D0%B8%D1%8F%20%D0%BA%D0%BE%D0%BD%D1%84%D0%BB%D0%B8%D0%BA%D1%82%D0%B0.PNG" alt="Рисунок 3" width="auto" height="auto"></br>
Рисунок 3. Схема коммитов после решения конфликта.</br>
[Схема коммитов в GitHub](https://github.com/avdevninsr2/devops-netology/network).</br>
[Схема коммитов в GitLab](https://gitlab.com/netology-group2/devops-netology/-/network/main?ref_type=heads).</br>