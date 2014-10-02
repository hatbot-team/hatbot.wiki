Модуль `explanations` содержит класс `Explanation`, идентифицирующий объяснение, и подмодуль [sources](https://github.com/Skird/hatbot/wiki/%D0%9C%D0%BE%D0%B4%D1%83%D0%BB%D1%8C-explanations.sources), содержащий источники объяснений.

Экземпляры класса `Explanation` содержат имя источника объяснения `source_name` и ключ `key`, позволяющий восстановить текст объяснения. Текст получается вызовом встроенной функции `str`, поэтому экземпляр класса можно, например, выводить функцией `print`, как есть.

Планируется, что именно экземпляры этого класса мы будем класть в базу данных, как идентификатор объяснения.

Основные возможности при работе с `Explanation` &mdash; это получение текста объяснения...

```python3
    >>> from explanations import Explanation
    >>> e = sources_registry.source_for_name('CollocationsSource').explain('суд')[0]
    >>> e.text
    'конституционный *пропуск*'
    >>> str(e)
    'конституционный *пропуск*'
    >>> e
    Explanation(source="CollocationsSource", key=(25, 1))
```

... и JSON-сериализация и десериализация. Для кодирования в JSON у `Explanation` есть метод `Explanation.json_serializable(self)` и класс `Explanation.JsonEncoder`. Для использования при декодировании есть статический метод `Explanation.json_decode_hook(dct)`. Обратите внимание, что JSON-представление не включает в себя текст объяснения!
```python3
    >>> import json
    >>> e = sources_registry.source_for_name('SynonymSource').explain('пробст')[0]
    >>> e_dumped = json.dumps(e.json_serializable(), sort_keys=True, indent='\t')
    >>> print(e_dumped)
    {
       "__type__": "Explanation",
       "key": "\u043f\u0440\u043e\u0431\u0441\u0442",
       "source": "SynonymSource"
    }
    >>> json.loads(e_dumped, object_hook=Explanation.json_decode_hook)
    Explanation(source="SynonymSource", key=пробст)
    >>> e2 = sources_registry.source_for_name('PhraseologicalSource').explain('час')[0]
    >>> json.dumps([e, e2], sort_keys=True)
    Traceback (most recent call last):
    ...
    TypeError: Explanation(source="SynonymSource", key=пробст) is not JSON serializable
    >>> pair_dumped = json.dumps([e, e2], cls=Explanation.JsonEncoder, sort_keys=True, indent='\t')
    >>> print(pair_dumped)
    [
     {
      "__type__": "Explanation",
      "key": "\u043f\u0440\u043e\u0431\u0441\u0442",
      "source": "SynonymSource"
     },
     {
      "__type__": "Explanation",
      "key": [
       40,
       1
      ],
      "source": "PhraseologicalSource"
     }
    ]
    >>> print(json.loads(pair_dumped, object_hook=Explanation.json_decode_hook))
    [Explanation(source="SynonymSource", key=пробст), 
Explanation(source="PhraseologicalSource", key=[40, 1])]
```

Кроме прочего, экземпляры можно хешировать и сравнивать на равенство (при условии, что это можно делать с ключом `key`, который получается от источника), а значит, и использовать в качестве ключа в словаре, что удобно.