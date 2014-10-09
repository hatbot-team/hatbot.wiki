Модуль `explanations` содержит класс `Explanation`, идентифицирующий объяснение, и подмодуль [sources](https://github.com/Skird/hatbot/wiki/%D0%9C%D0%BE%D0%B4%D1%83%D0%BB%D1%8C-explanations.sources), содержащий источники объяснений.

Также имеется класс `ExplanationRate` ответвенный за рейтинг конкретого объяснения. Этот рейтинг возвращается с помощью метода `rate()` класса `Explanation`
Рейтинг формируется непосредтвенно внутри представителя `ExplanationSource`
Пока что рейтинг объяснения содержит в себе 3 поля: априорный рейтинг объяснения, классовый рейтинг объяснения, и статистический рейтинг объяснения. Общий рейтинг складывается из суммы этих трёх полей

Экземпляры класса `Explanation` содержат имя источника объяснения `source_name` и ключ `key`, позволяющий восстановить текст объяснения. Текст получается вызовом встроенной функции `str`, поэтому экземпляр класса можно, например, выводить функцией `print`, как есть.

Планируется, что именно экземпляры этого класса мы будем класть в базу данных, как идентификатор объяснения.

Основные возможности при работе с `Explanation` &mdash; это получение текста объяснения...

```python3
    >>> e = source_for_name('CollocationsSource').explain('суд')[0]
    >>> e.text()
    'конституционный *пропуск*'
    >>> str(e)
    'конституционный *пропуск*'
    >>> e
    Explanation(source="CollocationsSource", key=(29, 1))
```

... и JSON-сериализация и десериализация. Для кодирования в JSON можно и нужно использовать модуль [utils.json_hooks](https://github.com/Skird/hatbot/wiki/%D0%9C%D0%BE%D0%B4%D1%83%D0%BB%D1%8C-utils.json_hooks). Обратите внимание, что JSON-представление не включает в себя текст объяснения!
```python3
    >>> from utils import json_hooks as json
    >>> e = source_for_name('SynonymSource').explain('пробст')[0]
    >>> e_dumped = json.dumps(e, sort_keys=True, indent='  ')
    >>> print(e_dumped)
    {
      "py/Explanation": {
        "key": 9731,
        "source": "SynonymSource"
      }
    }
    >>> json.loads(e_dumped)
    Explanation(source="SynonymSource", key=9731)
    >>> e2 = source_for_name('PhraseologicalSource').explain('час')[0]
    >>> pair_dumped = json.dumps([e, e2], sort_keys=True, indent='  ')
    >>> print(pair_dumped)
    [
      {
        "py/Explanation": {
          "key": 9731,
          "source": "SynonymSource"
        }
      },
      {
        "py/Explanation": {
          "key": {
            "py/tuple": [
              40,
              1
            ]
          },
          "source": "PhraseologicalSource"
        }
      }
    ]
    >>> print(json.loads(pair_dumped))
    [Explanation(source="SynonymSource", key=9731), Explanation(source="PhraseologicalSource", key=(40, 1))]
```

Кроме прочего, экземпляры можно хешировать и сравнивать на равенство (при условии, что это можно делать с ключом `key`, который получается от источника), а значит, и использовать в качестве ключа в словаре, что удобно.