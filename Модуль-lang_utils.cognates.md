Модуль [lang_utils](https://github.com/Skird/hatbot/wiki/%D0%9C%D0%BE%D0%B4%D1%83%D0%BB%D1%8C-lang_utils)`.cognates` предоставляет интерфейс для проверки общего корня двух слов.

`are_cognates(a, b)` возвращает True или False в зависимости от того, однокоренные переданные слова, или нет.

*Будучи заглушкой, сейчас эта функция всегда возвращает False!*

    >>> from lang_utils.cognates import are_cognates
    >>> are_cognates('мама', 'рама')
    False