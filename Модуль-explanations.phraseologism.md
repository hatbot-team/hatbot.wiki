Модуль [explanations](https://github.com/Skird/hatbot/wiki/%D0%9C%D0%BE%D0%B4%D1%83%D0%BB%D1%8C-explanations)`.phraseologism` предоставляет интерфейс для работы с объяснениями, сгенерированными при помощи набора фразеологизмов русского языка.

Для работы модуля нужен файл [phraseologism.txt](https://yadi.sk/i/n-Gu6W7ZbV6rY), расположенный в папке с модулем.

Метод `explain_collocation(word)` - выдаёт возможные объяснения слова при помощи фразеологизмов.
Слово должно быть существительным и находиться в начальной форме.

Пример использования:

```
>>> from explanations import phraseologism
>>> phraseologism.explain_phraseologism('напряжение')
['Заполни пропуск и поставь слово в начальную форму: Держать в *пропуск* ']
>>> phraseologism.explain_phraseologism('голод')
['Заполни пропуск и поставь слово в начальную форму: *пропуск* не тетка ']
>>> phraseologism.explain_phraseologism('банк')
['Заполни пропуск и поставь слово в начальную форму: Сорвать *пропуск* ']
```

Также имеются методы  `get_all_explanations()` - возвращающий полный dict из слова в список его объяснений и `get_all_explainable_words()` - возвращающий set всех объяснимых с помощью фразеологизмов слов.