Класс [explanations.sources](https://github.com/Skird/hatbot/wiki/%D0%9C%D0%BE%D0%B4%D1%83%D0%BB%D1%8C-explanations.sources)`.Antonym` обеспечивает возможность получения списка антонимов для данного слова и объяснения на их основе.

Для работы модуля необходимо наличие файла [antonyms.txt](https://www.dropbox.com/s/xv3fxunlfdome3f/antonyms.txt?dl=0) в директории `explanations/sources/antonyms`. 

Класс реализует интерфейс `ExplanationSource`. Ключом объяснения является просто номер строки в словаре антонимов.

```python3
        >>> from explanations.sources import AntonymSource
        >>> AntonymSource.explain('свет')
        [антоним к словам тьма, мрак, темнота, тень]
        >>> AntonymSource.explain('альтруист')
        [антоним к слову эгоист]
        >>> AntonymSource.explain('диван')
        []
```

Для возможных нужд, напрямую не связанных с объяснениями, реализован метод `get_antonyms(word)`, он принимает слово в его начальной форме и возвращает список его антонимов (если слова в словаре не нашлось, вернется `[]`).

```
>>> import antonyms
>>> antonyms.get_antonyms('свет')
['тьма', 'мрак', 'темнота', 'тень']
>>> antonyms.get_antonyms('бумага')
[]
```