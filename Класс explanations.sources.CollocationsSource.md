Класс [explanations.sources](https://github.com/Skird/hatbot/wiki/%D0%9C%D0%BE%D0%B4%D1%83%D0%BB%D1%8C-explanations.sources)`.CollocationsSource` предоставляет интерфейс для работы с объяснениями, сгенерированными при помощи сборника коллокаций.

Для работы класса нужен файл [collocations.txt](https://yadi.sk/i/kucZ1jKbbU6R2), расположенный в папке с модулем `explanations.sources.collocations`.

Класс реализует интерфейс `ExplanationSource`. Ключом сейчас является всё объяснение. Планируется оптимизация, как в `PhraseologicalSource`.

Пример использования:

```python3
        >>> from explanations.sources import CollocationsSource
        >>> list(map(str, CollocationsSource.explain('учёт')))
        ['миграционный *пропуск*']
        >>> list(map(str, CollocationsSource.explain('язык')))
        ['русский *пропуск*']
```