Класс [explanations.sources](https://github.com/Skird/hatbot/wiki/%D0%9C%D0%BE%D0%B4%D1%83%D0%BB%D1%8C-explanations.sources)`.SynonymSource` обеспечивает возможность получения списка антонимов для данного слова и объяснения на их основе.

Для работы модуля необходимо наличие файла [synonyms.txt](https://yadi.sk/i/-AGkFkfRbTj8c) в директории `explanations/sources/synonyms`. 

Класс реализует интерфейс `ExplanationSource`. Ключом объяснения является номер слова в словаре.

```python3
        >>> s = sources_registry.source_for_name('SynonymSource')
        >>> list(map(str, s.explain('богомолье')))
        ['синоним к словам богослужение, священнодействие']
        >>> list(map(str, s.explain('адский')))
        []
```

Так как объяснение с помощью синонимов - это в некоторых случаях лишь выборка из общего числа доступных синонимов, то есть также метод `get_synonyms(word)`, который возвращает список всех доступных синонимов. Если синонимов нет, возврщается [].
```python3
        >>> from explanations.sources import SynonymSource
        >>> SynonymSource.get_synonyms('басня')
        ['сомнение', 'побасенка', 'миф', 'аллегория', 'анекдот', 'выдумка', 'посмешище', 'сказка']
        >>> SynonymSource.get_synonyms('путем')
        []
```