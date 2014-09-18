Модуль `explanations` содержит класс `Explanation`, хранящий информацию об объяснении, и подмодуль `sources`, содержащий источники объяснений.

Экземпляры класса `Explanation` содержат ссылку на класс-источник объяснения `source_class` и ключ `key`, позволяющий восстановить текст объяснения. Текст получается вызовом встроенной функции `repr`, поэтому экземпляр класса можно, например, выводить функцией `print`, как есть:

```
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