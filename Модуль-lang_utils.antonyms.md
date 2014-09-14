Подмодуль модуля [lang_utils](https://github.com/Skird/hatbot/wiki/%D0%9C%D0%BE%D0%B4%D1%83%D0%BB%D1%8C-lang_utils). Обеспечивает возможность получения списка антонимов для данного слова.

Для работы модуля необходимо наличие файла [antonyms.txt](https://www.dropbox.com/s/xv3fxunlfdome3f/antonyms.txt?dl=0) в его директории. 

`get_words_with_antonyms()` возвращает `iterable` со всеми словами, у которых имеется хотя бы один синоним.

```
>>> import antonyms
>>> len(get_words_with_antonyms())
457
```

`get_antonyms(word)` принимает слово в его начальной форме и возвращает список его антонимов (если слова в словаре не нашлось, вернется `[]`).

```
>>> import antonyms
>>> antonyms.get_antonyms('свет')
['тьма', 'мрак', 'темнота', 'тень']
>>> antonyms.get_antonyms('бумага')
[]
```