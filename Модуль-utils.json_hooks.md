### Модуль `utils.json_hooks` 
представляет собой обёртку стандартного модуля [json](https://docs.python.org/3.3/library/json.html), позволяющую обратимую сериализацию наиболее интересных классов, которым нет аналогов в чистом JSON, в том числе [Explanation](https://github.com/Skird/hatbot/wiki/%D0%9C%D0%BE%D0%B4%D1%83%D0%BB%D1%8C-explanations-%D0%B8-%D0%BA%D0%BB%D0%B0%D1%81%D1%81-Explanation) и [collections.namedtuple](https://docs.python.org/3.3/library/collections.html). Получается некоторый компромисс между стандартным [json](https://docs.python.org/3.3/library/json.html) и сторонним [jsonpickle](http://jsonpickle.github.io/). Основная часть основана на [некоторой статье](http://robotfantastic.org/serializing-python-data-to-json-some-edge-cases.html).

Использовать легко и приятно, спецификация методов `dump`, `dumps`, `load`, `loads` совпадает со спецификацией соответствующих стандартных методов по модулю того, что в `load`/`loads` нельзя передавать `object_hook`.

```python3
>>> from utils import json_hooks as json
>>> json.dumps((2, 4, 5))
'{"py/tuple": [2, 4, 5]}'
>>> json.loads(json.dumps((2, 4, 5)))
(2, 4, 5)
>>> json.dumps({(3, 14): {15: 92}})
'{"py/dict": [[{"py/tuple": [3, 14]}, {"py/dict": [[15, 92]]}]]}'
>>> json.dumps({(3, 14): {'15': 92}})
'{"py/dict": [[{"py/tuple": [3, 14]}, {"15": 92}]]}'
>>> json.loads(json.dumps({(3, 14): {'15': 92}}))
{(3, 14): {'15': 92}}
```

### Поддерживаемые классы:
- всё, что есть в обычном JSON: list, int, str, None, dict(str->*)
- произвольный dict
- tuple
- namedtuple
- Explanation