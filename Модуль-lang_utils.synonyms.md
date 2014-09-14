# Модуль lang_utils.synonyms
Подмодуль модуля [lang_utils](https://github.com/Skird/hatbot/wiki/%D0%9C%D0%BE%D0%B4%D1%83%D0%BB%D1%8C-lang_utils). Содержит функцию для получения синонимов слова.

Для работы модуля пока нужен файл [synonyms.txt](https://yadi.sk/i/-AGkFkfRbTj8c), лежащий в директории модуля

`get_words_with_synonyms()` возвращает `iterable` со всеми словами, у которых имеется хотя бы один синоним.

    >>> len(get_words_with_synonyms())
    13708

`get_synonyms(word)` принимает слово, стоящее в начальной форме, и возвращает `list` его синонимов или пустой список, если таковых не нашлось

```
>>> import synonyms
>>> synonyms.get_synonyms('богомолье')
['богослужение', 'священнодействие']
>>> synonyms.get_synonyms('адский')
['невыносимый', 'каторжный', 'дьявольский', 'сатанинский', 'анафемский', 'инфернальный']
>>> synonyms.get_synonyms('рыба')
[]
```