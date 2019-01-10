### Редирект раздела, если в url есть пробелы
```htaccess
redirectMatch 301 /catalog/bokserskie[\s]meshki/(.*)$ https://filippov-dynasty.ru/catalog/bokserskie+meshki/$1
```
