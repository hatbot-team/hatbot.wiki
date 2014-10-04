## Hadoop

На наш сервер hadoop еще не установлен.
Проще всего это запускать через утилиту hadoop. Ей нужно передать файл на java, где описано как работает map и reduce.

## Hadoop streaming

Hadoop streaming - файл на java. Он занимается перенаправлением функций map и reduce, через пайпы в произвольные запускаемые файлы.
Для использования нужно написать 2 файла, работающие с stdin и stdout
map: получает строчки исходного файла, на выходе выдает строчки вида key\tvalue\n. (ключ tab значение)
reduce: получает строчки вида key\tvalue\n (ключ tab значение), выдает строчки такого же формата.

Пример на питоне водсчета количества различных слов в тексте.
map.py:

```python
#!/bin/python3

import sys
for x in sys.stdin.readlines():
    for i in x.split():
        q = ''
        for c in i:
            if str.isalpha(c):
                q = q + c
        if q != '':
            print(str.lower(q) + '\t' + str(1))
```

reduce.py:
```python
#!/bin/python3

import sys

prev = ''
cnt = 0
for x in sys.stdin.readlines():
    q, w = x.split('\t')[0], int(x.split('\t')[1])
    if (prev == q):
        cnt += 1
    else:
        if (cnt > 0):
            print(prev + '\t' + str(cnt))
        prev = q
        cnt = w
if (cnt > 0):
    print(prev + '\t' + str(cnt))
```

Пример запуска:

```bash
#!/bin/bash

rm -rf ./output
hadoop jar /usr/lib/hadoop/share/hadoop/tools/lib/hadoop-streaming-2.5.0.jar -input ./input \
 -output ./output \
 -mapper /home/ryadom/qwe/map.py \
 -reducer /home/ryadom/qwe/reduce.py
```


Для такого запуска должна быть папка input, в которой хранятся исходные данные в нескольких файлах (их может быть много, названия любые). Вывод будет в папке output. Там будет несколько файлов вида "part-00??". В них будет вывод ответа. И файл _SUCCESS будет означать, что ошибок не было.

Вот еще исходник, который открывал part-00000, сортировал слова по частоте встречаемости и выводил их

print.py:
```python
#!/bin/python3

fin = open('./output/part-00000')
a = []
for x in fin.readlines():
    a.append((int(x.split('\t')[1]), x.split('\t')[0]))

a.sort(reverse = True)
for i in range(100):
    print(a[i])
```


Все очень просто.