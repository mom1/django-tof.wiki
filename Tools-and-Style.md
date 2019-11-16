## Стиль кода

В разработке придерживаемся pep8 с длинной строки до 128 символов

## Инструменты

Для подсветки ошибок стиля используем [flake8](https://gitlab.com/pycqa/flake8) с плагинами:

- [darglint](https://github.com/terrencepreilly/darglint)
- [flake8-broken-line](https://github.com/sobolevn/flake8-broken-line)
- [flake8-bugbear](https://github.com/PyCQA/flake8-bugbear)
- [flake8-builtins](https://github.com/gforcada/flake8-builtins)
- [flake8-coding](https://github.com/tk0miya/flake8-coding)
- [flake8-commas](https://github.com/PyCQA/flake8-commas/)
- [flake8-comprehensions](https://github.com/adamchainz/flake8-comprehensions)
- [flake8-eradicate](https://github.com/sobolevn/flake8-eradicate)
- [flake8-isort](https://github.com/gforcada/flake8-isort)
- [flake8-quotes](https://github.com/zheller/flake8-quotes/)
- [pep8-naming](https://github.com/PyCQA/pep8-naming)

Для автоматического форматирования используем [yapf](https://github.com/google/yapf). (С дополнительными настройками в [Файле конфигурации](https://github.com/mom1/django-tof/blob/master/setup.cfg))

Для сортировки импортов используем [isort](https://github.com/timothycrosley/isort) (С дополнительными настройками в [Файле конфигурации](https://github.com/mom1/django-tof/blob/master/setup.cfg))

Для управления зависимостями используем [poetry](https://poetry.eustace.io/docs/#installation)

Для ведения задач используем функционал [GitHub Issues](https://github.com/mom1/django-tof/issues)

Для оптимизации орм запросов используем [django-debug-toolbar](https://github.com/jazzband/django-debug-toolbar)
