Сервер должен быть доступен по постоянному адресу ~~ул. Первомайская, д. 32, корп. 2, комната 405~~ `hatbot.me`.

*Во всех запросах, отправляющих JSON (фактически все POST) необходим header `Content-Type: application/json`*.

- GET-запрос к `/api/random_word` получает случайное слово.
- GET-запрос к `/api/explain_plain?word=some` возвращает текст объяснения к слову some, как есть. Видимо, скоро мы удалим этот метод в пользу двух следующих.
- GET-запрос к `/api/explain?word=some` возвращает [JSON-объект](http://json.org) (попросту словарь), смотри формат в [описании схем](https://github.com/hatbot-team/hatbot/blob/json-schemas/server/schemas.py) или в примере.
- GET-запрос к `/api/explain_list?word=some` возвращает список всех объяснений слова some в виде json-списка объёктов из предыдущего пункта
- POST-запрос к `/api/score` отправляет один отчёт о попытке объяснения, смотри пример. [Схема тела запроса](https://github.com/hatbot-team/hatbot/blob/json-schemas/server/schemas.py).
- POST-запрос к `/api/chat_log` отправляет лог чата, предположительная версия формата всё в том же файле со схемами.

```python3
>>> import requests
>>> import json
>>> host = 'http://127.0.0.1:8080' # , если сервер локальный. если мы прям в продукшн, 'http://hatbot.me'
>>> r = requests.get(host + '/api/random_word')
>>> r
<Response [200]>
>>> r.text
'рыба'
>>> word = r.text
>>> r = requests.get(host + '/api/explain?word={}'.format(word))
>>> r
<Response [200]>
>>> j = json.loads(r.text)
>>> j  # обещается соответствие explanation_schema
{'word': 'рыба', 'id': 'SG8JAsNFZ_wt-zdye1NMDadXVU65wHg72ytW9g==', 'text': 'Животное, дышащее жабрами', 'asset': 'Crosswords'}
>>> # составляем отчет по score_feedback_schema
>>> report = {'expl_id': j['id'], 'verdict': 'EXACT', 'client_app': 'test'}  
>>> r = requests.post(host + '/api/score', data=json.dumps(report), headers={'Content-Type': 'application/json'})
>>> r
<Response [200]>  # готово, мы великолепны
```