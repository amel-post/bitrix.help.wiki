Чтобы переместить репозиторий хотя бы на один уровень выше.

1. создаём новый каталог (добавив точку в начало его названия, чтобы не получить ошибки на следующем шаге):

`$ mkdir .docroot`

2. перемещаем в этот каталог всё содержимое текущего каталога:

`$ git mv * .docroot -k`

3. переименовываем каталог, убирая первый символ — точку — из его имени:

`$ git mv .docroot docroot`

4. проверяем, всё ли верно:

```
$ git status
# On branch master
# Changes to be committed:
#   (use "git reset HEAD <file>..." to unstage)
#
#   renamed:    dir/index.html -> docroot/dir/index.html
#   renamed:    index.html -> docroot/index.html
#
```
делаем git commit