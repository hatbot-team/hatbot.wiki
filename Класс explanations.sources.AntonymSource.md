Класс [explanations.sources](https://github.com/Skird/hatbot/wiki/%D0%9C%D0%BE%D0%B4%D1%83%D0%BB%D1%8C-explanations.sources)`.AntonymSource` обеспечивает возможность получения списка антонимов для данного слова и объяснения на их основе.

Для работы модуля необходимо наличие файла [antonyms.txt](https://www.dropbox.com/s/zinfqljabmkcg9o/antonyms.txt) в директории `explanations/sources/antonyms`. 

Класс реализует интерфейс `ExplanationSource`. Ключом объяснения является просто номер строки в словаре антонимов.

```python3
        >>> from explanations import sources_registry
        >>> s = sources_registry.source_for_name('AntonymSource')
        >>> list(map(str, s.explain('свет')))
        ['антоним к словам тьма, мрак, темнота, тень']
        >>> list(map(str, s.explain('альтруист')))
        ['антоним к слову эгоист']
        >>> list(map(str, s.explain('диван')))
        []
```

Для возможных нужд, напрямую не связанных с объяснениями, реализован метод `get_antonyms(word)`, он принимает слово в его начальной форме и возвращает список его антонимов (если слова в словаре не нашлось, вернется `[]`).

```python3
>>> from explanations.sources import AntonymSource
>>> AntonymSource.get_antonyms('свет')
['тьма', 'мрак', 'темнота', 'тень']
>>> AntonymSource.get_antonyms('бумага')
[]
```