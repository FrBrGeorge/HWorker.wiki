# Модульное описание
Предполагается двухуровневая схема:
- Подсистема с публичным [[API]]
  - модуль-backend

Подсистемы:
- [[config]] — чтение (возможно, запись) настроек для всех подсистем
- [[log]] — отладка и диагностика
- [[depot]] — хранение (чтение/запись) произвольных объектов (не `store`, чтобы не путать со `score` ☺)
  - [[depot.cache]] — определение валидности объектов-генератов
- [[deliver]] — доставка объектов
  - [deliver.git](https://github.com/FrBrGeorge/HWorker/wiki/deliver#delivergit)
  - [deliver.imap](https://github.com/FrBrGeorge/HWorker/wiki/deliver#deliverimap)
  - …
- [[check]] — тестирование
  - [check.runtime](https://github.com/FrBrGeorge/HWorker/wiki/check#checkruntime) — тесты, требующие создания специального окружения и запуска пользовательских программ
  - [check.validate](https://github.com/FrBrGeorge/HWorker/wiki/check#checkvalidate) — анализ контента решений
  - [check.plagiary](https://github.com/FrBrGeorge/HWorker/wiki/check#checkplagiary) — анализ копипасты
- [[score]] — оценка результатов тестирования
- [[publish]] — публикация результатов тестирования и оценивания
- [[control]] — управление
  - [control.cli](https://github.com/FrBrGeorge/HWorker/wiki/control#controlcli) — управление из командной строки

**TODO**