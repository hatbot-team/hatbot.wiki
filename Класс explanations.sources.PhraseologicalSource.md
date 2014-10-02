Класс [explanations.sources](https://github.com/Skird/hatbot/wiki/%D0%9C%D0%BE%D0%B4%D1%83%D0%BB%D1%8C-explanations.sources)`.PhraseologicalSource` предоставляет интерфейс для работы с объяснениями, сгенерированными при помощи набора фразеологизмов русского языка.

Для работы класса нужен файл [phraseologism.txt](https://yadi.sk/i/n-Gu6W7ZbV6rY), расположенный в папке с модулем `explanations.sources.phraseological`.

Класс реализует интерфейс `GapExplanationSource`. Ключом объяснения является пара (номер фразеологизма в словаре, номер объясняемого слова в списке токенов фразеологизма).

Пример использования:

```python3
        >>> from explanations.sources import PhraseologicalSource
        >>> list(map(str, PhraseologicalSource.explain('голод')))
        ['*пропуск* не тетка']
        >>> list(map(str, PhraseologicalSource.explain('полка')))
        ['класть зубы на *пропуск*', 'положить зубы на *пропуск*']
```