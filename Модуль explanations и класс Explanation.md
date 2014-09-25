Модуль `explanations` содержит класс `Explanation`, идентифицирующий объяснение, и подмодуль [sources](https://github.com/Skird/hatbot/wiki/%D0%9C%D0%BE%D0%B4%D1%83%D0%BB%D1%8C-explanations.sources), содержащий источники объяснений.

Экземпляры класса `Explanation` содержат ссылку на класс-источник объяснения `source_class` и ключ `key`, позволяющий восстановить текст объяснения. Текст получается вызовом встроенной функции `repr`, поэтому экземпляр класса можно, например, выводить функцией `print`, как есть.

Планируется, что именно экземпляры этого класса мы будем класть в базу данных, как идентификатор объяснения. Пока что можно считать, что с ними сможет работать стандартный модуль [pickle](https://docs.python.org/3.1/library/pickle.html).

```python3
>>> from explanations.sources import PhraseologicalSource
>>> PhraseologicalSource.explain('полка')
[Класть зубы на *пропуск* , Положить зубы на *пропуск* ]
>>> e = PhraseologicalSource.explain('полка')[0]
>>> e
Класть зубы на *пропуск* 
>>> repr(e)
'Класть зубы на *пропуск* '
>>> print(e)
Класть зубы на *пропуск* 
>>> type(e)
<class 'explanations.explanation.Explanation'>
>>> import sys
>>> sys.getsizeof(e)
56
>>> sys.getsizeof(repr(e))
124
```

`__init__(self, source_class, key)` &mdash; Конструктор, принимающий ссылку на класс-наследник [ExplanationSource](https://github.com/Skird/hatbot/wiki/%D0%9C%D0%BE%D0%B4%D1%83%D0%BB%D1%8C-explanations.sources) и ключ &mdash; идентификатор объяснения для этого источника объяснений.

Впрочем, не вполне видна необходимость вызывать конструктор явно, предполагается, что это будет делать исключительно метод `ExplanationSource.explain`.