Модуль [lang_utils](https://github.com/Skird/hatbot/wiki/%D0%9C%D0%BE%D0%B4%D1%83%D0%BB%D1%8C-lang_utils)`.cognates` предоставляет интерфейс для проверки общего корня двух слов.

`are_cognates(a, b)` возвращает True или False в зависимости от того, однокоренные переданные слова, или нет.

Проверяется, являются ли слова формами друг друга с помощью модуля pymorphy2 и являются ли однокоренными с помощью словаря (версию словаря, которую нужно положить в папку модуля cognates можно [скачать](https://www.dropbox.com/s/mkzgtclsev33ze5/cognates.txt?dl=0), она является обработанной версией найденного словаря в doc).

```
>>> from lang_utils.cognates import are_cognates
>>> are_cognates('мама', 'рама')
False
>>> are_cognates('мама', 'маме')
True
>>> are_cognates('мама', 'маменька')
True
```
