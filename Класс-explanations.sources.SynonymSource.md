Класс [explanations.sources](https://github.com/Skird/hatbot/wiki/%D0%9C%D0%BE%D0%B4%D1%83%D0%BB%D1%8C-explanations.sources)`.SynonymSource` обеспечивает возможность получения списка антонимов для данного слова и объяснения на их основе.

Для работы модуля необходимо наличие файла [synonyms.txt](https://yadi.sk/i/-AGkFkfRbTj8c) в директории `explanations/sources/synonyms`. 

Класс реализует интерфейс `ExplanationSource`. Ключом объяснения является номер слова в словаре.

```python3
        >>> from explanations.sources import SynonymSource
        >>> list(map(str, SynonymSource.explain('богомолье')))
        ['синоним к словам богослужение, священнодействие']
        >>> list(map(str, SynonymSource.explain('адский')))
        []
```

`get_synonyms(word)` принимает слово, стоящее в начальной форме, и возвращает `list` его синонимов или пустой список, если таковых не нашлось

```python3
>>> from explanations.sources import SynonymSource
>>> SynonymSource.get_synonyms('богомолье')
['богослужение', 'священнодействие']
>>> SynonymSource.get_synonyms('адский')
['невыносимый', 'каторжный', 'дьявольский', 'сатанинский', 'анафемский', 'инфернальный']
>>> SynonymSource.get_synonyms('рыба')
[]
```