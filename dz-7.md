# Лабораторная работа 7. Основы тестирования кода на Python

## Цель

Научиться писать автоматические тесты с `unittest` и `pytest`, понять, как устроены юнит-тесты, фикстуры, параметризация и подмена зависимостей (mock), и научиться измерять покрытие кода тестами.

## Теоретическая часть

**Зачем нужны тесты.** Тест представляет собой код, который проверяет, что другой код работает как ожидается. Тесты ловят ошибки до того, как код попадёт к пользователю. С ними можно спокойно менять код: если что-то сломалось, тест покажет это сразу. Кроме того, тесты показывают, как задумано использовать функцию, и поэтому служат документацией.

**Уровни тестирования:**
- **Юнит-тесты** (модульные) проверяют одну функцию или класс отдельно от остальной системы. Они быстрые, и их пишут больше всего.
- **Интеграционные тесты** проверяют, как несколько модулей работают вместе.
- **End-to-end (E2E) тесты** проверяют систему целиком, с точки зрения пользователя.

Принято соотношение «пирамида тестирования»: много юнит-тестов, меньше интеграционных, совсем немного E2E.

**Структура теста AAA (Arrange, Act, Assert):**

```python
def test_sum_of_two_numbers():
    # Arrange: подготовка данных
    a, b = 2, 3
    # Act: вызов проверяемого кода
    result = add(a, b)
    # Assert: проверка результата
    assert result == 5
```

**Модуль `unittest`** входит в стандартную библиотеку. Тесты оформляются как методы класса-наследника `unittest.TestCase`, и имя каждого метода начинается с `test_`.

```python
import unittest
from calculator import divide

class TestDivide(unittest.TestCase):
    def setUp(self):
        # выполняется перед каждым тестом
        self.a = 10

    def test_divide_normal(self):
        self.assertEqual(divide(self.a, 2), 5)

    def test_divide_by_zero(self):
        with self.assertRaises(ZeroDivisionError):
            divide(self.a, 0)

if __name__ == "__main__":
    unittest.main()
```

Основные методы проверки: `assertEqual`, `assertNotEqual`, `assertTrue`, `assertFalse`, `assertIn`, `assertIsNone`, `assertRaises`, `assertAlmostEqual` (для чисел с плавающей точкой).

**Библиотека `pytest`** устанавливается командой `pip install pytest`. Это самый популярный инструмент тестирования в Python. Тесты в нём пишутся как обычные функции с обычным `assert`.

```python
import pytest
from calculator import divide

def test_divide():
    assert divide(10, 2) == 5

def test_divide_by_zero():
    with pytest.raises(ZeroDivisionError):
        divide(1, 0)
```

Запуск: `pytest -v`.

**Параметризация** позволяет прогнать один тест на нескольких наборах данных:

```python
@pytest.mark.parametrize("a, b, expected", [
    (2, 3, 5),
    (-1, 1, 0),
    (0, 0, 0),
])
def test_add(a, b, expected):
    assert add(a, b) == expected
```

**Фикстуры** подготавливают данные или окружение и переиспользуются в разных тестах. Общие фикстуры кладут в файл `conftest.py`.

```python
@pytest.fixture
def sample_user():
    return {"name": "Анна", "age": 20}

def test_user_name(sample_user):
    assert sample_user["name"] == "Анна"
```

**Mock (подмена зависимостей).** Юнит-тест не должен зависеть от сети, базы данных или текущего времени. Такие зависимости подменяют на «заглушки» с помощью `unittest.mock`:

```python
from unittest.mock import patch
from weather import get_weather_message

@patch("weather.fetch_temperature")
def test_weather_message(mock_fetch):
    mock_fetch.return_value = 25
    assert get_weather_message("Москва") == "В городе Москва тепло: 25°C"
    mock_fetch.assert_called_once_with("Москва")
```

**Покрытие кода (coverage)** показывает, какая доля строк кода выполнялась во время тестов.

```
pip install pytest-cov
pytest --cov=. --cov-report=term-missing
```

Высокое покрытие ещё не гарантирует, что тесты хорошие. Низкое покрытие точно говорит о том, что часть кода не проверена.

**TDD (Test-Driven Development)** — подход, при котором тест пишется до кода. Цикл выглядит так: написать падающий тест (Red), написать минимальный код, чтобы тест прошёл (Green), улучшить код, не ломая тесты (Refactor).

## Практическая часть

Дан модуль `text_utils.py`:

```python
import requests
from datetime import datetime

def is_palindrome(text: str) -> bool:
    cleaned = "".join(ch.lower() for ch in text if ch.isalnum())
    return cleaned == cleaned[::-1]

def word_count(text: str) -> dict:
    if not isinstance(text, str):
        raise TypeError("Ожидается строка")
    result = {}
    for word in text.lower().split():
        word = word.strip(".,!?")
        if word:
            result[word] = result.get(word, 0) + 1
    return result

def greeting() -> str:
    hour = datetime.now().hour
    if hour < 12:
        return "Доброе утро"
    elif hour < 18:
        return "Добрый день"
    return "Добрый вечер"

def get_quote() -> str:
    response = requests.get("https://api.example.com/quote")
    response.raise_for_status()
    return response.json()["text"]
```

**Задачи:**

1. Напишите тесты для `is_palindrome` с помощью `unittest`: обычный палиндром, фраза с пробелами и знаками препинания, не палиндром, пустая строка, разный регистр. Нужно минимум 5 тестов.
2. Перепишите эти тесты на `pytest` с использованием `@pytest.mark.parametrize`.
3. Протестируйте `word_count`: подсчёт повторов, игнорирование регистра и пунктуации, пустую строку, выброс `TypeError` при передаче числа.
4. Создайте в `conftest.py` фикстуру с длинным тестовым текстом и используйте её как минимум в двух тестах.
5. Протестируйте `greeting()` для утра, дня и вечера, подменив текущее время через `unittest.mock.patch`.
6. Протестируйте `get_quote()` без реального обращения в интернет: успешный ответ и ответ с ошибкой (`raise_for_status` выбрасывает исключение).
7. Методом TDD реализуйте функцию `capitalize_words(text)`, которая делает каждое слово строки с заглавной буквы. Сначала напишите тесты, затем код. В отчёте покажите историю коммитов или скриншоты этапов Red, Green и Refactor.
8. Добейтесь покрытия модуля `text_utils.py` не ниже 90% и приложите отчёт `pytest-cov`.

**Что сдать:** папку проекта с файлами `text_utils.py`, `tests/test_unittest.py`, `tests/test_pytest.py`, `tests/conftest.py`, а также отчёт о покрытии и короткий README с инструкцией запуска.
