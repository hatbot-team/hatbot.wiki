Модуль [lang_utils](https://github.com/Skird/hatbot/wiki/%D0%9C%D0%BE%D0%B4%D1%83%D0%BB%D1%8C-lang_utils)`.morphology` предоставляет интерфейс для работы со словоформами и частями речи.

Фактически модуль является обёрткой к мощному стороннему модулю [pymorphy2](https://pymorphy2.readthedocs.org/en/latest/index.html), для использования необходимо его установить. Это легко сделать с помощью пакетного менеджера `pip` (`pip3`).

Морфологический анализатор --- это класс, который занимает ощутимо много памяти, поэтому создаётся singleton, которым можно пользоваться извне:
`morphology.morph`.

*Обработка слова также занимает ощутимо много времени, поэтому если кроме части речи от слова понадобится ещё и начальная форма, возможно, лучше воспользоваться get_initial_form с соответствующим фильтром.*

`get_initial_forms(form, parts_filter=None)` 
принимает строку с русским словом, возвращает `list` всех вариантов приведения его в начальную форму строчными буквами в порядке убывания уверенности.

Опциональный параметр `parts_filter` позволяет получить начальные формы только некоторых частей речи.
Это может быть строка, [обозначающая](https://pymorphy2.readthedocs.org/en/latest/user/grammemes.html) одну из частей речи, или контейнер таких строк.

    >>> from lang_utils.morphology import get_initial_forms
    >>> get_initial_forms('Дядя')
    ['дядя']
    >>> get_initial_forms('самых')
    ['самый']
    >>> get_initial_forms('честных')
    ['честной', 'честный']
    >>> get_initial_forms('правил')
    ['правило', 'править']
    >>> get_initial_forms('правил', 'NOUN')
    ['правило']
    >>> get_initial_forms('правил', {'VERB'})
    ['править']

`get_parts_of_speech(word)` 
возвращает список строк, в котором перечислены все части речи, которым может принадлежать данное слово, в [обозначениях pymorphy2](https://pymorphy2.readthedocs.org/en/latest/user/grammemes.html), в порядке убывания уверенности.

    >>> get_parts_of_speech('рогалик')
    ['NOUN']
    >>> get_parts_of_speech('постовой')
    ['ADJF', 'NOUN']
    >>> 'NOUN' in get_parts_of_speech('правил')
    True