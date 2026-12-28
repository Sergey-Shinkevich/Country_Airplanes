# Приложение Country Airplanes
____
## Тема 
В этой работе реализована программа, которая собирает данные о самолетах в воздушном пространстве той страны, которую вы выберете.
____
## Реализация
 - Создание классов для работы с API. 
 - Создание класса для работы с информацией о самолетах.
 - Создание классов для работы с файлами.
 - Создание функции для взаимодействия с пользователем.
____
## Установка и запуск

1. Клонируйте репозиторий:
   ```bash
   git clone [https://github.com/Sergey-Shinkevich/Country_Airplanes.git](https://github.com/Sergey-Shinkevich/Country_Airplanes.git)
   ```
2. Установите зависимости через Poetry:
   ```bash
   poetry install
   ```
3. Для запуска тестов и генерации отчета о покрытии:
   ```bash
   poetry run pytest --cov=src
   ```
____
## Использованные API сервисы
- Для получения координат стран: Open Street Map [https://nominatim.openstreetmap.org/](https://nominatim.openstreetmap.org/)
- Для получения данных о воздушных судах: Open Sky Network [https://opensky-network.org/](https://opensky-network.org/)
____
## Ограничения
Обработка антимеридиана: текущая реализация не поддерживает ограничивающие рамки (bounding boxes), пересекающие 180-й меридиан (антимеридиан). Запросы, охватывающие области, разделенные этой линией, могут приводить к ошибкам API. Учитывая масштаб проекта, данная функциональность исключена из текущей версии.
____
## Зависимости основные
- Python 3.14.2
- Python-Dotenv 1.2.2
- Requests 2.34.2
____
## Зависимости для разработки
- Black 26.5.1
- Flake8 7.3.0
- Isort 8.0.1
- Mypy 2.1.0
- Pytest 9.0.3
- Pytest-Cov 7.1.0
____
## Покрытие тестами
```
Name                           Stmts   Miss  Cover
--------------------------------------------------
src\__init__.py                    0      0   100%
src\airplanes.py                  34      5    85%
src\api.py                        52     15    71%
src\file_operation.py             54     17    69%
src\utils.py                       9      3    67%
tests\__init__.py                  0      0   100%
tests\test_airplanes.py           31      0   100%
tests\test_api.py                 35      0   100%
tests\test_file_operation.py      26      0   100%
tests\test_utils.py               17      0   100%
--------------------------------------------------
TOTAL                            258     40    84%
```

