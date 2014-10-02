Модуль [explanations](https://github.com/Skird/hatbot/wiki/%D0%9C%D0%BE%D0%B4%D1%83%D0%BB%D1%8C-explanations-%D0%B8-%D0%BA%D0%BB%D0%B0%D1%81%D1%81-Explanation)`.sources_registry` предназначен для учёта доступных [источников объяснений](https://github.com/Skird/hatbot/wiki/%D0%9C%D0%BE%D0%B4%D1%83%D0%BB%D1%8C-explanations.sources), и, что самое главное, сопоставления с обычными строками.

`explanations.sources_registry.register_source(source, name)` добавляет источник `source` и некоторое его кодовое имя `name` (например, `CollocationsSource`) в служебные словари. В случае коллизии бросает `KeyError`.

Для получения информации можно использовать методы `name_for_source(source)`, `source_for_name(name)`, `sources_registered()` и `names_registered()`.