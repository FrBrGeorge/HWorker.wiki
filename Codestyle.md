# Дисциплины
ВНИМАНИЕ! Не увлекаться! Полиси нужно только для удобства работы, и больше ни для чего.
## Оформление исходного текста
- Стиль
- Документирование
- Аннотации
## Настройка pycharm для работы с blackd
Заходим на [офф вики](https://black.readthedocs.io/en/stable/integrations/editors.html#as-local-server) и делаем всё по инструкции (#as-local-server), у меня завелось с первой попытки.

После установки применяем ровно один конфиг(он же должен приехать в pyroject.toml):
* Длину строки ставим в 120 символов(88 это как то сильно больно)

## Ведение разработки
- Тестирование [[Tests]]
- Документирование [[API]]
- Зависимости в `Pipfile`
  - Эксплуатационные — `[packages]`
  - Сборочные (включая pylint и pytest — `[dev-packages]`
  - Инструментальные (типа PyCharm) — нигде
  - Должно работать в `Pipenv`
## Коммиты и pull request-ы
- [Центральный репозиторий](https://github.com/FrBrGeorge/HWorker) READ-only для всех, кроме [@FrBrGeorge](https://github.com/FrBrGeorge)
- Все изменения оформляются в виде pull request
- Коммит-сообщения — как в [лекции](https://uneex.org/LecturesCMC/PythonDevelopment2023/02_PushPip)
