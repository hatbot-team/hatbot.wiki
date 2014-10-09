Сервер должен быть доступен по постоянному адресу ~~ул. Первомайская, д. 32, корп. 2, комната 405~~ `93.175.2.4:1752`.

GET-запрос к [/random_word](http://93.175.2.4:1752/random_word) получает случайное слово.

GET-запрос к [/explain_plain?word=some](http://93.175.2.4:1752/explain_plain?word=some) возвращает объяснение к слову some.

GET-запрос к [/explain?word=some](http://93.175.2.4:1752/explain?word=some) возвращает [JSON-объект](http://json.org) (попросту словарь), смотри формат в [исходнике](https://github.com/Skird/hatbot/blob/master/server/ExplanationServer.py) или в примере.

POST-запрос к `/statistics/update` отправляет один отчёт о попытке объяснения, смотри пример. В случае ошибки в данных тела запроса вернёт 400 с телом, кратко описывающим проблему.

```python3
>>> import requests
>>> import json
>>> host = 'http://93.175.2.4:1752' # или 'http://127.0.0.1:8080', если сервер локальный
>>> r = requests.get(host + '/random_word')
>>> r
<Response [200]>
>>> r.text
'альфа'
>>> word = r.text
>>> r = requests.get(host + '/explain?word={}'.format(word))
>>> r
<Response [200]>
>>> e = json.loads(r.text)
>>> e
{'id': {'py/Explanation': {'source': 'PhraseologicalSource',
'key': {'py/tuple': [7, 0]}}}, 'text': '*пропуск* и омега'}
>>> e['text']
'*пропуск* и омега'
>>> report = dict()
>>> report['result'] = 'SUCCESS'
>>> report['id'] = e['id']
>>> r = requests.post(host + '/statistics/update', data=json.dumps(report))
>>> r
<Response [415]> # так задумано
>>> r = requests.post(host + '/statistics/update', data=json.dumps(report), headers={'Content-Type': 'application/json'})
>>> r
<Response [200]> # успех, мы сообщили, что успешно объяснили объяснением '*пропуск* и омега'
```

Здесь специально использован стандартный модуль [json](https://docs.python.org/3.3/library/json.html), а не [utils.json_hooks](https://github.com/Skird/hatbot/wiki/%D0%9C%D0%BE%D0%B4%D1%83%D0%BB%D1%8C-utils.json_hooks), чтобы продемонстрировать, на что будет похож результат, скажем, на Java.