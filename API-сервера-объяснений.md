Сервер должен быть доступен по постоянному адресу ~~ул. Первомайская, д. 32, корп. 2, комната 405~~ `93.175.2.4:1752`.

запрос к [/random_word](http://93.175.2.4:1752/random_word) получает случайное слово.

запрос к [/explain_plain?word=some](http://93.175.2.4:1752/explain_plain?word=some) возвращает объяснение к слову some.

запрос к [/explain?word=some](http://93.175.2.4:1752/explain?word=some) возвращает JSON-объект (попросту словарь), смотри формат в [исходнике](https://github.com/Skird/hatbot/blob/master/server/ExplanationServer.py).