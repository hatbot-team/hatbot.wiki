Модуль [explanations](https://github.com/Skird/hatbot/wiki/%D0%9C%D0%BE%D0%B4%D1%83%D0%BB%D1%8C-explanations-%D0%B8-%D0%BA%D0%BB%D0%B0%D1%81%D1%81-Explanation)`.sources` содержит базовые классы, описывающие источники объяснений, и их реализации.

Доступные (добавленные в [реестр](https://github.com/Skird/hatbot/wiki/%D0%9C%D0%BE%D0%B4%D1%83%D0%BB%D1%8C-explanations.sources_registry)) на текущий момент источники:

* Источник коллокаций [CollocationsSource](https://github.com/Skird/hatbot/wiki/%D0%9A%D0%BB%D0%B0%D1%81%D1%81-explanations.sources.CollocationsSource)
* Источник фразеологизмов [PhraseologicalSource](https://github.com/Skird/hatbot/wiki/%D0%9A%D0%BB%D0%B0%D1%81%D1%81-explanations.sources.PhraseologicalSource)
* Источник антонимов [AntonymSource](https://github.com/Skird/hatbot/wiki/%D0%9A%D0%BB%D0%B0%D1%81%D1%81-explanations.sources.AntonymSource)
* Источник синонимов [SynonymSource](https://github.com/Skird/hatbot/wiki/%D0%9A%D0%BB%D0%B0%D1%81%D1%81-explanations.sources.SynonymSource)

### Интерфейс источника объяснений

#### `class ExplanationSource`

Базовый класс для всех источников объяснений. Чтобы создать новый источник, нужно отнаследоваться от этого класса и переопределить методы класса `explainable_words`, `keys_for_word`, `word_for_key`, `text_for_key` и, возможно, `produces_key`.  Чтобы источник использовался экспланатором, его экземпляр нужно зарегистрировать вызовом [sources_registry.register_source()](https://github.com/Skird/hatbot/wiki/%D0%9C%D0%BE%D0%B4%D1%83%D0%BB%D1%8C-explanations.sources_registry).

`ExplanationSource.__init__(self, name)` инициализирует источник с именем `name`.

`ExplanationSource.explain(self, word)` возвращает список правильно инициализированных объектов типа [Explanation](https://github.com/Skird/hatbot/wiki/%D0%9C%D0%BE%D0%B4%D1%83%D0%BB%D1%8C-explanations-%D0%B8-%D0%BA%D0%BB%D0%B0%D1%81%D1%81-Explanation).

`ExplanationSource.explainable_words(self, word)` должен возвращать `iterable` слов, к которым этот источник имеет объяснения. Не будучи переопределённым, этот метод бросает `NotImplementedError`.

`ExplanationSource.keys_for_word(self, word)` должен возвращать список объектов-ключей, по каждому из которых можно восстановить текст некоторого объяснения. Не будучи переопределённым, этот метод бросает `NotImplementedError`.

`ExplanationSource.text_for_key(self, key)` должен по ключу из списка, который когда-то (возможно, не в этот запуск программы) вернула функция `keys_for_word`, вернуть строку, которая и будет объяснением, предназначенным пользователю. Не будучи переопределённым, этот метод бросает `NotImplementedError`.

`ExplanationSource.word_for_key(self, key)` должен по ключу из списка, который когда-то (возможно, не в этот запуск программы) вернула функция `keys_for_word`, вернуть слово, которое объясняется с этим ключом. Не будучи переопределённым, этот метод бросает `NotImplementedError`.

`ExplanationSource.produces_key(self, key)` возвращает, может ли функция `keys_for_word()` вернуть данный ключ. Не будучи переопределённым, этот метод проверяет, что `text_for_key()` не бросает exception.

`ExplanationSource.rate_for_key(self, key)` возвращает рейтинг объяснения с ключом key, в виде объекта класса [`ExplanationRate`](https://github.com/Skird/hatbot/wiki/%D0%9A%D0%BB%D0%B0%D1%81%D1%81-ExplanationRate). Не будучи переопределённым, возвращает дефолтное значение рейтинга: `ExplanationRate()`

#### `class GapExplanationSource(ExplanationSource)`

Предназначен для источников объяснений вида 'spam \*пропуск\* eggs'. Переопределяет метод `ExplanationSource.text_for_key` как 

```python3
def text_for_key(self, key):
    return cls.before_gap(key) + cls.gap_placeholder() + cls.after_gap(key)
```

Таким образом, для использования надо перегрузить методы `before_gap()` и `after_gap()`. `gap_placeholder()` по умолчанию возвращает ' \*пропуск\* ', и это, видимо, та функция, через которую предполагается возможность настраивать этот самый placeholder. Поэтому переопределять её в наследниках скорее не рекомендуется.