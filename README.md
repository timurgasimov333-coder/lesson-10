import sqlite3
import requests
from bs4 import BeautifulSoup
from datetime import datetime

# =========================================================
# ЗАДАНИЕ 1 — Класс, имитирующий жизнь котика
# =========================================================

class Cat:
    def __init__(self, name, age):
        self.name = name
        self.age = age
        self.hunger = 50
        self.energy = 50
        self.happiness = 50

    def eat(self):
        self.hunger = max(0, self.hunger - 20)
        self.energy = min(100, self.energy + 10)

    def sleep(self):
        self.energy = min(100, self.energy + 30)
        self.hunger = min(100, self.hunger + 10)

    def play(self):
        self.energy = max(0, self.energy - 20)
        self.hunger = min(100, self.hunger + 15)
        self.happiness = min(100, self.happiness + 20)

    def status(self):
        print(f"\n--- Статус {self.name} ---")
        print(f"Возраст: {self.age}")
        print(f"Голод: {self.hunger}")
        print(f"Энергия: {self.energy}")
        print(f"Счастье: {self.happiness}")


# =========================================================
# ЗАДАНИЕ 2 — Множественное наследование
# =========================================================

class Walker:
    def walk(self):
        return "Я умею ходить"

class Swimmer:
    def swim(self):
        return "Я умею плавать"

class Flyer:
    def fly(self):
        return "Я умею летать"

class SuperDuck(Walker, Swimmer, Flyer):
    def __init__(self, name):
        self.name = name

    def speak(self):
        return f"{self.name} говорит: Кря!"


# =========================================================
# ЗАДАНИЕ 3 — Итерируемый объект с генератором
# =========================================================

class NumberCollection:
    def __init__(self, start, end):
        self.start = start
        self.end = end

    def __iter__(self):
        return self.generator()

    def generator(self):
        for number in range(self.start, self.end + 1):
            yield number


# =========================================================
# ЗАДАНИЕ 4 — БД + парсинг температуры
# =========================================================

def parse_temperature():
    url = "https://wttr.in/?format=3"  # простой сервис погоды
    response = requests.get(url)
    return response.text.strip()


def save_to_db(temperature):
    conn = sqlite3.connect("weather.db")
    cursor = conn.cursor()

    cursor.execute("""
    CREATE TABLE IF NOT EXISTS weather (
        datetime TEXT,
        temperature TEXT
    )
    """)

    current_time = datetime.now().strftime("%Y-%m-%d %H:%M:%S")

    cursor.execute(
        "INSERT INTO weather VALUES (?, ?)",
        (current_time, temperature)
    )

    conn.commit()
    conn.close()


# =========================================================
# MAIN
# =========================================================

if __name__ == "__main__":

    # Задание 1
    cat = Cat("Барсик", 3)
    cat.eat()
    cat.play()
    cat.sleep()
    cat.status()

    # Задание 2
    duck = SuperDuck("Дональд")
    print("\n--- Способности утки ---")
    print(duck.walk())
    print(duck.swim())
    print(duck.fly())
    print(duck.speak())

    # Задание 3
    print("\n--- Итерация ---")
    numbers = NumberCollection(1, 5)
    for num in numbers:
        print(num)

    # Задание 4
    print("\n--- Парсинг погоды ---")
    temperature = parse_temperature()
    print("Текущая температура:", temperature)
    save_to_db(temperature)
    print("Данные сохранены в weather.db")
