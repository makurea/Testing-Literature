# ⚜️ Содержание Groovy <a id="content"></a>                                                                                    

## [🌏 Типы данных в Groovy](#типы-данных) <a id="типы-данных-глава"></a>                                     

* [Примитивные типы и объекты](#примитивные-и-объекты)
* [Коллекции: List, Map, Set](#коллекции)
* [Range и Spread-оператор](#range-spread)
* [Строки и GString](#строки-gstring)

## [🟡 Ключевые концепции ООП в Groovy](#oop) <a id="oop-глава"></a>      

* [Классы и объекты](#классы-и-объекты)
* [Наследование и Mixin](#наследование-mixin)
* [Интерфейсы и Traits](#интерфейсы-traits)
* [Переопределение и перегрузка методов](#переопределение-перегрузка)
* [Абстрактные классы и динамическая типизация](#абстрактные-классы)

## [🔵 Методы, Closures и лямбды](#closures) <a id="closures-глава"></a>

* [Определение и вызов методов](#методы)
* [Closure: создание и использование](#closures-использование)
* [Ссылки на методы и лямбда-выражения](#методы-лямбда)
* [Delegation и Scope в Closure](#delegation-scope)

## [🟠 Управление доступом и модификаторы](#access-modifiers) <a id="access-modifiers-глава"></a>   

* [Public, Private, Protected](#public-private-protected)
* [Static, Final и Immutable](#static-final-immutable)
* [Properties и Getter/Setter](#properties-getter-setter)

## [⚡ Операторы и конструкции управления](#operators) <a id="operators-глава"></a>          

* [Арифметические и логические операторы](#арифметические-логические)
* [Условные конструкции: if, switch](#условные)
* [Циклы: for, while, each](#циклы)
* [Elvis, Safe Navigation и Spread-операторы](#elvis-safe)

## [❌ Исключения и обработка ошибок](#exceptions) <a id="exceptions-глава"></a>                                

* [Типы исключений в Groovy](#типы-исключений)
* [try-catch-finally](#try-catch-finally)
* [Throw и custom exceptions](#throw-custom)

## [🗂️ Коллекции и работа с ними](#collections) <a id="collections-глава"></a>                               

* [Groovy Collections API](#groovy-collections-api)
* [Методы обработки: find, collect, each, inject](#methods-collections)
* [Map и List операции](#map-list-operations)

## [🟤 Метапрограммирование и динамика](#metaprogramming) <a id="metaprogramming-глава"></a>                                   

* [Метапрограммирование: ExpandoMetaClass](#expando)
* [AST Transformations](#ast-transformations)
* [Методы runtime добавления и category](#runtime-methods-category) 

## [🏆 Взаимодействие с Java](#java-integration) <a id="java-integration-глава"></a>          

* [Использование Java-классов](#java-classes)
* [Java Collections vs Groovy Collections](#java-vs-groovy-collections) 
* [Аннотации и Reflection](#annotations-reflection)

## [👑 Работа с файлами и потоками](#io) <a id="io-глава"></a>

* [Чтение и запись файлов](#file-io)
* [Working with Streams](#streams)
* [Serialization и JSON/XML](#serialization-json-xml)

## [💡 Практические концепции для нагрузочного тестирования](#performance) <a id="performance-глава"></a>        

* [Groovy скрипты для JMeter](#jmeter-groovy)
* [Параллельное выполнение и GPars](#gpars)
* [Оптимизация скриптов и memory footprint](#optimization-memory) 

---

## 🌏 Типы данных <a id="типы-данных"></a>      

### Примитивные типы и объекты <a id="примитивные-и-объекты"></a>        

| Категория     | Примитивный тип | Соответствующий объект        | Пример использования   | Особенности / Различия                                             |
| ------------- | --------------- | ----------------------------- | ---------------------- | ------------------------------------------------------------------ |
| Целые числа   | `byte`          | `Byte`                        | `byte b = 10`          | 8 бит, от -128 до 127; объект `Byte` нужен для методов и коллекций |
|               | `short`         | `Short`                       | `short s = 1000`       | 16 бит, от -32768 до 32767                                         |
|               | `int`           | `Integer`                     | `int i = 42`           | 32 бит, автоупаковка при использовании как `Integer`               |
|               | `long`          | `Long`                        | `long l = 100000L`     | 64 бит                                                             |
| Дробные числа | `float`         | `Float`                       | `float f = 3.14`       | 32-битное число с плавающей точкой                                 |
|               | `double`        | `Double`                      | `double d = 3.14159`   | 64-битное число с плавающей точкой, более точное                   |
| Символы       | `char`          | `Character`                   | `char c = 'A'`         | Один символ Unicode, объект `Character` нужен для методов          |
| Логический    | `boolean`       | `Boolean`                     | `boolean flag = true`  | `true` или `false`, объект `Boolean` нужен для методов             |
| Строки        | —               | `String`                      | `String str = "Hello"` | Всегда объект, примитивного типа нет, поддерживает методы Groovy   |
| Коллекции     | —               | `List`, `Map`, `Range`, `Set` | `List l = [1,2,3]`     | Всегда объекты, динамические, мощные методы для работы с данными   |
| Универсальный | —               | `def`                         | `def x = 10`           | Неявно типизированная переменная, Groovy сам определяет тип        |

**Основные различия между примитивами и объектами в Groovy**    

1. **Примитивы** занимают меньше памяти и работают быстрее, но не имеют методов.
2. **Объекты** — полноценные экземпляры классов, имеют методы и могут использоваться в коллекциях.
3. **Автоупаковка/распаковка**: Groovy автоматически превращает примитивы в объекты и обратно при необходимости.
4. **Типизация**: с `def` можно создавать переменные без указания конкретного типа, и Groovy сам выбирает, будет это примитив или объект.

[🔄 К содержанию - главы](#типы-данных-глава)    
[🔼 К содержанию](#content)   

---

### Коллекции: List, Map, Set <a id="коллекции"></a>      

| Коллекция                    | Тип              | Порядок элементов                                               | Дублирование         | Доступ                      | Изменяемость             | Пример                                           | Основные методы / особенности                            |
| ---------------------------- | ---------------- | --------------------------------------------------------------- | -------------------- | --------------------------- | ------------------------ | ------------------------------------------------ | -------------------------------------------------------- |
| **List**                     | `List`           | Сохраняется (индексируемая)                                     | Разрешено            | По индексу `list[0]`        | Изменяемый (`ArrayList`) | `def list = [1,2,3,2]`                           | `add()`, `remove()`, `get()`, `each{}`, `collect{}`      |
| **LinkedList**               | `LinkedList`     | Сохраняется                                                     | Разрешено            | По индексу, итератор        | Изменяемый               | `def ll = new LinkedList([1,2,3])`               | Быстрое добавление/удаление в середине                   |
| **Set**                      | `Set`            | Не гарантируется (`HashSet`), `LinkedHashSet` сохраняет порядок | Запрещено            | Через перебор, `contains()` | Изменяемый               | `def set = [1,2,3,2] as Set` → `[1,2,3]`         | `add()`, `remove()`, `contains()`, `each{}`              |
| **SortedSet / TreeSet**      | `SortedSet`      | Сортированный                                                   | Запрещено            | Через перебор               | Изменяемый               | `def ts = new TreeSet([3,1,2])` → `[1,2,3]`      | Автоматическая сортировка элементов                      |
| **Map**                      | `Map`            | Сохраняется порядок вставки (`LinkedHashMap`)                   | Ключи уникальны      | По ключу `map['key']`       | Изменяемый               | `def map = [name:'John', age:30]`                | `put()`, `remove()`, `each{ k,v-> }`, `collectEntries{}` |
| **SortedMap / TreeMap**      | `SortedMap`      | Сортированный по ключу                                          | Ключи уникальны      | По ключу                    | Изменяемый               | `def tm = new TreeMap([b:2, a:1])` → `[a:1,b:2]` | Автоматическая сортировка ключей                         |
| **Range**                    | `Range`          | Сохраняется (начало → конец)                                    | Разрешено            | По индексу, перебор         | Неизменяемый             | `def r = 1..5` → `[1,2,3,4,5]`                   | Можно использовать как `list` и проверять `in range`     |
| **Queue**                    | `Queue`          | Сохраняется                                                     | Разрешено            | Через методы очереди        | Изменяемый               | `def q = new LinkedList([1,2,3]) as Queue`       | `offer()`, `poll()`, `peek()`                            |
| **Deque**                    | `Deque`          | Сохраняется                                                     | Разрешено            | Через методы очереди        | Изменяемый               | `def dq = new ArrayDeque([1,2,3])`               | Двусторонняя очередь: `addFirst()`, `addLast()`          |
| **Stack**                    | `Stack`          | Сохраняется                                                     | Разрешено            | Через методы стека          | Изменяемый               | `def stack = new Stack()`                        | `push()`, `pop()`, `peek()`                              |
| **BitSet**                   | `BitSet`         | По позиции бита                                                 | —                    | По индексу                  | Изменяемый               | `def bits = new BitSet()`                        | Эффективно для хранения битов, логические операции       |
| **Range с шагом**            | `Range`          | Сохраняется                                                     | Разрешено            | По индексу, перебор         | Неизменяемый             | `def r = 0..10 step 2` → `[0,2,4,6,8,10]`        | Можно использовать в циклах и фильтрации                 |
| **Lazy коллекции / Streams** | `LazyCollection` | Сохраняется                                                     | Зависит от источника | Через итератор              | Изменяемый               | `def lz = (1..100).lazy.filter{ it % 2 == 0 }`   | Вычисляется по мере обращения (лениво)                   |

**Структура и различия**

* **Списки (List, LinkedList, Queue, Deque, Stack)** — индексируемые, сохраняют порядок, допускают дубликаты.
* **Множества (Set, SortedSet)** — уникальные элементы, могут быть неупорядоченными или сортированными.
* **Карты (Map, SortedMap)** — пары ключ → значение, уникальные ключи, сохраняют порядок или сортируют по ключу.
* **Диапазоны (Range)** — удобны для последовательностей чисел или символов, неизменяемы, поддерживают `in`.
* **Специализированные структуры (BitSet, LazyCollection)** — оптимизированы для конкретных задач, например, битовые операции или ленивые вычисления.

[🔄 К содержанию - главы](#типы-данных-глава)   
[🔼 К содержанию](#content)   

---

### Range и Spread-оператор <a id="range-spread"></a>

**1. Range (диапазоны)**

| Синтаксис | Тип | Описание | Пример |
|:----------|:----|:---------|:--------|
| `a..b` | Включительный | Включает оба конца | `1..5` → `[1,2,3,4,5]` |
| `a..<b` | Исключительный | Включает `a`, исключает `b` | `1..<5` → `[1,2,3,4]` |

**Характеристики:**
| Свойство | Описание |
|:---------|:---------|
| **Типы данных** | Числа (`IntRange`), символы (`'a'..'d'`), Comparable |
| **Реализация** | Реализует `List` (можно как список) |
| **Ленивость** | Не хранит элементы, генерирует по требованию |

**Применение:**
| Назначение | Пример |
|:-----------|:--------|
| Итерация | `for (i in 1..10) {}` |
| Срезы | `list[2..5]`, `str[0..<3]` |
| Проверка | `if (x in 1..10) {}` |
| Switch | `case 1..10:` |

**2. Spread-оператор (*.)** 

| Конструкция | Действие | Возврат |
|:------------|:---------|:--------|
| `list*.method()` | Вызов метода у всех элементов | Новый `List` |
| `list*.property` | Доступ к свойству всех элементов | Новый `List` |
| `null*.anything` | Безопасная работа с `null` | `null` |

**Сравнение:**
| Без оператора | Со spread-оператором |
|:--------------|:---------------------|
| `result = []`<br>`for (e in coll) {`<br>`    result << e.name`<br>`}` | `result = coll*.name` |

**Нюансы:**
| Ситуация | Поведение |
|:---------|:----------|
| Коллекция = `null` | → `null` (нет NPE) |
| Элемент внутри = `null` | → Ошибка при вызове метода |
| Тип на выходе | Всегда `ArrayList` |

**3. Комбо**

```groovy
(1..5)*.multiply(2)      // [2,4,6,8,10]
('a'..'d')*.toUpperCase() // ['A','B','C','D']
```

[🔄 К содержанию - главы](#типы-данных-глава)    
[🔼 К содержанию](#content)    

---

### Строки и GString <a id="строки-gstring"></a>  

**1. Типы строк**

| Синтаксис | Название | Особенности | Экранирование |
|:----------|:---------|:-------------|:--------------|
| `'текст'` | Одинарные | Обычный `String`, без интерполяции | `\'` |
| `"текст"` | Двойные | `String` или `GString` (если есть `${}`) | `\"` |
| `'''текст'''` | Тройные | Многострочные, без интерполяции | Нет |
| `"""текст"""` | Тройные двойные | Многострочные, **с** интерполяцией | Нет |
| `/текст/` | Slashy | Для regex, экранирование `/` не нужно | `\/` |
| `$/текст/$` | Dollar slashy | Для сложных regex, любой контент | `$` |

***Интерполяция** — это подстановка значений переменных/выражений внутрь строки.*
*Простыми словами: Вместо склеивания кусков текста через +, вы просто вставляете переменную прямо в строку, и Groovy сам подставляет её значение.*

**2. GString (интерполяция)**

| Выражение | Описание | Пример | Результат |
|:----------|:---------|:--------|:----------|
| `${variable}` | Вставка переменной | `"Hello ${name}"` | `Hello John` |
| `${expression}` | Вставка выражения | `"Sum = ${a + b}"` | `Sum = 7` |
| `$variable` | Для простых полей | `"Hello $name"` | `Hello John` |

**Важно:** GString — НЕ `String`, это отдельный класс с ленивым вычислением.

**3. Сравнение строк**

| Ситуация | Поведение |
|:---------|:----------|
| `==` | Сравнивает **значения**, а не ссылки (в отличие от Java) |
| `.equals()` | То же самое, что `==` |
| `.is()` | Проверка ссылок (как `==` в Java) |

```groovy
'abc' == new String('abc')  // true (по значению)
'abc'.is(new String('abc')) // false (разные объекты)
```

**4. Полезные методы (дополнение к Java)**

| Метод | Описание | Пример |
|:------|:---------|:--------|
| `-` | Удаление подстроки | `"test" - "es"` → `"tt"` |
| `*` | Повторение | `"ha" * 3` → `"hahaha"` |
| `[]` | Срез по диапазону | `"Hello"[1..3]` → `"ell"` |
| `[]` | Срез по индексу | `"Hello"[-1]` → `"o"` |
| `capitalize()` | Заглавная первая | `"groovy".capitalize()` → `"Groovy"` |
| `toList()` | В список символов | `"abc".toList()` → `['a','b','c']` |

**5. Многострочные строки**

| Тип | Интерполяция | Использование |
|:----|:-------------|:---------------|
| `''' ... '''` | Нет | SQL, JSON шаблоны без переменных |
| `""" ... """` | Да | Шаблоны с переменными, документация |

```groovy
def name = "John"
def json = """{
    "name": "$name",
    "age": ${25 + 5}
}"""
```

[🔄 К содержанию - главы](#типы-данных-глава)  
[🔼 К содержанию](#content)  

---

## 🟡 Ключевые концепции ООП <a id="oop"></a>

### Классы и объекты <a id="классы-и-объекты"></a>

**Определение класса**

| Стиль | Синтаксис |
|:------|:----------|
| Классический | `class User { String name; int age }` |
| Компактный | `class User { String name, age }` |

**Создание объектов**

| Способ | Пример |
|:-------|:--------|
| Конструктор | `new User("Alice", 25)` |
| Именованные параметры | `new User(name: "Alice", age: 25)` |
| С `with` | `new User().with { name = "Alice"; it }` |

```groovy
class User {
    String name
    int age
    String getInfo() { "$name ($age)" }
}

def u1 = new User(name: "Bob", age: 30)
def u2 = new User().with { name = "Charlie"; age = 35; it }
```

**Свойства (ключевая особенность)**

| Действие | Синтаксис | Что реально |
|:---------|:----------|:------------|
| Запись | `obj.prop = val` | `obj.setProp(val)` |
| Чтение | `val = obj.prop` | `val = obj.getProp()` |
| Прямой доступ | `obj.@prop` | Обход геттера/сеттера |

**Конструкторы и методы**

```groovy
class Product {
    String name
    BigDecimal price
    boolean available = true
    
    // метод без return
    def total(quantity) { price * quantity }
    
    // параметр по умолчанию
    def applyDiscount(percent = 10) { price * (100 - percent) / 100 }
}

def p = new Product(name: "Laptop", price: 999.99)
println p.total(2)           // 1999.98
println p.applyDiscount()    // 899.99
```

**Импорты по умолчанию:** `java.lang.*`, `java.io.*`, `java.math.*`, `java.net.*`, `java.util.*`, `groovy.lang.*`, `groovy.util.*`

**Java vs Groovy**

| Аспект | Java | Groovy |
|:-------|:-----|:--------|
| Getter/Setter | Писать вручную | **Авто** для свойств |
| Конструктор с полями | Писать явно | Именованные параметры |
| `toString()` | Переопределять | `@ToString` |

[🔄 К содержанию - главы](#oop-глава)     
[🔼 К содержанию](#content)    

---

### Наследование и Mixin <a id="наследование-mixin"></a>

**Наследование (как в Java)**

| Ключевое слово | Назначение | Пример |
|:---------------|:-----------|:--------|
| `extends` | Наследование класса | `class Student extends Person` |
| `super` | Доступ к родителю | `super.method()` |
| `@Override` | Переопределение метода | `@Override String toString()` |

```groovy
class Animal {
    String name
    def speak() { "I'm an animal" }
}

class Dog extends Animal {
    @Override
    def speak() { "Woof! I'm $name" }
}

def dog = new Dog(name: "Rex")
println dog.speak()  // Woof! I'm Rex
```

**Mixin — примешивание поведения**

Mixin позволяет добавить методы класса в другой класс **без наследования**. Это альтернатива множественному наследованию.

| Способ | Синтаксис | Область |
|:-------|:----------|:---------|
| Аннотация `@Mixin` | `@Mixin(Logger)` | Класс (compile-time) |
| Метод `mixin` | `obj.mixin(Logger)` | Экземпляр (runtime) |

```groovy
// Класс с методами для примешивания
class Logger {
    def log(String msg) { println "[LOG] $msg" }
    def error(String msg) { println "[ERROR] $msg" }
}

// Способ 1: аннотация @Mixin (compile-time)
@Mixin(Logger)
class Service {
    def execute() {
        log("Executing...")   // метод из Logger
        // ... логика
    }
}

new Service().execute()  // [LOG] Executing...

// Способ 2: runtime mixin
class User {
    String name
}

def user = new User(name: "Alice")
user.mixin(Logger)   // добавляем методы в экземпляр
user.log("User created")  // [LOG] User created
```

**Сравнение: extends vs @Mixin**

| Характеристика | `extends` | `@Mixin` |
|:---------------|:----------|:---------|
| Связь | **is-a** (один родитель) | **has-a** (много примесей) |
| Переопределение методов | Да | Да (последний имеет приоритет) |
| Доступ к полям класса | Да (protected) | Нет (только методы) |
| Множественное "наследование" | Нет (один родитель) | **Да** (несколько `@Mixin`) |
| Состояние (поля) | Наследуются | Не примешиваются |

```groovy
class Flyer {
    def fly() { "Flying!" }
}

class Swimmer {
    def swim() { "Swimming!" }
}

// Множественное примешивание
@Mixin([Flyer, Swimmer])
class Duck {
    def quack() { "Quack!" }
}

def duck = new Duck()
println duck.fly()    // Flying!
println duck.swim()   // Swimming!
println duck.quack()  // Quack!
```

**Важно:** `@Mixin` считается устаревшим в новых версиях Groovy. Вместо него рекомендуется использовать **Traits** (см. следующий раздел).

[🔄 К содержанию - главы](#oop-глава)   
[🔼 К содержанию](#content)    

---

### Интерфейсы и Traits <a id="интерфейсы-traits"></a>

**Интерфейсы (как в Java)**

| Особенность | Синтаксис | Пример |
|:------------|:----------|:--------|
| Объявление | `interface Name { ... }` | `interface Flyable { void fly() }` |
| Реализация | `class Name implements Interface` | `class Bird implements Flyable` |
| Методы по умолчанию | `default void method() { ... }` | Только Java 8+ |

```groovy
interface Flyable {
    void fly()                    // абстрактный метод
    default void land() {         // метод по умолчанию
        println "Landing..."
    }
}

class Bird implements Flyable {
    @Override
    void fly() { println "Flapping wings" }
}

def bird = new Bird()
bird.fly()   // Flapping wings
bird.land()  // Landing...
```

**Traits — мощнее интерфейсов**

Trait — это контейнер для методов и полей, который можно примешивать к классам. Сочетает преимущества интерфейсов (множественная реализация) и классов (состояние).

| Возможность Trait | Пример |
|:------------------|:--------|
| Поля (состояние) | `String name = "default"` |
| Реализованные методы | `def greet() { "Hello" }` |
| Абстрактные методы | `void execute()` |
| Конструкторы | Нет (не поддерживаются) |
| Наследование traits | `trait A extends B` |

```groovy
// Базовый trait
trait Named {
    String name
    def getName() { name?.toUpperCase() ?: "UNKNOWN" }
}

// Trait с логикой
trait Logging {
    def log(String msg) { println "[${new Date()}] $msg" }
}

// Класс использует несколько traits
class User implements Named, Logging {
    User(String name) { this.name = name }
    def introduce() {
        log("User: ${getName()}")
    }
}

def user = new User("Alice")
user.introduce()  // [Tue...] User: ALICE
```

**Сравнение: Interface vs Trait vs Class**

| Характеристика | Interface | Trait | Class |
|:---------------|:----------|:------|:------|
| Поля (состояние) | ❌ (только константы) | ✅ | ✅ |
| Реализованные методы | ✅ (default) | ✅ | ✅ |
| Абстрактные методы | ✅ | ✅ | ✅ |
| Конструкторы | ❌ | ❌ | ✅ |
| Множественное наследование | ✅ | ✅ | ❌ (один родитель) |
| Состояние при наследовании | Нет | Да (поля копируются) | Да |

**Продвинутые возможности Traits**

```groovy
// Trait может требовать, чтобы класс реализовал метод
trait Validatable {
    abstract void validate()   // класс ДОЛЖЕН реализовать
    
    def save() {
        validate()
        println "Saving..."
    }
}

// Trait может переопределять методы класса
trait Loud {
    String speak() { "LOUD: ${super.speak()}" }
}

class Dog {
    String speak() { "bark" }
}

class LoudDog extends Dog implements Loud {}

def ld = new LoudDog()
println ld.speak()  // LOUD: bark

// Динамическое добавление trait в runtime
def dog = new Dog()
dog.metaClass.mixin(Loud)
println dog.speak()  // LOUD: bark
```

**Идиоматическое применение**

| Сценарий | Решение |
|:---------|:--------|
| Переиспользуемая логика без состояния | `interface` |
| Переиспользуемая логика **с** состоянием | `trait` |
| Множественное "наследование" поведения | `trait` |
| Полноценный объект с конструктором | `class` |

```groovy
// Реальный пример: логгирование + сериализация
trait JsonSerializable {
    def toJson() { groovy.json.JsonOutput.toJson(this.properties) }
}

trait Logging {
    def log() { println "Log: ${this.class.simpleName}" }
}

class Product implements JsonSerializable, Logging {
    String name
    BigDecimal price
}

def p = new Product(name: "Laptop", price: 999.99)
println p.toJson()  // {"name":"Laptop","price":999.99}
p.log()             // Log: Product
```

[🔄 К содержанию - главы](#oop-глава)     
[🔼 К содержанию](#content)  

---

### Переопределение и перегрузка методов <a id="переопределение-перегрузка"></a>

**Переопределение (Override) — изменение метода родителя**

| Ключевое слово | Назначение | Пример |
|:---------------|:-----------|:--------|
| `@Override` | Аннотация (проверяет, что метод существует в родителе) | `@Override def speak() { ... }` |
| `super` | Вызов метода родителя | `super.speak()` |

```groovy
class Animal {
    def speak() { "Some sound" }
    def getName() { "Animal" }
}

class Cat extends Animal {
    @Override
    def speak() { "Meow!" }           // полное переопределение
    
    @Override
    def getName() { "Cat: ${super.getName()}" }  // расширение логики
}

def cat = new Cat()
println cat.speak()   // Meow!
println cat.getName() // Cat: Animal
```

**Перегрузка (Overload) — несколько методов с одним именем**

| Правило | Пример |
|:--------|:--------|
| Разные параметры (тип, количество, порядок) | `add(int a, int b)` vs `add(double a, double b)` |
| Возвращаемый тип НЕ учитывается | Нельзя перегружать только по возврату |

```groovy
class Calculator {
    // перегрузка по количеству параметров
    def sum(a, b) { a + b }
    def sum(a, b, c) { a + b + c }
    
    // перегрузка по типу
    def multiply(int a, int b) { a * b }
    def multiply(double a, double b) { a * b }
    
    // перегрузка с дефолтными параметрами (альтернатива)
    def power(a, b = 2) { a ** b }
}

def calc = new Calculator()
println calc.sum(2, 3)        // 5
println calc.sum(2, 3, 4)     // 9
println calc.multiply(2, 3)   // 6 (int версия)
println calc.power(5)         // 25 (b=2)
println calc.power(5, 3)      // 125
```

**Ключевые отличия**

| Характеристика | Переопределение | Перегрузка |
|:---------------|:----------------|:-----------|
| Время определения | Runtime (динамически) | Compile-time (статически) |
| Связь с классами | Разные классы (родитель→потомок) | Один класс |
| Сигнатура метода | Та же самая | Разная (параметры) |
| Аннотация | `@Override` | Нет |
| Динамика в Groovy | **Все методы виртуальные** | Работает как в Java |

**Особенности Groovy**

```groovy
// Groovy: все методы переопределяемы (даже статические — с оговорками)
class Parent {
    static def staticMethod() { "Parent static" }
    def method() { "Parent" }
}

class Child extends Parent {
    // переопределение обычного метода
    @Override
    def method() { "Child" }
    
    // статический метод НЕ переопределяется (скрывается)
    static def staticMethod() { "Child static" }
}

def child = new Child()
println child.method()           // Child
println Child.staticMethod()     // Child static (вызов по классу)
println ((Parent) child).staticMethod()  // Parent static
```

**Практические рекомендации**

| Ситуация | Что использовать |
|:---------|:------------------|
| Меняем поведение метода в наследнике | `@Override` |
| Добавляем метод с таким же именем, но другими параметрами | Перегрузка |
| Хотим вызвать родительскую реализацию | `super.method()` |
| Нужна гибкость с дефолтными значениями | Параметры по умолчанию (альтернатива перегрузке) |

```groovy
// Идиоматичный Groovy: параметры по умолчанию вместо перегрузки
class Service {
    // вместо 3 перегруженных методов
    def process(data, timeout = 5000, retries = 3) {
        println "Processing $data with timeout=$timeout, retries=$retries"
    }
}

new Service().process("test")                // timeout=5000, retries=3
new Service().process("test", 1000)          // timeout=1000, retries=3
new Service().process("test", 1000, 0)       // timeout=1000, retries=0
```

[🔄 К содержанию - главы](#oop-глава)    
[🔼 К содержанию](#content)  

---

### Абстрактные классы и динамическая типизация <a id="абстрактные-классы"></a>

**Абстрактные классы**

| Ключевое слово | Назначение | Пример |
|:---------------|:-----------|:--------|
| `abstract class` | Класс, который нельзя инстанцировать | `abstract class Shape { ... }` |
| `abstract method` | Метод без реализации | `abstract double area()` |

```groovy
abstract class Shape {
    String color
    
    // абстрактный метод (без тела)
    abstract double area()
    
    // обычный метод
    String getDescription() { "A $color shape with area ${area()}" }
}

class Circle extends Shape {
    double radius
    
    @Override
    double area() { Math.PI * radius * radius }
}

class Rectangle extends Shape {
    double width, height
    
    @Override
    double area() { width * height }
}

// Shape shape = new Shape()  // ОШИБКА! Абстрактный класс нельзя создать
def circle = new Circle(color: "red", radius: 5)
println circle.area()           // 78.539...
println circle.getDescription() // A red shape with area 78.539...
```

**Динамическая типизация — сердце Groovy**

| Характеристика | Java | Groovy |
|:---------------|:-----|:--------|
| Тип переменной | Обязателен | Опционален (`def`) |
| Проверка типов | Compile-time | Runtime |
| Приведение типов | Явное | Автоматическое (часто) |
| Вызов методов | По типу переменной | По реальному объекту |

```groovy
// Динамика в действии
def something = "Hello"
println something.toUpperCase()  // HELLO (String)

something = 42
println something + 8            // 50 (Integer)

something = [1, 2, 3]
println something.sum()          // 6 (List)

// Ошибка будет ТОЛЬКО в runtime
// something.unknownMethod()  // MissingMethodException

// Но IDE может подсветить проблему статически
```

**Duck Typing (утиная типизация)**

> *"Если это ходит как утка и крякает как утка — значит это утка"*

```groovy
// Неважно, КАКОЙ объект, важно, ЧТО он умеет
def callSpeak(obj) {
    obj.speak()  // вызовется метод speak() любого объекта
}

class Dog {
    def speak() { "Woof!" }
}

class Cat {
    def speak() { "Meow!" }
}

class Duck {
    def speak() { "Quack!" }
}

println callSpeak(new Dog())   // Woof!
println callSpeak(new Cat())   // Meow!
println callSpeak(new Duck())  // Quack!
```

**Проверка возможностей объекта**

```groovy
def obj = "Hello"

// Проверка типа
if (obj instanceof String) { println "It's a String" }

// Проверка наличия метода (Groovy-way)
if (obj.respondsTo("toUpperCase")) {
    println obj.toUpperCase()
}

// Проверка наличия свойства
if (obj.hasProperty("length")) {
    println obj.length
}
```

**Сравнение: статическая vs динамическая типизация**

| Аспект | Статическая (`@CompileStatic`) | Динамическая (обычный Groovy) |
|:-------|:-------------------------------|:------------------------------|
| Скорость | Высокая | Средняя |
| Безопасность типов | Compile-time | Runtime |
| Метапрограммирование | ❌ | ✅ |
| Duck typing | ❌ | ✅ |
| Кодоподсказки IDE | Отличные | Ограниченные |

```groovy
// Динамический стиль (обычный Groovy)
def process(data) {
    data.collect { it * 2 }  // работает с числами, строками ("ha" * 2)
}

println process([1,2,3])     // [2,4,6]
println process(["a","b"])   // ["aa","bb"]

// Статический стиль (защита от ошибок)
import groovy.transform.CompileStatic

@CompileStatic
def processSafe(List<Integer> data) {
    data.collect { it * 2 }  // только числа, ошибка на этапе компиляции
}
```

**Идиоматическое применение**

| Сценарий | Рекомендация |
|:---------|:-------------|
| Простые скрипты, прототипы | Динамика (`def`) |
| Крупные проекты, библиотеки | `@CompileStatic` |
| Использование EMC/метапрограммирования | Только динамика |
| Нагрузочное тестирование (JMeter) | `@CompileStatic` для тяжелых скриптов |
| DSL для бизнес-логики | Динамика |

```groovy
// Реальный пример: гибкий обработчик разных типов
class DataProcessor {
    def process(data) {
        switch (data) {
            case String: return data.toUpperCase()
            case Number: return data ** 2
            case List:   return data.sum()
            default:     return "Unknown: ${data.class}"
        }
    }
}

def processor = new DataProcessor()
println processor.process("hello")   // HELLO
println processor.process(5)         // 25
println processor.process([1,2,3])   // 6
```

[🔄 К содержанию - главы](#oop-глава)    
[🔼 К содержанию](#content)  

---

## 🔵 Методы, Closures и лямбды <a id="closures"></a>

### Определение и вызов методов <a id="методы"></a>

**1. Синтаксис определения**

| Стиль | Синтаксис | Особенности |
|:------|:----------|:-------------|
| **Явный тип** | `тип имя(параметры) { тело }` | Классический Java-стиль |
| **def** | `def имя(параметры) { тело }` | Возвращаемый тип выводится автоматически |
| **Однострочный** | `def имя(п) = выражение` | Без `return`, результат выражения |

```groovy
// Примеры
int sum(int a, int b) { return a + b }
def sum(a, b) { a + b }              // return не обязателен
def square(x) = x * x                 // Однострочная форма
```

**2. Параметры**

| Тип | Синтаксис | Описание | Пример вызова |
|:----|:----------|:---------|:---------------|
| **Обязательные** | `def f(a, b) {}` | Все параметры должны быть переданы | `f(1, 2)` |
| **Со значением по умолчанию** | `def f(a, b=5) {}` | Можно не передавать `b` | `f(1)` → `b=5` |
| **С Map (именованные)** | `def f(Map args) {}` | Имитация именованных параметров | `f(a:1, b:2)` |
| **Varargs** | `def f(a, b...) {}` | Массив переменной длины | `f(1, 2, 3, 4)` |

**3. Особенности Groovy-методов**

| Правило | Поведение |
|:--------|:----------|
| **return необязателен** | Возвращается результат последнего выражения |
| **Скобки необязательны** | `println "Hello"` вместо `println("Hello")` |
| **Точка с запятой необязательна** | Каждая инструкция с новой строки |
| **Проверка типов** | Только если указан тип, иначе `Object` (динамика) |

**4. Вызов методов**

| Ситуация | Синтаксис | Комментарий |
|:---------|:----------|:-------------|
| Со скобками | `obj.method(1, 2)` | Явный стиль |
| Без скобок | `obj.method 1, 2` | Только если нет ambiguity |
| С именованными параметрами | `obj.method(a:1, b:2)` | Параметр должен быть `Map` |
| С методом как аргументом | `list.each( { println it } )` | Можно опустить скобки у внешнего вызова |

**5. Методы vs Замыкания (важно!)**

| Характеристика | Метод | Замыкание |
|:---------------|:------|:----------|
| **Принадлежность** | Привязан к классу | Объект первого класса |
| **Переменная** | Нельзя присвоить переменной | Можно: `def c = { it * 2 }` |
| **Передача в методы** | Только ссылка `&method` | Просто передать переменную |
| **Контекст** | `this` = экземпляр класса | `this`, `delegate`, `owner` |

**6. Примеры компактно**

```groovy
// Определение
def add(a, b) = a + b

// Вызов
add 5, 3              // 8 (без скобок) 
println add(5, 3)      // 8

// Параметры по умолчанию
def greet(name = "мир") = "Привет, $name"
greet()                // Привет, мир
greet("Анна")          // Привет, Анна
```

[🔄 К содержанию - главы](#closures-глава)   
[🔼 К содержанию](#content)    

---

### Closure: создание и использование <a id="closures-использование"></a>

**1. Синтаксис создания**

| Стиль | Синтаксис | Особенности |
|:------|:----------|:-------------|
| **Без параметров** | `{ → тело }` | Стрелка обязательна, если нет параметров |
| **С одним параметром** | `{ it → тело }` или `{ тело }` | `it` — неявный параметр (если не указан) |
| **С несколькими** | `{ a, b → тело }` | Явное перечисление параметров |
| **Многострочное** | `{ → ` <br>`   строка1` <br>`   строка2` <br>`}` | Последнее выражение — результат |

```groovy
// Примеры
def noParams = { → "hello" }           // Без параметров
def oneParam = { it * 2 }               // С неявным it
def twoParams = { a, b → a + b }        // Два параметра
def multiLine = {                        // Многострочный
    def temp = it * 2
    temp + 1
}
```

**2. Параметры Closure**

| Особенность | Синтаксис | Пример | Поведение |
|:------------|:----------|:--------|:-----------|
| **Неявный it** | `{ it }` | `{ it.toUpperCase() }` | Доступен, если не указаны параметры |
| **Типизация** | `{ String a → }` | `{ String s → s.length() }` | Можно указывать типы |
| **По умолчанию** | `{ a, b=5 → }` | `{ a, b=5 → a + b }` | Значения по умолчанию |
| **Varargs** | `{ a, b... → }` | `{ a, b... → b.sum() }` | Переменное число |

**3. Вызов Closure**

| Способ | Синтаксис | Пример | Результат |
|:--------|:----------|:--------|:-----------|
| **call()** | `closure.call(args)` | `c.call(5)` | Вызов |
| **Как метод** | `closure(args)` | `c(5)` | То же самое |
| **Currying** | `closure.curry(a)` | `add.curry(5)(3)` | Частичное применение |
| **Композиция** | `c1 >> c2` | `(c1 >> c2)(x)` | `c2(c1(x))` |

**4. Важные свойства**

| Свойство | Описание | Доступ |
|:---------|:---------|:--------|
| **this** | Внешний класс (где создано) | `{ this }` |
| **owner** | Владелец (класс или другой closure) | `{ owner }` |
| **delegate** | Делегат (по умолчанию = owner) | `{ delegate }` |
| **maximumNumberOfParameters** | Число параметров | `closure.maximumNumberOfParameters` |
| **parameterTypes** | Типы параметров | `closure.parameterTypes` |

**5. Стратегии делегирования**

| Стратегия | Поведение |
|:----------|:-----------|
| **OWNER_FIRST** | Сначала ищет в owner, потом в delegate (по умолчанию) |
| **DELEGATE_FIRST** | Сначала в delegate, потом в owner |
| **OWNER_ONLY** | Только в owner |
| **DELEGATE_ONLY** | Только в delegate |
| **TO_SELF** | Только в самом closure |

```groovy
closure.delegate = obj
closure.resolveStrategy = Closure.DELEGATE_FIRST
```

**6. Closure как параметры (DSL)**

| Паттерн | Синтаксис | Пример |
|:--------|:----------|:--------|
| **Последний параметр** | `each { }` | `list.each { println it }` |
| **Вне скобок** | `method arg, { }` | `withStream { }` |
| **Оборачивание** | `with(obj) { }` | `new File('x').with { text }` |

```groovy
// DSL-стиль
def configure(Map cfg, Closure c) { 
    c.delegate = cfg
    c()
}

configure(width:100) { 
    height = 200      // delegate используется
}
```

**7. Методы vs Closure (сравнение)**

| Критерий | Метод | Closure |
|:---------|:------|:---------|
| **Объект** | Нет (привязан) | Да (можно передать) |
| **Возврат** | `return` из метода | `return` только из closure |
| **Параметры** | Фиксированы | Гибкие (it, defaults) |
| **Контекст** | Статический | Динамический (delegate) |
| **Композиция** | Нет | `>>`, `<<`, `curry()` |

**8. Полезные методы Closure**

| Метод | Описание | Пример |
|:-------|:---------|:--------|
| **curry()** | Фиксирует первые аргументы | `mul.curry(2)(3)` → `6` |
| **rcurry()** | Фиксирует последние | `div.rcurry(2)(6)` → `3` |
| **ncurry()** | Фиксирует по позиции | `ncurry(1, 5)(1, 2)` |
| **memoize()** | Кэширует результаты | `slow.memoize()(x)` |
| **trampoline()** | Для рекурсии | `fact.trampoline()(n)` |
| **compose()** | `<<` (до) | `(f << g)(x)` = `f(g(x))` |
| **andThen()** | `>>` (после) | `(f >> g)(x)` = `g(f(x))` |

```groovy
// Пример memoize
def fib
fib = { n -> n < 2 ? 1 : fib(n-1) + fib(n-2) }.memoize()
fib(40)  // быстро даже с рекурсией
```

[🔄 К содержанию - главы](#closures-глава)    
[🔼 К содержанию](#content)   

---

### Ссылки на методы и лямбда-выражения <a id="методы-лямбда"></a>

**1. Ссылки на методы (Method Reference Operator)**

Оператор `.&` позволяет взять существующий метод и превратить его в **Closure**. Это полезно, когда нужно передать метод одного объекта в качестве аргумента другому (например, в метод `each` или `collect`).

| Синтаксис | Описание | Пример |
| --- | --- | --- |
| `объект.&метод` | Ссылка на метод конкретного экземпляра | `str.&toUpperCase` |
| `Класс.&статическийМетод` | Ссылка на статический метод класса | `Integer.&parseInt` |

**Пример использования:**

```groovy
def list = ["apple", "banana", "cherry"]
def upper = "test".&toUpperCase // создаем closure из метода строки

// Передаем ссылку на метод в collect
def result = list.collect(String.&toUpperCase) 
// Результат: ["APPLE", "BANANA", "CHERRY"]

```

**2. Лямбда-выражения (Groovy 3+)**

Начиная с версии 3.0, Groovy поддерживает синтаксис лямбд Java 8. Они очень похожи на Closure, но имеют свои технические нюансы.

| Тип | Синтаксис | Ключевая особенность |
| --- | --- | --- |
| **Лямбда** | `(a, b) -> a + b` | Более строгая, компилируется в анонимный класс (как в Java) |
| **Closure** | `{ a, b -> a + b }` | Динамическая, поддерживает `delegate` и `owner` | 

**Сравнение синтаксиса:**

```groovy
// Closure (традиционный Groovy)
list.stream().map({ it.toUpperCase() })

// Лямбда (стиль Java 8 в Groovy 3)
list.stream().map(s -> s.toUpperCase())

```

**3. Основные различия: Closure vs Lambda**

| Характеристика | Closure `{}` | Lambda `->` |
| --- | --- | --- |
| **Синтаксис** | Фигурные скобки | Круглые скобки + стрелка (опционально) |
| **Неявный параметр** | Есть (`it`) | Нет (нужно объявлять всегда) |
| **Делегирование** | Есть `this`, `owner`, `delegate` | Только область видимости внешнего класса |
| **Производительность** | Чуть медленнее (динамика) | Быстрее (ближе к нативному байткоду Java) | 
| **Сериализация** | Реализует `Serializable` | Зависит от реализации JVM |

**4. Когда что использовать?**

* **Используйте Closure**, если вам нужна динамика Groovy, работа с `delegate` (например, при написании DSL для JMeter) или краткость через `it`.
* **Используйте Лямбды**, если вы работаете с Java Streams API или если вам важна максимальная производительность в критичных узлах кода.
* **Используйте Ссылки на методы**, когда нужная логика уже описана в существующем методе — это делает код максимально чистым.

[🔄 К содержанию - главы](#closures-глава)   
[🔼 К содержанию](#content)   

---

### Delegation и Scope в Closure <a id="delegation-scope"></a>

Внутри каждого замыкания (Closure) в Groovy скрыто три объекта, которые определяют, как будет искаться переменная или метод, если они не объявлены внутри самого тела замыкания.

**1. Три кита контекста: this, owner, delegate**

| Объект | На что указывает | Можно ли изменить? |
| --- | --- | --- |
| **this** | Ссылается на экземпляр **класса**, в котором было создано замыкание. | Нет |
| **owner** | Ссылается на **объект**, в котором создано замыкание (это может быть класс или другое замыкание). | Нет |
| **delegate** | По умолчанию равен `owner`. Это «запасной» объект для поиска методов и свойств. | **Да** |

**Пример для понимания иерархии:**

```groovy
class Outer {
    def nested() {
        def closure = {
            def inner = {
                println "this: " + this.class.simpleName    // Outer
                println "owner: " + owner.class.simpleName  // Outer$_nested_closure1 (замыкание выше)
                println "delegate: " + delegate.class.simpleName // То же, что owner
            }
            inner()
        }
        closure()
    }
}
new Outer().nested()

```

**2. Зачем нужен delegate?** 

Это главный инструмент для создания красивого кода. Вы можете «подменить» объект, к которому обращается замыкание.

Представь, что у тебя есть класс настроек в JMeter. Вместо того чтобы писать `config.timeout = 500`, ты хочешь написать просто `timeout = 500` внутри блока.

**Пример смены делегата:**

```groovy
def config = [timeout: 0, url: ""]
def script = {
    timeout = 1000  // Мы не пишем config.timeout
    url = "https://google.com"
}

script.delegate = config
script()

println config // [timeout:1000, url:https://google.com]

```

**3. Стратегии разрешения (Resolve Strategies)**

Когда в замыкании вызывается метод или переменная, Groovy должен решить: искать сначала в `owner` или в `delegate`? За это отвечает свойство `resolveStrategy`.

| Стратегия | Описание |
| --- | --- |
| **Closure.OWNER_FIRST** | (По умолчанию). Сначала ищем в `owner`, если там нет — идем в `delegate`. |
| **Closure.DELEGATE_FIRST** | Сначала ищем в `delegate`, если там нет — в `owner`. Идеально для DSL. |
| **Closure.OWNER_ONLY** | Игнорируем делегата полностью. |
| **Closure.DELEGATE_ONLY** | Игнорируем владельца (owner) полностью. |
| **Closure.TO_SELF** | Ищем только внутри полей самого объекта Closure (редко используется). |

**Пример с конфликтом имен:**

```groovy
class Person { String name = "Delegate Name" }
def name = "Owner Name"

def cl = { println name }

cl.delegate = new Person()
cl.resolveStrategy = Closure.DELEGATE_FIRST

cl() // Выведет: "Delegate Name", так как мы сменили приоритет

```

**4. Итог для конспекта**

* **Scope** определяется тем, где физически написан код (`this`, `owner`).
* **Delegation** — это динамическая возможность перенаправить вызовы на другой объект.
* **Использование:** В нагрузочном тестировании (JMeter) это позволяет писать лаконичные скрипты, где методы `sampler` или `vars` доступны «напрямую» в скрипте благодаря правильно настроенному делегату.

[🔄 К содержанию - главы](#closures-глава)    
[🔼 К содержанию](#content)    

---

## 🟠 Управление доступом и модификаторы <a id="access-modifiers"></a>

### Public, Private, Protected <a id="public-private-protected"></a>

В Groovy есть важное правило: если вы не указали модификатор доступа, объект считается **public** (но с нюансами для полей классов).

**1. Сравнение модификаторов доступа**

| Модификатор | Видимость внутри класса | Видимость в подклассах (наследование) | Видимость в том же пакете | Видимость везде (world) | Особенности в Groovy |
| --- | --- | --- | --- | --- | --- |
| **public** | ✅ | ✅ | ✅ | ✅ | **Дефолтный** уровень для методов и классов. Писать `public` необязательно. |
| **protected** | ✅ | ✅ | ✅ | ❌ | Работает так же, как в Java: доступ для наследников и внутри пакета. |
| **private** | ✅ | ❌ | ❌ | ❌ | **Внимание:** В динамическом режиме Groovy часто позволяет обойти private (через метапрограммирование). |
| **@PackageScope** | ✅ | ❌ | ✅ | ❌ | В Groovy нет "default" (package-private) через пустое место. Нужно использовать эту аннотацию. |

**2. Разница между Полем (Field) и Свойством (Property)**

Это ключевой момент. В зависимости от того, указали ли вы модификатор, Groovy по-разному обрабатывает переменную.

| Синтаксис | Тип сущности | Что генерирует Groovy "под капотом" | Доступ |
| --- | --- | --- | --- |
| `String name` | **Property** | Генерирует private поле + **public getter и setter**. | Доступ через `obj.name` (вызывает геттер). |
| `public String name` | **Field** | Обычное публичное поле (как в Java). | Прямой доступ к полю. |
| `private String name` | **Field** | Приватное поле. Геттеры/сеттеры **не** создаются. | Доступ только внутри класса (формально). |

**3. Уровни доступа к различным элементам** 

| Элемент | Модификатор по умолчанию | Результат |
| --- | --- | --- |
| **Класс** | `public` | Класс доступен из любой точки проекта. |
| **Метод** | `public` | Метод доступен всем. `def sayHi() {}` — это публичный метод. |
| **Поле класса** | `Property` | Создаются неявные методы доступа (get/set). |
| **Локальная переменная** | `—` | Видна только в блоке кода (методе/цикле), где объявлена. |

**4. Исключения и "динамическая лазейка"**

Groovy — динамический язык. Даже если вы пометили метод как `private`, технически к нему можно обратиться через `invokedynamic` или напрямую через `object.metaClass`. Однако в нагрузочных скриптах (JMeter) лучше придерживаться стандартных правил инкапсуляции.

**Пример инкапсуляции "по-грувовому":** 

```groovy
class User {
    String name          // Public Property (авто-геттер/сеттер)
    private int age      // Private Field (геттера нет)
    protected String id  // Protected Field
    
    def getInfo() { "Name: $name, Age: $age" } // Public метод
}

def u = new User(name: "Ivan") // Работает через неявный конструктор и сеттер
u.name = "Dmitry"              // Вызывает setName("Dmitry")
// u.age = 25                  // Ошибка (если не внутри класса)

```

[🔄 К содержанию - главы](#access-modifiers-глава)    
[🔼 К содержанию](#content)   

---

### Static, Final и Immutable <a id="static-final-immutable"></a>

**1. Ключевые слова: Static и Final**

Эти модификаторы работают почти так же, как в Java, но с учетом динамической природы Groovy.

| Модификатор | К чему применяется | Описание | Особенности в Groovy |
| --- | --- | --- | --- |
| **static** | Поля | Переменная принадлежит классу, а не объекту. Общая для всех экземпляров. | Можно обращаться через `Класс.поле` или `экземпляр.поле`. |
|  | Методы | Метод можно вызвать без создания объекта. | Часто используются для утилитных функций. |
|  | Инициализаторы | Блок `static { ... }` выполняется при загрузке класса. | Удобно для сложной настройки статических коллекций. |
| **final** | Переменные | Значение можно присвоить только один раз. | В Groovy `final` переменные часто используются в замыканиях. |
|  | Методы | Запрещает переопределение метода в подклассах. | Помогает зафиксировать логику базового класса. |
|  | Классы | Запрещает наследование от этого класса. | Все методы класса неявно становятся `final`. |

**2. Сравнение обычного и статического доступа**

| Признак | Обычное поле (Instance) | Статическое поле (Static) |
| --- | --- | --- |
| **Хранение** | В куче (Heap) вместе с объектом. | В Metaspace (привязано к классу). |
| **Жизненный цикл** | Живет, пока жив объект. | Живет, пока загружен класс. |
| **Доступ к `this**` | Доступен. | **Недоступен** (статический контекст не знает об объекте). |

**3. Аннотация @Immutable (Неизменяемость)**

В Groovy есть мощная аннотация `@Immutable`, которая делает класс полностью неизменяемым. Это критически важно для многопоточности и нагрузочного тестирования, так как такие объекты потокобезопасны по определению.

| Что делает @Immutable | Результат |
| --- | --- |
| **Поля становятся final** | После создания объекта значения полей нельзя изменить. |
| **Удаляются сеттеры** | Попытка вызвать `setX()` приведет к исключению. |
| **Копирование коллекций** | Если поле — `List` или `Map`, Groovy создаст их защищенную копию. |
| **Генерация методов** | Автоматически создаются корректные `equals()`, `hashCode()` и `toString()`. |
| **Конструктор** | Создается конструктор, принимающий все параметры по порядку или в виде Map. |

**Пример кода:**

```groovy
import groovy.transform.Immutable

@Immutable
class Point {
    double x, y
}

def p1 = new Point(x: 10, y: 20)
// p1.x = 30 // Ошибка: ReadOnlyPropertyException

```

**4. Итоговая таблица: когда что выбирать?**

| Ваша цель | Используйте |
| --- | --- |
| Создать константу | `static final String CONST = "value"` |
| Сделать переменную, которую нельзя менять | `final def x = 10` |
| Счетчик созданных объектов | `static int counter = 0` |
| Создать объект-значение (DTO), который нельзя повредить | `@Immutable class UserDTO { ... }` |

**5. Важный нюанс для нагрузочного тестирования (JMeter)**

При использовании `static` в скриптах JMeter (например, в JSR223 Sampler) будьте осторожны: статические переменные сохраняются между итерациями и потоками, так как Groovy скрипты часто кэшируются. Это может привести к утечкам памяти или неверным данным, если вы рассчитываете на «чистое» состояние в начале каждого теста.

[🔄 К содержанию - главы](#access-modifiers-глава)  
[🔼 К содержанию](#content)  

---

### Properties и Getter/Setter <a id="properties-getter-setter"></a>

В Groovy любое поле, объявленное без модификатора доступа (или с модификатором, но без `private`), автоматически становится **свойством (Property)**.

**1. Механика свойств**

Когда вы объявляете свойство, Groovy автоматически генерирует для него "под капотом" следующие элементы:

| Компонент | Что генерируется автоматически |
| --- | --- |
| **Поле** | Закрытое поле (`private field`). |
| **Геттер** | Публичный метод `getXxx()`. |
| **Сеттер** | Публичный метод `setXxx(value)`. |

**2. Сравнение доступа к данным**

В Groovy обращение через точку (`obj.name`) — это не прямой доступ к полю, а вызов соответствующего метода.

| Действие в коде | Что происходит на самом деле | Пример |
| --- | --- | --- |
| **Чтение:** `val = user.name` | Вызов `user.getName()` | `println user.name` |
| **Запись:** `user.name = "Bob"` | Вызов `user.setName("Bob")` | `user.name = 'Alice'` |
| **Прямой доступ** | Обращение к полю в обход методов | `user.@name` (использовать с осторожностью) |

**3. Управление генерацией (Read-only и Custom)**

Вы можете легко контролировать, какие методы будут созданы.

| Задача | Решение | Результат |
| --- | --- | --- |
| **Только чтение** | Объявить поле как `final`. | Сгенерируется только `get`, сеттера не будет. |
| **Своя логика** | Написать свой `get` или `set`. | Groovy не будет генерировать стандартный, а использует ваш. |
| **Скрыть доступ** | Использовать `private`. | Поле перестает быть свойством, методы не генерируются. |

**4. Преимущества свойств в Groovy**

| Преимущество | Описание |
| --- | --- |
| **Чистый код** | Класс из 5 полей занимает 5 строк вместо 50. |
| **Uniform Access** | Код выглядит одинаково, используете вы простое поле или сложную логику в геттере. |
| **Интерполяция** | Свойства легко вставлять в GString: `"${user.name}"`. |
| **Безопасность** | Даже если вы обращаетесь к свойству как к полю, инкапсуляция сохраняется (всегда идет через метод). |

**5. Пример реализации**

```groovy
class Student {
    String name                  // Property: есть get и set
    final String university = "MIT" // Read-only Property: только get
    private int grade = 5        // Field: доступа извне нет
    
    // Кастомный сеттер для валидации
    void setName(String name) {
        println "Меняем имя на $name"
        this.name = name.toUpperCase()
    }
}

def s = new Student()
s.name = "ivan"       // Выведет лог и сохранит "IVAN"
println s.university  // MIT
// s.university = "Oxford" // Ошибка (ReadOnlyPropertyException)

```

[🔄 К содержанию - главы](#access-modifiers-глава)  
[🔼 К содержанию](#content)  

---

## ⚡ Операторы и конструкции управления <a id="operators"></a>

### Арифметические и логические операторы <a id="арифметические-логические"></a>

**1. Арифметические операторы**

Groovy поддерживает все стандартные арифметические операции, но добавляет несколько удобных синтаксических упрощений.

| Оператор | Назначение | Пример | Результат | Примечание |
|:--------:|:-----------|:--------|:----------|:-----------|
| `+` | Сложение | `5 + 3` | `8` | Работает и со строками (`"Hello " + "World"`) |
| `-` | Вычитание | `10 - 4` | `6` | |
| `*` | Умножение | `6 * 7` | `42` | Работает со строками (`"Ha" * 3` → `"HaHaHa"`) |
| `/` | Деление | `10 / 3` | `3.3333333333` | Результат всегда `BigDecimal` |
| `%` | Остаток (модуль) | `10 % 3` | `1` | |
| `**` | Возведение в степень | `2 ** 3` | `8` | Специфичный для Groovy оператор |
| `++` | Инкремент | `x = 1; x++` | `2` | Постфиксная форма |
| `--` | Декремент | `y = 5; y--` | `4` | Префиксная форма работает аналогично |

**2. Операторы сравнения**

Операторы сравнения в Groovy похожи на Java, но есть ключевое отличие в работе `==`.

| Оператор | Назначение | Пример | Результат | Отличие от Java |
|:--------:|:-----------|:--------|:----------|:----------------|
| `==` | Равенство значений | `"abc" == new String("abc")` | `true` | В Java сравнивает ссылки, в Groovy — значения (вызывает `.equals()`) |
| `!=` | Неравенство | `5 != 6` | `true` | Аналогично `==` |
| `===` | Ссылочное равенство | `a === b` | `false` | Как `==` в Java (сравнивает, указывают ли на один объект) |
| `!==` | Ссылочное неравенство | `a !== b` | `true` | Проверка, что это разные объекты |
| `<` | Меньше | `3 < 5` | `true` | |
| `<=` | Меньше или равно | `5 <= 5` | `true` | |
| `>` | Больше | `7 > 2` | `true` | |
| `>=` | Больше или равно | `4 >= 6` | `false` | |
| `<=>` | Spaceship (космический корабль) | `5 <=> 3` | `1` | **Groovy-only.** Возвращает `-1` (если левый < правый), `0` (равны), `1` (левый > правый). Полезно для сортировки. |

```groovy
// Наглядная разница между == и ===
def str1 = "hello"
def str2 = new String("hello")

println str1 == str2   // true (значения равны)
println str1 === str2  // false (разные объекты)

// Пример использования <=>
def list = [3, 1, 4, 2]
list.sort { a, b -> a <=> b }  // [1, 2, 3, 4]
```

**3. Логические операторы**

Используются для работы с булевыми значениями и поддерживают *short-circuit evaluation* (ленивое вычисление).

| Оператор | Назначение | Пример | Результат | Правило |
|:--------:|:-----------|:--------|:----------|:---------|
| `&&` | Логическое **И** | `true && false` | `false` | Возвращает `true`, только если оба операнда истинны |
| `\|\|` | Логическое **ИЛИ** | `true \|\| false` | `true` | Возвращает `true`, если хотя бы один операнд истинен |
| `!` | Логическое **НЕ** | `!true` | `false` | Инвертирует значение |
| `&` | Безопасное **И** | `true & можетУпасть()` | *Ошибка* | **НЕ ленивый.** Всегда вычисляет оба операнда. Используется редко. |
| `\|` | Безопасное **ИЛИ** | `true \| можетУпасть()` | *Ошибка* | **НЕ ленивый.** Вычисляет оба операнда. |

**4. Особенности Groovy: Truthy и Falsy (правдивость)**

В Groovy (в отличие от Java) не только `boolean` может быть использован в условиях. Любое выражение имеет свою "правдивость". Это критически важно для лаконичности кода.

| Тип данных | Считается **false** | Считается **true** |
|:-----------|:---------------------|:--------------------|
| **Boolean** | `false` | `true` |
| **String** | `null` или пустая (`""`) | Любая непустая строка (даже `"false"`) |
| **Числа** | `0` | Любое ненулевое число (включая отрицательные) |
| **Коллекции** (List, Map, Set) | `null` или пустая (`[]`, `[:]`) | Любая коллекция с элементами |
| **Объект** | `null` | Любой не-null объект |
| **Iterator / Enumeration** | `null` или если `.hasNext()` → `false` | Если есть следующий элемент |
| **Matcher** (регулярки) | Если не найдено совпадений | Если найдено хотя бы одно совпадение |

**Практический пример Truthy:**
```groovy
def name = ""
def list = [1, 2, 3]

// Вместо громоздких проверок
if (name) {
    println "Имя не пустое"  // Не выполнится, т.к. строка пустая
}

if (list) {
    println "В списке есть элементы" // Выполнится, т.к. список не пуст
}

// Проверка на null и наличие элементов в одну строку
def process(items) {
    if (!items) {
        return "Коллекция пуста или null"
    }
    return items.size()
}
```

**5. Приоритет операторов (от высшего к низшему)**

1. **Постфиксные:** `++`, `--`
2. **Унарные:** `+`, `-`, `!`, `~` (побитовое НЕ)
3. **Степень:** `**`
4. **Мультипликативные:** `*`, `/`, `%`
5. **Аддитивные:** `+`, `-`
6. **Сравнения:** `<`, `<=`, `>`, `>=`, `instanceof`, `as`
7. **Равенства:** `==`, `!=`, `===`, `!==`, `<=>` (spaceship)
8. **Логическое И:** `&&`, `&`
9. **Логическое ИЛИ:** `||`, `|`
10. **Тернарный:** `? :`
11. **Присваивание:** `=`, `+=`, `-=`, `*=`, `/=`, `%=`, `**=`

[🔄 К содержанию - главы](#operators-глава)  
[🔼 К содержанию](#content)  

---

### Условные конструкции: if, switch <a id="условные"></a>

**1. Конструкция if / else**

В Groovy `if` работает так же, как в Java, но использует правила **Groovy Truth** (правдивости), что позволяет писать более лаконичные условия.

| Синтаксис | Описание | Пример |
|:----------|:---------|:--------|
| `if (условие) { ... }` | Выполняется, если условие истинно | `if (user) { println user.name }` |
| `if (условие) { ... } else { ... }` | Выполняет один из блоков | `if (score >= 60) { "Pass" } else { "Fail" }` |
| `if (условие1) { ... } else if (условие2) { ... } else { ... }` | Множественный выбор | `if (x > 0) { "positive" } else if (x < 0) { "negative" } else { "zero" }` |

**Ключевая особенность**: Благодаря **Groovy Truth**, в условии можно писать:

```groovy
def list = []
def str = ""
def num = 0
def obj = null

if (list) { /* не выполнится, список пуст */ }
if (str) { /* не выполнится, строка пуста */ }
if (num) { /* не выполнится, число 0 */ }
if (obj) { /* не выполнится, объект null */ }
```

**2. Тернарный оператор и Elvis**

Groovy расширяет стандартный тернарный оператор, делая код еще короче.

| Оператор | Синтаксис | Описание | Пример |
|:---------|:----------|:---------|:--------|
| **Тернарный** | `условие ? значение1 : значение2` | Классический выбор из двух вариантов | `def status = age >= 18 ? "adult" : "minor"` |
| **Elvis** | `выражение ?: значениеПоУмолчанию` | Если слева **truthy** — возвращает его, иначе — значение справа | `def name = inputName ?: "Guest"` |

**Разница между тернарным и Elvis:**

```groovy
// Тернарный оператор (нужно явно повторять переменную)
def displayName = name != null ? name : "Anonymous"

// Elvis (короткое замыкание на null/пустоте)
def displayName = name ?: "Anonymous"  
// Работает, потому что null и пустая строка — "falsy"

// Другой пример с дефолтными значениями
def timeout = config.timeout ?: 3000  // Если не задано, то 3000 мс
```

**3. Конструкция switch (мощь Groovy)**

`switch` в Groovy гораздо мощнее, чем в Java. Он может работать с любым типом объекта, а в `case` можно использовать не только константы, но и диапазоны, коллекции, замыкания и регулярные выражения.

| Тип `case` | Что проверяет | Пример |
|:-----------|:--------------|:--------|
| **Значение** | Равенство (`==`) | `case 42:` |
| **Диапазон (Range)** | Вхождение в диапазон (`in`) | `case 18..65:` |
| **Коллекция (List/Set)** | Вхождение в коллекцию (`in`) | `case ['Y', 'N']:` |
| **Тип класса** | Проверка типа (`instanceof`) | `case Integer:` |
| **Регулярное выражение** | Совпадение с паттерном (`==~`) | `case ~/\d+/:` |
| **Замыкание (Closure)** | Вызов замыкания (truthy результата) | `case { it % 2 == 0 }:` |

**Синтаксис и пример:** 

```groovy
def evaluate(value) {
    switch (value) {
        case 0:
            return "Ноль"
            
        case 1..10:
            return "Маленькое число"
            
        case 11..100:
            return "Среднее число"
            
        case [101, 200, 500]:  // Конкретные значения в списке
            return "Особый код"
            
        case Integer:
            return "Целое число больше 100"
            
        case ~/^[A-Z]+$/:  // Регулярка: только заглавные буквы
            return "Только заглавные"
            
        case { it instanceof String && it.length() > 10 }:
            return "Длинная строка"
            
        case String:
            return "Обычная строка"
            
        default:
            return "Неизвестный тип: ${value.class.name}"
    }
}

// Проверяем
println evaluate(5)        // Маленькое число
println evaluate(50)       // Среднее число
println evaluate(200)      // Особый код
println evaluate(1000)     // Целое число больше 100
println evaluate("HELLO")  // Только заглавные
println evaluate("hello")  // Обычная строка
println evaluate([1,2,3])  // Неизвестный тип: ArrayList
```

**4. Сравнение if и switch**

| Критерий | `if` | `switch` |
|:---------|:-----|:---------|
| **Гибкость** | Любое булево выражение | Проверка одного выражения на разные условия |
| **Читаемость** | Хорошо для 1-2 условий | Отлично для множества вариантов |
| **Производительность** | Обычно быстрее для простых проверок | Оптимизируется JVM для констант |
| **Типы условий** | Только `boolean` | Любые типы + мощные `case` |
| **Сложные проверки** | Любая логика | Только через замыкания в `case` |

**5. Идиоматический Groovy: switch с замыканиями**

```groovy
def processPayment(method) {
    switch (method.type) {
        case { it.isCreditCard() }:
            return handleCreditCard(method)
            
        case { it.isPayPal() }:
            return handlePayPal(method)
            
        case { it.amount > 10000 }:
            logLargePayment(method)
            // Проваливаемся дальше (fall through)
            
        case { it.isCash() }:
            return handleCash(method)
            
        default:
            throw new IllegalArgumentException("Неизвестный метод оплаты")
    }
}
```

**6. Важное замечание о fall-through**

В Groovy, как и в Java, после выполнения `case` без `break` или `return` происходит "проваливание" (fall-through) к следующему `case`. Но Groovy позволяет использовать `return` внутри `case`, что часто удобнее.

```groovy
// Без break - осторожно!
def test(x) {
    switch (x) {
        case 1:
            println "Один"
            // Провалится к следующему!
        case 2:
            println "Два"
            break
        default:
            println "Другое"
    }
}
test(1) // Выведет "Один" и "Два" (провал)
```

[🔄 К содержанию - главы](#operators-глава)  
[🔼 К содержанию](#content)  

---

### Циклы: for, while, each <a id="циклы"></a>

**1. Традиционные циклы (Java-стиль)**

Groovy поддерживает классические циклы `while` и `for` в стиле Java, но добавляет свои мощные итерационные возможности.

| Тип цикла | Синтаксис | Когда использовать | Пример |
|:----------|:----------|:-------------------|:--------|
| **while** | `while (условие) { ... }` | Когда количество итераций неизвестно заранее | `while (queue.hasNext()) { ... }` |
| **do-while** | `do { ... } while (условие)` | Когда тело должно выполниться хотя бы раз | `do { x = readInput() } while (!x.valid)` |
| **classic for** | `for (i=0; i<10; i++) { ... }` | Когда нужен индекс и точное количество | `for (int i=0; i<list.size(); i++) { ... }` |

```groovy
// while
def count = 0
while (count < 3) {
    println "Итерация: ${count++}"
}

// do-while
def input = ""
do {
    input = getUserInput()  // выполнится хотя бы раз
} while (!input.isValid())

// Классический for
def list = ['a', 'b', 'c']
for (int i = 0; i < list.size(); i++) {
    println "list[$i] = ${list[i]}"
}
```

**2. For-each по коллекциям (Java-стиль)**

Groovy поддерживает Java-синтаксис `for (element : collection)`, но обычно предпочитают более лаконичные методы `each`.

| Синтаксис | Описание | Пример |
|:----------|:---------|:--------|
| `for (element in collection) { ... }` | Итерация по элементам | `for (item in list) { println item }` |
| `for (key in map.keySet()) { ... }` | По ключам Map | `for (k in map.keySet()) { println k }` |
| `for (entry in map) { ... }` | По записям Map | `for (kv in map) { println kv.key + ":" + kv.value }` |

```groovy
def names = ['Alice', 'Bob', 'Charlie']
def ages = [Alice: 25, Bob: 30, Charlie: 35]

// По элементам списка
for (name in names) {
    println "Hello, $name"
}

// По записям Map
for (entry in ages) {
    println "${entry.key} is ${entry.value} years old"
}
```

**3. Groovy-стиль: each и eachWithIndex**

В Groovy принято использовать методы-итераторы, передавая им замыкания. Это лаконичнее и функциональнее.

| Метод | Назначение | Параметры замыкания | Пример |
|:------|:-----------|:-------------------|:--------|
| **`each`** | Итерация по элементам | `{ элемент → }` | `list.each { println it }` |
| **`eachWithIndex`** | Итерация с индексом | `{ элемент, индекс → }` | `list.eachWithIndex { item, i → println "$i: $item" }` |
| **`reverseEach`** | Обратная итерация | `{ элемент → }` | `list.reverseEach { println it }` |

```groovy
def fruits = ['apple', 'banana', 'orange']

// each (с неявным it)
fruits.each { println "I like $it" }

// each (с явным параметром)
fruits.each { fruit -> println "I like $fruit" }

// eachWithIndex
fruits.eachWithIndex { fruit, i ->
    println "$i. $fruit"
}

// Для Map
def capitals = [France: 'Paris', Italy: 'Rome', Spain: 'Madrid']
capitals.each { country, city ->
    println "The capital of $country is $city"
}
```

**4. Итерация по диапазонам (Range)**

Диапазоны — это "гражданские" объекты в Groovy, которые можно итерировать напрямую.

| Способ | Синтаксис | Пример |
|:-------|:----------|:--------|
| **for-in с Range** | `for (i in 1..5) { ... }` | `for (i in 1..3) { println "Раз: $i" }` |
| **each с Range** | `(1..5).each { ... }` | `(1..5).each { println "Квадрат $it = ${it*it}" }` |
| **step** | `range.step(2) { ... }` | `(0..10).step(2) { println "Четное: $it" }` |

```groovy
// Классический for с шагом
for (i in 0..10 step 2) {
    println i  // 0,2,4,6,8,10
}

// each с диапазоном символов
('a'..'f').each { println "Буква: $it" }

// step для сложной логики
(1..100).step(10) { num ->
    println "Десяток: $num"  // 1,11,21,...,91
}
```

**5. Управление циклами: break, continue, return**

| Оператор | Действие | Применимость | Пример |
|:---------|:---------|:-------------|:--------|
| **`break`** | Полный выход из цикла | Любые циклы | `for (x in list) { if (x == 'stop') break }` |
| **`continue`** | Переход к следующей итерации | Любые циклы | `for (x in list) { if (x == null) continue }` |
| **`return`** | Выход из метода (не только цикла) | В методах | `def find(list) { list.each { if (it) return it } }` |

**Важное отличие:** В замыканиях `return` выходит **только из замыкания**, а не из внешнего метода. Для выхода из внешнего метода нужно использовать `break` с меткой.

```groovy
// break и continue работают как обычно  
def numbers = [1,2,3,4,5,6]
for (num in numbers) {
    if (num % 2 == 0) continue    // пропускаем четные
    if (num > 4) break             // останавливаем после 5
    println num                    // выведет: 1,3
}

// Метки для вложенных циклов
outer: for (i in 1..3) {
    for (j in 1..3) {
        if (i * j > 4) break outer
        println "$i * $j = ${i * j}"
    }
}
// Выведет: 1*1=1, 1*2=2, 1*3=3, 2*1=2, 2*2=4 и останов
```

**6. Сравнение производительности и стиля**

| Метод | Производительность | Читаемость | Когда использовать |
|:------|:-------------------|:-----------|:-------------------|
| **classic for** | Высокая | Средняя | Точные индексы, старые привычки |
| **for-in** | Высокая | Хорошая | Простая итерация по коллекции |
| **each** | Средняя | Отличная | Идиоматичный Groovy-код, цепочки методов |
| **eachWithIndex** | Средняя | Хорошая | Когда нужен и индекс, и элемент |

**7. Идиоматические примеры для JMeter/нагрузочного тестирования**

```groovy
// Генерация тестовых данных
def users = []
(1..100).each { id ->
    users << [
        id: id,
        name: "User_${id}",
        email: "user${id}@test.com"
    ]
}

// Парсинг CSV-данных (если есть список строк)
def csvLines = ['id,name', '1,Alice', '2,Bob']
csvLines.each { line ->
    if (line.startsWith('id')) return  // пропускаем заголовок
    def parts = line.split(',')
    println "User ${parts[0]}: ${parts[1]}"
}

// Пакетная обработка с прогрессом
def items = (1..1000).toList()
items.eachWithIndex { item, idx ->
    if (idx % 100 == 0) {
        println "Обработано $idx из ${items.size()}"
    }
    // ... обработка item
}
```

[🔄 К содержанию - главы](#operators-глава)  
[🔼 К содержанию](#content)  

---

### Elvis, Safe Navigation и Spread-операторы <a id="elvis-safe"></a>

**1. Оператор безопасной навигации (Safe Navigation) `?.`**

Этот оператор спасает от `NullPointerException` при обращении к методам или свойствам потенциально `null` объектов. Если объект слева — `null`, оператор просто возвращает `null`, не вызывая метод/свойство.

| Синтаксис | Что делает | Эквивалентный Java-код |
|:----------|:-----------|:----------------------|
| `user?.name` | Вернет `user.name`, если `user != null`, иначе `null` | `user != null ? user.name : null` |
| `list?.size()` | Вернет размер списка или `null` | `list != null ? list.size() : null` |
| `obj?.method()?.property` | Безопасная цепочка вызовов | Цепочка вложенных `if (obj != null)` |

```groovy
def user = null
def city = user?.address?.city  // Безопасно: вернет null, а не NPE

def users = ['Alice', 'Bob']
println users?.size()  // 2

users = null
println users?.size()  // null (не 0, а именно null!)

// Смешиваем с Elvis для дефолтных значений
def timeout = config?.timeout ?: 5000  // Если config или timeout null → 5000
```

**2. Оператор Elvis (Elvis Operator) `?:`**

Назван так, потому что похож на прическу Элвиса Пресли. Используется для предоставления значения по умолчанию, когда выражение слева "falsy" (null, пустая строка, 0 и т.д. по правилам Groovy Truth).

| Синтаксис | Что делает | Пример |
|:----------|:-----------|:--------|
| `x ?: y` | Если `x` **truthy** → возвращает `x`, иначе возвращает `y` | `def name = input ?: "Guest"` |
| `(x ?: y).method()` | Можно использовать в цепочках | `(params.id ?: "0").toInteger()` |

```groovy
// Классический пример: дефолтное имя
def username = session.username ?: "Anonymous"

// С числами (0 считается falsy!)
def count = getCount() ?: 100  // если вернулся 0, возьмем 100

// С коллекциями
def activeUsers = cachedUsers ?: fetchUsersFromDB()

// Цепочка Elvis'ов
def port = systemPort ?: configPort ?: defaultPort ?: 8080

// Внимание: пустая строка тоже falsy!
def text = "" ?: "default"  // вернет "default"
```

**3. Оператор распространения (Spread Operator) `*.`**

Позволяет вызвать метод или получить свойство у **каждого элемента** коллекции, собирая результаты в новую коллекцию.

| Синтаксис | Что делает | Результат | Пример |
|:----------|:-----------|:-----------|:--------|
| `list*.property` | Взять свойство у каждого элемента | Новый `List` | `users*.name` → список имен |
| `list*.method()` | Вызвать метод у каждого | Новый `List` | `strings*.toUpperCase()` |
| `list*.method().*.property` | Цепочка spread-операторов | Цепочка трансформаций | `users*.address*.city` |

```groovy
class Person {
    String name
    int age
    Address address
}

class Address {
    String city
}

def people = [
    new Person(name: 'Alice', age: 25, address: new Address(city: 'NYC')),
    new Person(name: 'Bob', age: 30, address: new Address(city: 'LA')),
    new Person(name: 'Charlie', age: 35)
]

// Получаем все имена
def names = people*.name  // ['Alice', 'Bob', 'Charlie']

// Все возраста
def ages = people*.age     // [25, 30, 35]

// Цепочка: города (у Charlie города нет → null)
def cities = people*.address*.city  // ['NYC', 'LA', null]

// Вызов методов
def upperNames = people*.name*.toUpperCase()  // ['ALICE', 'BOB', 'CHARLIE']

// Смешиваем с безопасной навигацией
def safeCities = people*.address?.city  // безопасно, но spread уже дает null для отсутствующих
```

**4. Оператор распространения для Map (Spread Map) `*.` и `*:`**

В Groovy можно "разворачивать" одну Map внутрь другой.

| Синтаксис | Что делает | Пример |
|:----------|:-----------|:--------|
| `[*:map1, *:map2]` | Слияние двух Map | `def merged = [*:defaults, *:overrides]` |
| `[key: value, *:otherMap]` | Добавление ключей из другой Map | `[name: 'test', *:configMap]` |

```groovy
def defaults = [timeout: 1000, retries: 3]
def overrides = [timeout: 5000, debug: true]

// Слияние с приоритетом overrides (позже перезаписывает)
def config = [*:defaults, *:overrides]  // [timeout:5000, retries:3, debug:true]

// Добавление в существующую Map
def base = [id: 123]
def extended = [*:base, type: 'user', active: true]  // [id:123, type:'user', active:true]
```

**5. Оператор распространения для аргументов метода (Spread Arguments) `*`**

Позволяет "развернуть" список в аргументы метода, когда метод ожидает переменное число аргументов.

| Синтаксис | Что делает | Пример |
|:----------|:-----------|:--------|
| `method(*list)` | Передать элементы списка как отдельные аргументы | `def nums = [1,2,3]; sum(*nums)` |
| `method(*array)` | То же для массивов | `int[] arr = [1,2,3]; sum(*arr)` |

```groovy
def sum(int a, int b, int c) { a + b + c }

def numbers = [10, 20, 30]
println sum(*numbers)  // 60 (эквивалент sum(10,20,30))

def range = 1..3
println sum(*range)    // 6 (1+2+3)

// Смешанные аргументы
def format(String template, String... args) { template.format(args) }
def params = ['Alice', 25]
println format('Name: %s, Age: %d', *params)  // Name: Alice, Age: 25
```

**6. Сравнительная таблица операторов**

| Оператор | Название | Назначение | Возврат при `null` |
|:--------:|:---------|:-----------|:-------------------|
| `?.` | Safe Navigation | Безопасный вызов метода/свойства | `null` |
| `?:` | Elvis | Значение по умолчанию | Значение справа (если слева falsy) |
| `*.` | Spread | Вызов метода для всех элементов | `null` (если коллекция `null`) |
| `*:` | Spread Map | Слияние Map | Ошибка (если Map `null`) |
| `*` | Spread Arg | Разворачивание списка в аргументы | Ошибка (если список `null`) |

**7. Комбо-примеры для нагрузочного тестирования (JMeter)**

```groovy
// Безопасное чтение переменных JMeter
def userId = vars?.get('userId') ?: "default_${UUID.randomUUID()}"
def timeout = props?.get('timeout')?.toInteger() ?: 5000

// Обработка списка сэмплеров
def samples = ctx?.getPreviousResult()?.getSamples() ?: []
def responseTimes = samples*.getTime()  // список времен ответа
def avgTime = responseTimes.sum() ?: 0 / (responseTimes.size() ?: 1)

// Генерация JSON из данных
def userData = [
    id: userId,
    tags: ['premium', 'active'],
    metadata: [*:defaultMetadata, *:customMetadata]  // слияние метаданных
]

// Безопасная цепочка
def city = vars?.getObject('user')?.address?.city ?: 'Unknown'
```

**8. Важные нюансы**

| Оператор | Подводный камень | Пример проблемы |
|:---------|:-----------------|:----------------|
| `?.` | Возвращает `null`, а не пустую коллекцию | `list?.size()` может вернуть `null`, а не 0 |
| `?:` | 0 и пустая строка считаются falsy | `count ?: 100` заменит 0 на 100 (может быть неожиданно) |
| `*.` | Создает новый список каждый раз | В больших циклах может создавать мусор для GC |
| `*` | Не работает с `null` | `sum(*null)` бросит исключение |

```groovy
// Как обойти нюансы
def safeSize = list?.size() ?: 0  // теперь всегда число
def safeCount = (count != null) ? count : 100  // если 0 должен остаться 0
def safeSpread = list ? list*.property : []    // защита от null
```

[🔄 К содержанию - главы](#operators-глава)  
[🔼 К содержанию](#content)  

---

## ❌ Исключения и обработка ошибок <a id="exceptions"></a>

### Типы исключений в Groovy <a id="типы-исключений"></a>

**1. Иерархия исключений**

Groovy полностью наследует иерархию исключений Java, но добавляет несколько своих типов и важное отличие: **проверяемые исключения не требуют обязательной обработки**.

| Уровень | Класс исключения | Описание | Проверяемое? |
|:-------:|:-----------------|:---------|:-------------|
| **Верхний** | `Throwable` | Все, что можно "бросить" | — |
| ├─ **Ошибки** | `Error` | Критические проблемы JVM (обычно не ловим) | Нет |
| │ ├─ | `OutOfMemoryError` | Закончилась память | Нет |
| │ ├─ | `StackOverflowError` | Слишком глубокая рекурсия | Нет |
| │ └─ | `NoClassDefFoundError` | Класс не найден при загрузке | Нет |
| └─ **Исключения** | `Exception` | Проблемы, которые можно обработать | — |
| ├─ **Runtime** | `RuntimeException` | Ошибки времени выполнения | **Нет** |
| │ ├─ | `NullPointerException` | Обращение к null | Нет |
| │ ├─ | `IllegalArgumentException` | Неверный аргумент | Нет |
| │ ├─ | `IndexOutOfBoundsException` | Выход за границы | Нет |
| │ ├─ | `ClassCastException` | Ошибка приведения типа | Нет |
| │ └─ | `ArithmeticException` | Арифметическая ошибка (/0) | Нет |
| └─ **Проверяемые** | `Exception` (кроме RuntimeException) | Должны быть обработаны | **Да (в Java)** |

**2. Ключевое отличие Groovy от Java**

| Характеристика | Java | Groovy |
|:---------------|:-----|:--------|
| **Проверяемые исключения** | Требуют `try-catch` или `throws` | **Не требуют** обработки |
| **Код с IOException** | `try { ... } catch (IOException e) { ... }` | Можно просто написать код, компилятор не заставит ловить |
| **Философия** | Безопасность на этапе компиляции | Удобство и краткость |

```groovy
// В Java это не скомпилируется без try-catch
// В Groovy - работает!
def text = new File('/tmp/test.txt').text  // если файла нет - будет исключение в рантайме

// Но ловить все равно нужно, если хотим обработать
try {
    def data = new URL('http://example.com').text
} catch (IOException e) {
    println "Ошибка сети: ${e.message}"
}
```

**3. Специфичные для Groovy исключения** 

Groovy добавляет свои типы исключений, которые можно встретить при использовании динамических возможностей языка.

| Исключение | Когда возникает | Пример |
|:-----------|:-----------------|:--------|
| `MissingMethodException` | Вызов несуществующего метода | `"string".someUnknownMethod()` |
| `MissingPropertyException` | Доступ к несуществующему свойству | `def map = [:]; map.unknownKey` |
| `GroovyCastException` | Ошибка приведения типов | `(Integer) "not a number"` |
| `MultipleCompilationErrorsException` | Ошибки компиляции скрипта | Синтаксические ошибки в скрипте |
| `ClosureCreationException` | Ошибка создания замыкания | Неверный синтаксис замыкания |
| `ReadOnlyPropertyException` | Попытка изменить read-only свойство | Изменение свойства `@Immutable` класса |

```groovy
// Примеры специфичных исключений
def map = [name: 'Alice']

try {
    println map.age  // нет такого ключа
} catch (MissingPropertyException e) {
    println "Свойство не найдено: ${e.property}"
}

try {
    def num = (Integer) "abc"
} catch (GroovyCastException e) {
    println "Нельзя преобразовать строку в число"
}
```

**4. Исключения в динамическом коде**

Благодаря метапрограммированию, в Groovy могут возникать исключения, связанные с динамическим поведением.

| Исключение | Описание | Типичный сценарий |
|:-----------|:---------|:-------------------|
| `GroovyRuntimeException` | Общее исключение времени выполнения | Проблемы с метапрограммированием |
| `IllegalAccessError` | Попытка доступа к приватному методу через метапрограммирование | `metaClass.getMetaMethod('privateMethod').invoke(obj)` |
| `StackOverflowError` | Бесконечная рекурсия в замыканиях | Замыкание, вызывающее само себя без условия выхода |

**5. Сравнение обработки исключений в Java и Groovy**

| Ситуация | Java | Groovy |
|:---------|:-----|:--------|
| **Чтение файла** | `try-catch-finally` обязателен | Можно без `try`, исключение упадет выше |
| **Парсинг числа** | `try { Integer.parseInt(s) } catch (NumberFormatException e)` | То же самое, но `NumberFormatException` непроверяемое |
| **Работа с сетью** | Обязательно ловить `IOException` | Можно не ловить (но лучше ловить) |
| **Свой синтаксис** | Только стандартный | Можно использовать `withStream { ... }` (авто-закрытие) |

**6. Практические рекомендации для JMeter/Groovy скриптов**

| Тип исключения | Как обрабатывать | Почему важно |
|:---------------|:-----------------|:-------------|
| `MissingPropertyException` | Проверять `vars.get("key") != null` | Переменные JMeter могут отсутствовать |
| `NumberFormatException` | Использовать `?.toInteger() ?: defaultValue` | Парсинг параметров из пользователей |
| `SocketTimeoutException` | Ловить и логировать, retry | Сеть может быть нестабильной |
| `OutOfMemoryError` | **Не ловить!** | Скрипт должен упасть, чтобы обнаружить утечку |
| `Exception` (общее) | Ловить в корне скрипта и логировать | Чтобы тест не падал молча |

```groovy
// Пример безопасного кода для JMeter
try {
    def timeout = vars.get("timeout")?.toInteger() ?: 5000
    def response = httpClient.get("https://api.example.com", timeout)
    
    if (response.status != 200) {
        throw new RuntimeException("HTTP ${response.status}: ${response.body}")
    }
    
    SampleResult.setSuccessful(true)
    SampleResult.setResponseData(response.body.bytes)
    
} catch (SocketTimeoutException e) {
    SampleResult.setSuccessful(false)
    SampleResult.setResponseMessage("Timeout: ${e.message}")
    log.warn("Таймаут запроса", e)
    
} catch (NumberFormatException e) {
    SampleResult.setSuccessful(false)
    SampleResult.setResponseMessage("Неверный формат timeout")
    
} catch (Exception e) {
    SampleResult.setSuccessful(false)
    SampleResult.setResponseMessage("Ошибка: ${e.getClass().simpleName}")
    log.error("Неожиданная ошибка в скрипте", e)
}
```

**7. Таблица: Когда какое исключение ловить**

| Ситуация | Какое исключение может возникнуть | Нужно ли ловить |
|:---------|:-----------------------------------|:----------------|
| Деление на ноль | `ArithmeticException` | Да, если данные приходят от пользователя |
| Парсинг числа | `NumberFormatException` | **Обязательно** |
| Доступ к null | `NullPointerException` | Использовать `?.` вместо `try-catch` |
| Чтение файла | `FileNotFoundException`, `IOException` | Да, если файл может отсутствовать |
| Запись в файл | `IOException`, `SecurityException` | Да |
| HTTP запрос | `SocketTimeoutException`, `UnknownHostException` | **Обязательно** в нагрузочном тесте |
| Преобразование типов | `GroovyCastException` | Проверять типы до преобразования |
| Рефлексия/метапрограммирование | `MissingMethodException` | Проверять `respondsTo()` или `hasProperty()` |

**8. Итог: Особенности исключений в Groovy**

| Особенность | Описание | Влияние на код |
|:------------|:---------|:---------------|
| **Проверяемые ≠ обязательные** | Можно не ловить IOException | Меньше бойлерплейта |
| **Динамические исключения** | Появляются из-за метапрограммирования | Нужно знать API, которое используешь |
| **Truthy в условиях** | Исключение - это объект, он truthy | `if (e)` всегда true, нужно проверять тип |
| **Множественный catch** | Как в Java 7+ | `catch (IOException \| SQLException e)` |
| **try-with-resources** | Есть через `.withCloseable()` | `new FileInputStream(f).withCloseable { ... }` |

[🔄 К содержанию - главы](#exceptions-глава)     
[🔼 К содержанию](#content)   

---

### try-catch-finally <a id="try-catch-finally"></a>

Обработка исключений в Groovy очень похожа на Java, но с некоторыми синтаксическими упрощениями и особенностями, связанными с динамической природой языка. Основная конструкция — `try-catch-finally`.

**1. Базовая структура**

Конструкция состоит из трех блоков, два из которых (`catch` и `finally`) являются опциональными, но хотя бы один из них должен присутствовать после `try`.

| Блок | Обязательность | Назначение |
|:-----|:----------------|:-----------|
| `try` | **Да** | Содержит код, который может выбросить исключение. |
| `catch` | Нет (но нужен либо `catch`, либо `finally`) | Ловит и обрабатывает исключение определенного типа. |
| `finally` | Нет (но нужен либо `catch`, либо `finally`) | Выполняется **всегда** после `try`/`catch`, используется для освобождения ресурсов. |

**2. Синтаксис и пример**

```groovy
try {
    // Код, который может выбросить исключение
    def result = 10 / 0  // Арифметическое исключение
    println "Результат: $result" // Эта строка не выполнится
} catch (ArithmeticException e) {
    // Обработка конкретного исключения
    println "Ошибка: деление на ноль! (${e.message})"
} catch (Exception e) {
    // Обработка любого другого исключения
    println "Произошла ошибка: ${e.getClass().simpleName} - ${e.message}"
} finally {
    // Этот блок выполнится ВСЕГДА
    println "Блок finally: очистка ресурсов"
}

// Вывод:
// Ошибка: деление на ноль! (/ by zero)
// Блок finally: очистка ресурсов
```

**3. Множественные блоки `catch`** 

Как и в Java, вы можете использовать несколько блоков `catch` для обработки разных типов исключений. Важно помнить о порядке: сначала должны идти более конкретные исключения, затем — более общие.

```groovy
try {
    def numbers = [1, 2, 3]
    def value = numbers[5] // Выбросит IndexOutOfBoundsException
    def text = null
    println text.length()  // Этот код уже не выполнится
} catch (IndexOutOfBoundsException e) {
    println "Ошибка индекса: ${e.message}"
} catch (NullPointerException e) {
    println "Ошибка: обращение к null"
} catch (RuntimeException e) {
    // Сюда попадут все остальные RuntimeException
    println "Ошибка выполнения: ${e.message}"
} catch (Exception e) {
    // Сюда попадут все проверяемые исключения
    println "Общая ошибка: ${e.message}"
}
```

**4. Особенности `catch` в Groovy (один блок для нескольких исключений)**

Начиная с Java 7 и в Groovy (который часто идет в ногу с современным Java-синтаксисом), можно перехватывать несколько типов исключений в одном блоке `catch`, используя оператор `|` (pipe).

```groovy
import java.sql.SQLException
import java.net.ConnectException

try {
    // Код, который может выкинуть разные исключения
    def connection = new URL("http://unknown.url").openConnection()
    def sql = Class.forName("com.mysql.jdbc.Driver")
} catch (ConnectException | SQLException | ClassNotFoundException e) {
    // Единая обработка для ошибок сети, БД или отсутствия драйвера
    println "Проблема с подключением или загрузкой: ${e.message}"
    log.error("Сетевая или БД ошибка", e)
}
```

**5. Блок `finally` — гарантия выполнения**

Блок `finally` выполняется всегда, независимо от того, было выброшено исключение или нет. Это идеальное место для закрытия файлов, потоков, соединений с БД или освобождения других ресурсов.

```groovy
def reader
try {
    reader = new FileReader("/tmp/data.txt")
    def line = reader.readLine()
    println "Первая строка: $line"
    // Если здесь произойдет исключение (например, при чтении),
    // reader все равно закроется в finally
} catch (FileNotFoundException e) {
    println "Файл не найден: ${e.message}"
} finally {
    // Этот блок выполнится и после успешного try, и после catch
    if (reader != null) {
        try {
            reader.close()
            println "Ресурс закрыт"
        } catch (IOException e) {
            println "Ошибка при закрытии: ${e.message}"
        }
    }
}
```

**6. Упрощенная работа с ресурсами: `.withCloseable()` и `.withStream()`**

Groovy предлагает более элегантный способ работы с ресурсами, которые нужно закрывать, — метод `withCloseable`. Он автоматически закрывает ресурс после выполнения замыкания, избавляя от необходимости писать `try-catch-finally` вручную.

| Метод | Для кого | Пример |
|:------|:---------|:--------|
| `withCloseable` | Любые классы, реализующие `Closeable` | `new FileInputStream("file.txt").withCloseable { stream -> ... }` |
| `withStream` / `withReader` / `withWriter` | Специализированные методы для I/O | `new File("file.txt").withReader { reader -> ... }` |

```groovy
// Вместо громоздкого try-catch-finally
new File("/tmp/data.txt").withReader { reader ->
    // reader автоматически закроется после выхода из замыкания
    def line = reader.readLine()
    println "Первая строка: $line"
    // Если здесь исключение, reader все равно закроется
} // catch не нужен, но если нужно обработать исключение, то try-catch все равно понадобится снаружи

// Для InputStream
def data = new FileInputStream("/tmp/file.bin").withCloseable { stream ->
    // работаем с stream, он закроется автоматически
    return stream.readAllBytes()
}
```

**7. `try-catch` как выражение (Groovy 3+)**

Начиная с Groovy 3.0, конструкция `try-catch` может возвращать значение, что делает ее похожей на тернарный оператор.

```groovy
def result = try {
    Integer.parseInt("123")
} catch (NumberFormatException e) {
    -1  // Значение по умолчанию при ошибке
}

println result // 123

def result2 = try {
    Integer.parseInt("abc")
} catch (NumberFormatException e) { 
    -1
}

println result2 // -1
```

**8. Сравнение с Java**

| Критерий | Java | Groovy |
|:---------|:-----|:--------|
| **Проверяемые исключения** | Требуют обработки или `throws` | Можно игнорировать, но лучше обрабатывать |
| **Multi-catch** | Да (с Java 7) | Да |
| **try-catch как выражение** | Нет | Да (с Groovy 3) |
| **try-with-resources** | Да (с Java 7) | Да (есть `withCloseable` и I/O-методы) |
| **Обязательность `catch` или `finally`** | Да | Да |

**9. Идиоматичный Groovy-код для JMeter**

В скриптах для нагрузочного тестирования обработка исключений критически важна, чтобы один упавший запрос не остановил весь тест.

```groovy
try {
    // 1. Получаем параметры
    def userId = vars.get("userId")?.toInteger() ?: 1

    // 2. Выполняем HTTP-запрос (например, через HTTP Request sampler)
    //    В JSR223 Sampler результат автоматически попадает в SampleResult
    def response = sampler.sample() // упрощенно

    // 3. Проверяем результат
    if (SampleResult.isSuccessful()) {
        SampleResult.setResponseMessage("OK")
    } else {
        // Логируем неуспешный ответ, но не бросаем исключение
        log.warn("Request failed with code: ${SampleResult.getResponseCode()}")
    }
} catch (NumberFormatException e) {
    // Ошибка в тестовых данных - помечаем сэмпл как неуспешный, но продолжаем тест
    SampleResult.setSuccessful(false)
    SampleResult.setResponseMessage("Invalid userId format")
    log.error("Data error: ", e)
} catch (SocketTimeoutException e) {
    // Таймаут - частая проблема в нагрузке
    SampleResult.setSuccessful(false)
    SampleResult.setResponseMessage("Timeout")
    log.warn("Timeout for userId: ${vars.get('userId')}")
} catch (Exception e) {
    // Любая другая непредвиденная ошибка
    SampleResult.setSuccessful(false)
    SampleResult.setResponseMessage("Script error: ${e.getClass().simpleName}")
    log.error("Unexpected error in script", e)
} finally {
    // Здесь можно, например, инкрементировать счетчик итераций
    println "Обработка пользователя ${vars.get('userId')} завершена"
}
```

**Резюме:** `try-catch-finally` в Groovy работает привычно для Java-разработчика, но добавляет удобства: multi-catch, возможность использовать конструкцию как выражение и встроенные методы для автоматического закрытия ресурсов, что делает код чище и безопаснее.

[🔄 К содержанию - главы](#exceptions-глава)    
[🔼 К содержанию](#content)  

---

### Throw и custom exceptions <a id="throw-custom"></a>

**1. Оператор `throw`: Генерация исключений**

Оператор `throw` используется для явного выброса исключения в программе. В Groovy можно выбросить как стандартные исключения Java, так и свои собственные. Важное отличие от Java: `throw` в Groovy — это не оператор, а **выражение**, что позволяет использовать его в более гибких конструкциях.

| Характеристика | Описание | 
|:---|:---|
| **Синтаксис** | `throw new ExceptionClass("Сообщение об ошибке")` |
| **Тип выражения** | Является выражением (может стоять справа от присваивания, в тернарном операторе) |
| **Возвращаемое значение** | Никогда не возвращает управление (имеет тип `Nothing`) |
| **Что можно бросить** | Любой объект, являющийся подклассом `java.lang.Throwable` |

**Особенности `throw` как выражения:**

Благодаря тому, что `throw` — это выражение, можно писать лаконичный код:

```groovy
// В тернарном операторе
def result = value != null ? value : throw new IllegalArgumentException("value is null")

// В лямбдах и замыканиях
def riskyOperation = { input ->
    input ?: throw new RuntimeException("No input provided")
}
```

**2. Создание пользовательских исключений (Custom Exceptions)**   

Groovy наследует объектную модель Java, поэтому создание своих классов исключений происходит стандартным способом: наследованием от `Exception` (проверяемое) или `RuntimeException` (непроверяемое).

| Тип исключения | Базовый класс | Когда использовать | Требование к обработке |
|:---|:---|:---|:---|
| **Проверяемое (Checked)** | `Exception` (или его подклассы, не наследующие `RuntimeException`) | Ошибка, от которой клиентский код **обязан** оправиться (например, ошибка бизнес-логики, которую можно обработать). | В Java — обязательно. В Groovy — **не обязательно**, но рекомендуется для ясности. |
| **Непроверяемое (Unchecked)** | `RuntimeException` | Ошибка, возникшая из-за состояния программы, которую клиент обычно не может обработать (например, неверный аргумент, нарушение внутренней логики). | Не требуется ни в Java, ни в Groovy. |

**3. Сравнение способов создания кастомных исключений**

Groovy предлагает несколько способов объявления своих исключений, от классического Java-стиля до более лаконичных.

| Способ | Синтаксис | Преимущества | Недостатки |
|:---|:---|:---|:---|
| **Классический класс** | `class MyException extends RuntimeException {`<br>`    MyException(String msg) { super(msg) }`<br>`}` | Полный контроль над конструкторами и логикой. | Многословно. |
| **Компактный класс** | `class MyException extends RuntimeException {}` | Минимально. Базовый конструктор с сообщением доступен. | Нет кастомных конструкторов. |
| **Аннотация `@InheritConstructors`** | `@InheritConstructors`<br>`class MyException extends RuntimeException {}` | **Groovy-стиль.** Автоматически наследует все конструкторы родителя. | Требует импорта аннотации. |
| **Анонимный класс (редко)** | `def ex = new RuntimeException("msg") {}` | Быстро, "на лету". | Нельзя переиспользовать; нет имени типа. |

**4. Сравнение: Пользовательские исключения в Java vs Groovy**

| Критерий | Java | Groovy |
|:---|:---|:---|
| **Минимальный код для класса** | Всегда нужно объявлять конструктор, вызывающий `super()`. | Можно просто написать `class MyEx extends Exception {}` и пользоваться. |
| **Наследование конструкторов** | Требуется явно писать все конструкторы. | **`@InheritConstructors`** — автоматически наследует все конструкторы предка. |
| **Использование в `throw`** | Только оператор. | Выражение (можно использовать в `?:`, `?.` и т.д.). |
| **Типизация исключения в `catch`** | Только по имени класса. | Можно ловить по типу, а можно и по другим признакам (например, по сообщению в `case`). |

**5. Пример аннотации `@InheritConstructors` (Groovy-способ)**   

Это самый идиоматичный способ создания исключений в Groovy.

```groovy
import groovy.transform.InheritConstructors

// Непроверяемое исключение
@InheritConstructors
class ValidationException extends RuntimeException {}

// Проверяемое исключение (формально, в Groovy разница не так критична)
@InheritConstructors
class BusinessException extends Exception {}

// Использование
throw new ValidationException("Имя пользователя не может быть пустым")
throw new BusinessException("Ошибка при обработке платежа")
```

**Резюме:** В Groovy создание исключений максимально упрощено благодаря аннотации `@InheritConstructors`, а оператор `throw` становится гибким выражением, что позволяет писать более выразительный и безопасный код.

[🔄 К содержанию - главы](#exceptions-глава)     
[🔼 К содержанию](#content)  

---

## 🗂️ Коллекции и работа с ними <a id="collections"></a>

### Groovy Collections API <a id="groovy-collections-api"></a>

Groovy предоставляет мощный и расширенный API для работы с коллекциями, который значительно превосходит стандартный Java Collections Framework. Основные преимущества — лаконичный синтаксис создания, перегрузка операторов и десятки дополнительных методов для функциональной обработки данных.

**1. Создание коллекций: литералы vs конструкторы**

Groovy вводит специальный синтаксис для создания коллекций, который намного короче, чем вызов конструкторов с `new`.

| Тип коллекции | Java-стиль (конструктор) | Groovy-стиль (литерал) | Примечание |
|:---|:---|:---|:---|
| **List** (ArrayList) | `new ArrayList<String>()`<br>`new ArrayList([1,2,3])` | `[]`<br>`[1, 2, 3]`<br>`["a", "b", "c"]` | Пустой список. По умолчанию `ArrayList`. |
| **LinkedList** | `new LinkedList()` | `[] as LinkedList` | Явное приведение типа. |
| **Set** (HashSet) | `new HashSet()` | `[] as Set`<br>`[1,2,3] as Set` | Дубликаты будут удалены. |
| **SortedSet** (TreeSet) | `new TreeSet()` | `[] as SortedSet` | Элементы будут отсортированы. |
| **Map** (LinkedHashMap) | `new HashMap()`<br>`new HashMap([a:1])` | `[:]`<br>`[a: 1, b: 2]`<br>`["key1": "value1", "key2": "value2"]` | Пустая Map. По умолчанию `LinkedHashMap` (сохраняет порядок). |
| **TreeMap** | `new TreeMap()` | `[:] as TreeMap` | Сортировка по ключам. |

**2. Операторы для работы с коллекциями**

Groovy перегружает стандартные операторы для удобной работы с коллекциями. Это ключевое отличие от Java.

| Оператор | Применение | Что делает | Пример | Результат |
|:---:|:---|:---|:---|:---|
| `<<` | List | Добавляет элемент в конец списка (алиас для `add()`) | `[1,2] << 3 << 4` | `[1,2,3,4]` |
| `+` | List, Set | Создает новую коллекцию, объединяя оригинал с правой частью | `[1,2] + [3,4]` | `[1,2,3,4]` |
| `-` | List, Set | Создает новую коллекцию, удаляя элементы правой части | `[1,2,3] - [2,3]` | `[1]` |
| `*` | List | Дублирует элементы списка N раз | `[1,2] * 3` | `[1,2,1,2,1,2]` |
| `[]` | List, Map | Доступ по индексу (List) или ключу (Map) | `list[0]`, `map["key"]` | Элемент или `null` |
| `[a..b]` | List, String | Срез (slice) по диапазону индексов | `[1,2,3,4][1..2]` | `[2,3]` |
| `[-i]` | List | Доступ с конца (отрицательный индекс) | `[1,2,3][-1]` | `3` (последний) |
| `in` | Collection | Проверка на вхождение (алиас для `contains()`) | `2 in [1,2,3]` | `true` |
| `<<` | Map | Добавляет пару ключ-значение | `[a:1] << [b:2]` | `[a:1, b:2]` |
| `+` | Map | Сливает две Map (правая перезаписывает левую) | `[a:1] + [a:2, b:2]` | `[a:2, b:2]` |
| `-` | Map | Удаляет элементы по ключам | `[a:1, b:2] - ['a']` | `[b:2]` |

**3. Ключевые методы Groovy Collections API**

Groovy добавляет в интерфейсы коллекций (через метапрограммирование) десятки новых методов. Большинство из них принимают замыкание (`Closure`) и реализуют функциональный стиль обработки.

| Категория | Метод | Назначение | Вход (замыкание) | Выход |  
|:---|:---|:---|:---|:---|
| **Итерация** | `each {}` | Выполнить действие для каждого элемента | `T → void` | Исходная коллекция |
| | `eachWithIndex {}` | То же, но с индексом | `T, Integer → void` | Исходная коллекция |
| **Трансформация** | `collect {}` / `map` | Преобразовать каждый элемент в новый | `T → R` | Новая `List<R>` |
| | `collectEntries {}` | Преобразовать коллекцию в Map | `T → Map.Entry<K,V>` | Новая `Map<K,V>` |
| | `groupBy {}` | Сгруппировать элементы по ключу | `T → K` | `Map<K, List<T>>` |
| | `countBy {}` | Посчитать количество по ключам | `T → K` | `Map<K, Integer>` |
| **Фильтрация** | `find {}` | Найти первый элемент, удовлетворяющий условию | `T → boolean` | `T` или `null` |
| | `findAll {}` | Найти **все** элементы, удовлетворяющие условию | `T → boolean` | Новая `List<T>` |
| | `grep()` | Фильтр по типу, регулярке, объекту | Объект или замыкание | Новая `List<T>` |
| | `findResult {}` | Найти первый **non-null** результат выполнения | `T → R` | `R` или `null` |
| | `split {}` | Разделить коллекцию на две по условию | `T → boolean` | `List<List<T>>` (списки с true и false) |
| **Утилиты** | `sum()` / `sum {}` | Сумма элементов (или результат замыкания) | `T → N` (опц.) | Число |
| | `max()` / `max {}` | Максимальный элемент (или по ключу) | `T → Comparable` (опц.) | `T` |
| | `min()` / `min {}` | Минимальный элемент (или по ключу) | `T → Comparable` (опц.) | `T` |
| | `join()` | Объединить элементы в строку с разделителем | — | `String` |
| | `flatten()` | "Разгладить" вложенные списки в один | — | Новая `List` |
| | `unique()` | Удалить дубликаты (опционально по полю) | `T → Object` (опц.) | Новая `List` |
| | `intersect()` | Пересечение двух коллекций | — | Новая `List` |
| | `disjoint()` | Проверка на отсутствие общих элементов | — | `boolean` |
| **Агрегация/Аккумуляция** | `inject {}` / `fold` | Аккумулировать значение, проходя по элементам | `R, T → R` | `R` |
| **Проверка** | `any {}` | Хотя бы один элемент удовлетворяет условию | `T → boolean` | `boolean` |
| | `every {}` | Все элементы удовлетворяют условию | `T → boolean` | `boolean` |
| | `isEmpty()` | Проверка на пустоту | — | `boolean` |
| | `containsAll()` | Содержит ли все элементы другой коллекции | — | `boolean` |
| **Работа с Map** | `collect { k, v → }` | Итерация по записям Map | `K, V → R` | `List<R>` |
| | `find { k, v → }` | Найти первую запись по условию | `K, V → boolean` | `Map.Entry` |
| | `findAll { k, v → }` | Найти все записи по условию | `K, V → boolean` | Новая `Map` |
| | `subMap()` | Получить под-Map по списку ключей | — | Новая `Map` |
| | `keySet()`, `values()` | Получить ключи или значения | — | `Set`, `Collection` |

**4. Ленивые коллекции (Lazy lists)**

Groovy позволяет создавать ленивые коллекции, которые вычисляют элементы только по мере необходимости. Это полезно для работы с бесконечными последовательностями или для оптимизации производительности при сложных цепочках преобразований.

| Метод | Что делает | Возвращает |  
|:---|:---|:---|
| `.lazy` | Превращает коллекцию в ленивую обертку | Ленивая коллекция |
| `.collectLazy {}` | Ленивый аналог `collect` | Ленивая коллекция |
| `.findAllLazy {}` | Ленивый аналог `findAll` | Ленивая коллекция |

```groovy
def lazyResult = (1..1000000).lazy
    .filter { it % 2 == 0 }
    .map { it * 2 }
    .take(5)
// Ничего не вычислено до этого момента
lazyResult.toList() // Только здесь начнутся вычисления
```

**5. Сравнение Java Streams API и Groovy Collections API** 

Groovy Collections API появился раньше, чем Java Streams, и во многом вдохновил его. Однако у них есть важные различия.

| Характеристика | Java Streams API | Groovy Collections API |
|:---|:---|:---|
| **Появился в** | Java 8 | Groovy 1.0 (изначально) |
| **Тип операций** | Ленивые (intermediate) и терминальные | В основном **жадные** (eager), есть ленивые аналоги |
| **Параллелизм** | Встроенная поддержка `.parallelStream()` | Требует GPars или `.parallel()` (в новых версиях) |
| **Работа с null** | Может бросить NPE | Многие методы безопасно возвращают `null` |
| **Синтаксис** | Требует лямбды или method references | Использует замыкания `{}` |
| **Возвращаемый тип** | `Stream<T>` (для промежуточных) | Часто конкретная коллекция (например, `List<T>`) |
| **Переиспользование** | Stream можно использовать только один раз | Коллекции можно использовать многократно |
| **Кастомные операции** | Сложно (через коллекторы) | Легко добавить через метапрограммирование |

**6. Идиоматическое использование: цепочки методов**

Благодаря тому, что большинство методов возвращают коллекцию, можно строить удобные цепочки:

```groovy
def result = [1, 2, 3, 4, 5, 6]
    .findAll { it % 2 == 0 }           // [2,4,6]
    .collect { it * it }               // [4,16,36]
    .sum()                             // 56
    .with { it > 50 ? "High" : "Low" } // "High"
```

**7. Исключения и особенности**  

| Ситуация | Поведение в Groovy |
|:---|:---|
| **Доступ по несуществующему ключу Map** | Возвращает `null` (не бросает исключение) |
| **Доступ по несуществующему индексу List** | Бросает `IndexOutOfBoundsException` |
| **Вызов метода коллекции = null** | `NullPointerException` (если не использовать `?.`) |
| **Добавление null в коллекцию** | Разрешено (зависит от типа коллекции) |
| **Сравнение коллекций через `==`** | Сравнивает поэлементно (deep equality), а не ссылки |

[🔄 К содержанию - главы](#collections-глава)   
[🔼 К содержанию](#content)  

---

### Методы обработки: find, collect, each, inject <a id="methods-collections"></a>

Это четыре столпа функциональной обработки коллекций в Groovy. Каждый из них решает свою конкретную задачу: итерация (`each`), трансформация (`collect`), фильтрация/поиск (`find`) и аккумуляция (`inject`). Все они принимают замыкание (`Closure`) в качестве аргумента.

**1. `each` — итерация (обход элементов)**

Метод `each` выполняет переданное замыкание для каждого элемента коллекции. Он не возвращает новую коллекцию, а возвращает исходную (или `null` для некоторых реализаций). Используется для действий с побочными эффектами (печать, логирование, запись в файл).

| Характеристика | Описание |
|:---|:---|
| **Назначение** | Выполнить действие для каждого элемента |
| **Сигнатура (List)** | `List each(Closure closure)` |
| **Сигнатура (Map)** | `Map each(Closure closure)` (замыкание может принимать 1 или 2 параметра) |
| **Параметры замыкания (List)** | `{ элемент -> ... }` или `{ it -> ... }` |
| **Параметры замыкания (Map)** | `{ запись -> ... }` (одна Map.Entry) или `{ ключ, значение -> ... }` |
| **Возвращаемое значение** | Исходная коллекция (для chaining, но осторожно) |
| **Побочные эффекты** | Основное назначение |
| **Ленивость** | Жадный (eager) |

**Варианты `each`:**

| Метод | Особенность | Пример |
|:---|:---|:---|
| `each {}` | Базовый обход | `[1,2,3].each { println it }` |
| `eachWithIndex {}` | Передает элемент и индекс | `[1,2,3].eachWithIndex { val, idx -> println "$idx: $val" }` |
| `reverseEach {}` | Обход в обратном порядке | `[1,2,3].reverseEach { println it }` |

**2. `find` и `findAll` — поиск и фильтрация**  

Методы для поиска элементов, удовлетворяющих условию. Они возвращают либо первый найденный элемент, либо все найденные элементы.

| Характеристика | `find` | `findAll` |
|:---|:---|:---|
| **Назначение** | Найти **первый** элемент, удовлетворяющий условию | Найти **все** элементы, удовлетворяющие условию |
| **Сигнатура (List)** | `T find(Closure)` | `List<T> findAll(Closure)` |
| **Сигнатура (Map)** | `Map.Entry find(Closure)` | `Map<K,V> findAll(Closure)` |
| **Параметры замыкания** | `{ элемент -> boolean }` | `{ элемент -> boolean }` |
| **Возврат при отсутствии** | `null` | Пустая коллекция (`[]` или `[:]`) |
| **Когда использовать** | Нужен один элемент (ID, первый валидный) | Нужны все подходящие элементы |

**Родственные методы поиска:**   

| Метод | Описание | Возврат |
|:---|:---|:---|
| `findResult {}` | Выполняет замыкание для каждого элемента и возвращает **первый non-null результат** | `Object` или `null` |
| `findIndexOf {}` | Возвращает индекс первого подходящего элемента | `int` (или -1) |
| `findIndexValues {}` | Возвращает список индексов всех подходящих элементов | `List<Integer>` |
| `findLast {}` | Возвращает последний подходящий элемент | `T` или `null` |
| `any {}` | Проверяет, есть ли хотя бы один подходящий элемент | `boolean` |
| `every {}` | Проверяет, все ли элементы подходят | `boolean` |

**3. `collect` — трансформация (преобразование)**  

Метод `collect` преобразует каждый элемент коллекции с помощью замыкания и собирает результаты в новую коллекцию. Это аналог `map` в других языках.

| Характеристика | Описание |
|:---|:---|
| **Назначение** | Преобразовать каждый элемент в нечто новое |
| **Сигнатура (List)** | `List<R> collect(Closure<T → R>)` |
| **Сигнатура (Map)** | `List<R> collect(Closure<K,V → R>)` |
| **Параметры замыкания (List)** | `{ элемент -> новоеЗначение }` |
| **Параметры замыкания (Map)** | `{ ключ, значение -> новоеЗначение }` |
| **Возвращаемое значение** | Новая коллекция (всегда `List`, даже для Map) |
| **Исходная коллекция** | Не изменяется |
| **Ленивость** | Жадный (есть ленивый аналог `collectLazy`) | 

**Варианты `collect`:**

| Метод | Описание | Пример |
|:---|:---|:---|
| `collect {}` | Базовое преобразование | `[1,2,3].collect { it * 2 }` → `[2,4,6]` |
| `collectNested {}` | Рекурсивно обходит вложенные коллекции | `[[1,2],[3,4]].collectNested { it * 2 }` → `[[2,4],[6,8]]` |
| `collectEntries {}` | Преобразует коллекцию в Map | `[1,2,3].collectEntries { [it, it*it] }` → `[1:1, 2:4, 3:9]` |
| `collectMany {}` | Каждый элемент может породить несколько (flatten) | `[1,2].collectMany { [it, it*2] }` → `[1,2,2,4]` |
| `groupBy {}` | Группировка по ключу | `[1,2,3,4].groupBy { it % 2 }` → `[1:[1,3], 0:[2,4]]` |
| `countBy {}` | Подсчет по ключу | `[1,2,3,4].countBy { it % 2 }` → `[1:2, 0:2]` |

**4. `inject` — аккумуляция (свертка)**  

`inject` (также известный как `fold` или `reduce`) проходит по всем элементам коллекции и накапливает результат, начиная с начального значения.

| Характеристика | Описание |
|:---|:---|
| **Назначение** | Аккумулировать значение, проходя по всем элементам |
| **Сигнатура** | `R inject(R initialValue, Closure<R, T → R>)` |
| **Параметры замыкания** | `{ аккумулятор, элемент -> новыйАккумулятор }` |
| **Возвращаемое значение** | Финальное значение аккумулятора |
| **Исходная коллекция** | Не изменяется |
| **Аналоги в других языках** | `fold`, `reduce`, `aggregate` |

**Особенности `inject`:**

| Сценарий | Поведение |
|:---|:---|
| Пустая коллекция | Возвращает `initialValue` |
| Один элемент | Замыкание выполняется один раз с `initialValue` и этим элементом |
| Без начального значения | **Нет** перегрузки (в отличие от некоторых языков), нужно всегда указывать |

**5. Сравнительная таблица основных методов**

| Метод | Категория | Вход замыкания | Выход замыкания | Возврат метода | Мутация исходной |
|:---:|:---|:---|:---|:---|:---|
| **`each`** | Итерация | `T` | `void` | Исходная коллекция | Нет (но может через побочные эффекты) |
| **`eachWithIndex`** | Итерация | `T, Integer` | `void` | Исходная коллекция | Нет |
| **`find`** | Поиск | `T → boolean` | `boolean` | `T` или `null` | Нет |
| **`findAll`** | Фильтрация | `T → boolean` | `boolean` | `List<T>` | Нет |
| **`collect`** | Трансформация | `T → R` | `R` | `List<R>` | Нет |
| **`collectEntries`** | Трансформация в Map | `T → Map.Entry` | `Map.Entry` | `Map` | Нет |
| **`groupBy`** | Группировка | `T → K` | `K` (ключ) | `Map<K, List<T>>` | Нет |
| **`inject`** | Аккумуляция | `R, T → R` | `R` | `R` | Нет |
| **`sum`** | Аккумуляция (частный случай) | (Опц. `T → N`) | `N` | `N` | Нет |
| **`any`** | Проверка | `T → boolean` | `boolean` | `boolean` | Нет |
| **`every`** | Проверка | `T → boolean` | `boolean` | `boolean` | Нет |

**6. Комбинирование методов (функциональный pipeline)**   

Истинная мощь этих методов раскрывается при их комбинировании в цепочки (chaining).

```groovy
def result = [1, 2, 3, 4, 5, 6]
    .findAll { it % 2 == 0 }      // [2, 4, 6] - фильтрация
    .collect { it * it }          // [4, 16, 36] - трансформация
    .inject(0) { sum, val ->      // 56 - аккумуляция
        sum + val
    }
```

**7. Производительность и особенности**

| Метод | Сложность | Когда использовать | Чего остерегаться |
|:---|:---|:---|:---|
| **`each`** | O(n) | Логирование, запись, сайд-эффекты | Не подходит для трансформации |
| **`find`** | O(n) (в худшем случае) | Поиск одного элемента | Может вернуть `null` |
| **`findAll`** | O(n) | Фильтрация без изменения элементов | Создает новую коллекцию |
| **`collect`** | O(n) | Преобразование элементов | Создает новую коллекцию того же размера |
| **`inject`** | O(n) | Подсчет суммы, конкатенация, построение сложных структур | Сложность замыкания может быть высокой |
| **`groupBy`** | O(n) | Категоризация элементов | Создает Map с вложенными списками |

**8. Сравнение с Java Streams API**

| Аспект | Groovy (each/collect/find/inject) | Java Streams |
|:---|:---|:---|
| **Синтаксис** | Замыкания `{}` | Лямбды `->` |
| **Типизация** | Динамическая (можно не указывать типы) | Статическая (типы важны) |
| **Ленивость** | По умолчанию жадные (кроме `*Lazy`) | По умолчанию ленивые |
| **Параллелизм** | Нужно подключать GPars или `.parallel()` | Встроен `.parallelStream()` |
| **Возврат** | Конкретная коллекция | `Stream` (требует терминальной операции) |
| **Читаемость** | Очень высокая (для Groovy-разработчиков) | Высокая (для Java-разработчиков) |
| **Null-безопасность** | Часто возвращают `null` (например, `find`) | Часто используют `Optional` |

[🔄 К содержанию - главы](#collections-глава)  
[🔼 К содержанию](#content)  

---

### Map и List операции <a id="map-list-operations"></a>

#### 1. Специфические операции для List

| Операция / Концепция | Синтаксис / Метод | Описание | Пример |
|:---------------------|:------------------|:---------|:-------|
| **Доступ по индексу** | `list[index]` | Получение элемента по индексу. Отрицательный индекс отсчитывает с конца. | `list[-1]` — последний элемент. |
| **Срезы (Slicing)** | `list[start..end]` | Получение подсписка по диапазону индексов. | `list[1..3]` — элементы со 2-го по 4-й. |
| **Присваивание по срезу** | `list[start..end] = [x, y]` | Замена диапазона элементов новым списком. | `list[1..2] = [10, 20]` |
| **Добавление элемента** | `<<` | Оператор `leftShift`. Добавляет элемент в конец списка. | `list << 4` |
| **Объединение** | `+` | Создает **новый** список, объединяя два. | `[1,2] + [3,4]` → `[1,2,3,4]` |
| **Вычитание** | `-` | Создает **новый** список, удаляя все вхождения элементов из правого операнда. | `[1,2,3] - [2,3]` → `[1]` |
| **Повторение** | `*` | Создает **новый** список, повторяя исходный N раз. | `[1,2] * 3` → `[1,2,1,2,1,2]` |
| **Многоуровневое раскрытие** | `flatten()` | "Разглаживает" вложенные списки в один плоский список. | `[[1,2], [3,4]].flatten()` → `[1,2,3,4]` |
| **Удаление дубликатов** | `unique()` | Возвращает новый список без дубликатов (или изменяет исходный, если вызван без присваивания). | `[1,2,1,3].unique()` → `[1,2,3]` |

#### 2. Специфические операции для Map

| Операция / Концепция | Синтаксис / Метод | Описание | Пример |
|:---------------------|:------------------|:---------|:-------|
| **Доступ по ключу** | `map[key]` | Получение значения по ключу. Если ключа нет, возвращает `null` (без исключения). | `map['name']` |
| **Доступ как к свойству** | `map.key` | Альтернативный синтаксис, если ключ — валидный идентификатор. | `map.name` |
| **Добавление/изменение** | `map[key] = value` | Добавляет новую пару или обновляет существующую. | `map['age'] = 30` |
| **Объединение** | `+` | Создает **новую** карту, объединяя две. Пары из правой карты перезаписывают левую. | `[a:1] + [a:2, b:3]` → `[a:2, b:3]` |
| **Вычитание** | `-` | Создает **новую** карту, удаляя записи по списку ключей. | `[a:1, b:2] - ['a']` → `[b:2]` |
| **Подкарта** | `subMap(list)` | Возвращает новую карту, содержащую только пары с ключами из списка. | `map.subMap(['name', 'id'])` |
| **Инверсия ключей и значений** | `inverse()` | Меняет местами ключи и значения. Требует уникальности значений. | `[a:1, b:2].inverse()` → `[1:'a', 2:'b']` |
| **Получение ключей/значений** | `keySet()`, `values()` | Возвращают `Set` ключей и `Collection` значений. | `map.keySet()`, `map.values()` |
| **Итерация по записям** | `each { k, v -> }` | Стандартный способ обхода. | `map.each { key, val -> println "$key = $val" }` |

#### 3. Ключевые отличия от Java

| Характеристика | Java | Groovy |
|:----------------|:-----|:--------|
| **Создание** | `new ArrayList<>()`, `new HashMap<>()` | Литералы: `[]`, `[:]` |
| **Доступ к элементу List** | `list.get(index)` | `list[index]` (перегрузка оператора `[]`) |
| **Доступ к элементу Map** | `map.get(key)` | `map[key]` или `map.key` (перегрузка оператора `[]`) |
| **Добавление в List** | `list.add(item)` | `list << item` (перегрузка оператора `<<`) |
| **Проверка наличия** | `list.contains(item)`, `map.containsKey(key)` | `item in list`, `key in map` (оператор `in`) |
| **Сортировка** | `Collections.sort(list)` | `list.sort()` (мутирует) или `list.sort { a, b -> a <=> b }` |

#### 4. Идиоматичные операции (сравнение)

| Задача | Идиоматичный Groovy-код | Что происходит под капотом |
|:-------|:------------------------|:---------------------------|
| **Безопасное получение из Map** | `def val = map.key ?: 'default'` | Если `map.key` вернет `null`, Elvis подставит `'default'`. |
| **Добавление, если ключа нет** | `map[key] = map[key] ?: 0 + 1` | Используется Elvis для чтения существующего значения или 0. |
| **Получение среза списка** | `def sub = list[2..-1]` | Диапазон `2..-1` означает со 2-го индекса до конца. |
| **Преобразование List в Map** | `list.collectEntries { [it.id, it] }` | Создает Map, где ключ — `id` элемента, а значение — сам элемент. |
| **Слияние с приоритетом** | `def merged = [*:defaults, *:overrides]` | Spread-оператор `*:` для Map. Параметры `overrides` имеют приоритет. |

[🔄 К содержанию - главы](#collections-глава)    
[🔼 К содержанию](#content)  

---

## 🟤 Метапрограммирование и динамика <a id="metaprogramming"></a> 

### Метапрограммирование: ExpandoMetaClass <a id="expando"></a>

**Метапрограммирование: ExpandoMetaClass (EMC)**

ExpandoMetaClass — это мощный механизм Groovy для динамического изменения поведения классов и объектов во время выполнения. Он позволяет добавлять, изменять или переопределять методы, свойства и конструкторы без изменения исходного кода класса.

**1. Что такое MetaClass?**

| Компонент | Описание |
|-----------|----------|
| MetaClass | Объект, который управляет поведением экземпляров класса. Определяет, как вызываются методы, как осуществляется доступ к свойствам. |
| DefaultGroovyMethods | Стандартные методы, добавляемые Groovy к Java-классам (например, `each`, `collect`). Реализованы через метаклассы. |
| ExpandoMetaClass | Динамическая, расширяемая реализация MetaClass. Позволяет модифицировать классы в рантайме. |

**2. Доступ к ExpandoMetaClass** 

| Способ | Синтаксис | Описание |
|--------|-----------|----------|
| Для класса | `ClassName.metaClass` | Получение EMC для конкретного класса |
| Для экземпляра | `instance.metaClass` | Получение EMC для конкретного объекта |
| Создание нового | `new ExpandoMetaClass(Class, true)` | Создание кастомного метакласса с включенным наследованием |

**3. Основные операции с методами**

| Операция | Синтаксис | Описание | 
|----------|-----------|----------|
| Добавление экземплярного метода | `ClassName.metaClass.newMethod = { ... }` | Добавляет метод для всех экземпляров класса |
| Добавление статического метода | `ClassName.metaClass.'static'.newStaticMethod = { ... }` | Добавляет статический метод класса |
| Добавление метода конструктора | `ClassName.metaClass.constructor = { ... }` | Переопределяет или добавляет конструктор |
| Переопределение существующего метода | `ClassName.metaClass.existingMethod = { ... }` | Заменяет реализацию существующего метода |
| Удаление метода | `ClassName.metaClass = null` | Сбрасывает метакласс, удаляя все добавленные методы |

**4. Работа со свойствами**  

| Операция | Синтаксис | Описание |
|----------|-----------|----------|
| Добавление свойства | `ClassName.metaClass.newProperty = defaultValue` | Добавляет свойство с начальным значением |
| Виртуальное свойство (геттер) | `ClassName.metaClass.getPropertyName = { -> ... }` | Создает свойство только для чтения |
| Виртуальное свойство (сеттер) | `ClassName.metaClass.setPropertyName = { val -> ... }` | Создает свойство для записи |
| Перехват доступа к свойству | `ClassName.metaClass.getProperty = { name -> ... }` | Перехватывает чтение любого свойства |
| Перехват установки свойства | `ClassName.metaClass.setProperty = { name, val -> ... }` | Перехватывает запись любого свойства |

**5. Перехватчики (Interceptors)** 

| Метод-перехватчик | Сигнатура | Когда вызывается | 
|-------------------|-----------|------------------|
| `invokeMethod` | `invokeMethod(String name, Object args)` | При вызове любого метода (существующего или нет) |
| `methodMissing` | `methodMissing(String name, Object args)` | Только при вызове **несуществующего** метода |
| `propertyMissing` (геттер) | `propertyMissing(String name)` | При доступе к **несуществующему** свойству для чтения |
| `propertyMissing` (сеттер) | `propertyMissing(String name, Object value)` | При доступе к **несуществующему** свойству для записи |

**6. Стратегии и настройки**

| Параметр | Значение | Описание |
|----------|----------|----------|
| `ExpandoMetaClass.enableGlobally()` | Статический метод | Включает поддержку EMC для всех классов (по умолчанию включено) |
| `metaClass.initialize()` | Метод | Инициализирует метакласс после всех модификаций (важно для статических методов) |
| Наследование | `new ExpandoMetaClass(Class, true)` | Второй параметр `true` включает наследование от родительского метакласса |

**7. Сравнение подходов к метапрограммированию**

| Характеристика | ExpandoMetaClass | Categories | AST Transformations |
|----------------|------------------|------------|---------------------|
| Время действия | Постоянное (до сброса) | Лексическое (в блоке `use`) | Время компиляции |
| Область видимости | Весь JVM (глобально) | Блок кода | На уровне класса/скрипта |
| Сложность | Средняя | Низкая | Высокая |
| Производительность | Средняя (динамический вызов) | Средняя | Высокая (статическая) |
| Типичное применение | Добавление методов к чужим классам | Временные расширения | Генерация кода, аннотации |

**8. Важные ограничения и особенности**   

| Особенность | Описание |
|-------------|----------|
| **Примитивные типы** | EMC работает только с классами-обертками (Integer, Double), не с примитивами (int, double) |
| **final классы** | Некоторые final классы (например, String) имеют ограничения на добавление методов |
| **Кэширование** | Groovy кэширует метаклассы. Сброс через `ClassName.metaClass = null` может не сразу подействовать |
| **Статические методы** | Требуют вызова `initialize()` после добавления |
| **Многопоточность** | Модификация EMC в одном потоке может влиять на другие потоки (глобальное изменение) |

**9. Когда использовать ExpandoMetaClass**  

| Сценарий | Целесообразность |
|----------|------------------|
| Добавление утилитных методов к классам JDK (String, List) | Да |
| Создание DSL внутри приложения | Да |
| Мокирование в тестах (замена реализации) | Да |
| Постоянное изменение поведения в production | Нет (лучше использовать AST или наследование) |
| Высокопроизводительные вычисления | Нет (использовать статические методы) |
| Простые временные расширения | Нет (лучше использовать Categories) |

[🔄 К содержанию - главы](#metaprogramming-глава)  
[🔼 К содержанию](#content)  

---

### AST Transformations <a id="ast-transformations"></a>

**AST Transformations**

AST Transformations — механизм Groovy для модификации абстрактного синтаксического дерева (AST) на этапе компиляции. Позволяет генерировать, изменять или анализировать код до его выполнения.

**1. Типы AST Transformations**

| Тип | Аннотация | Время применения | Пример | 
|-----|-----------|------------------|--------|
| **Глобальные** | — | При компиляции всего проекта | Условная компиляция, метрики кода |
| **Локальные** | `@Annotation` | При компиляции аннотированного элемента | `@ToString`, `@Immutable` |

**2. Встроенные AST Transformations (часто используемые)**

| Аннотация | Назначение | Что генерирует |
|-----------|------------|----------------|
| `@ToString` | Строковое представление | `toString()` с выбором полей |
| `@EqualsAndHashCode` | Сравнение и хеш-код | `equals()` и `hashCode()` |
| `@TupleConstructor` | Конструктор | Конструктор со всеми полями |
| `@Canonical` | Комбинация | `@ToString` + `@EqualsAndHashCode` + `@TupleConstructor` |
| `@Immutable` | Неизменяемость | final поля, без сеттеров, защитное копирование |
| `@Delegate` | Делегирование | Генерация методов, перенаправляющих к полю |
| `@Lazy` | Ленивая инициализация | Поле инициализируется при первом доступе |
| `@Singleton` | Одиночка | Приватный конструктор, статический метод `getInstance()` |
| `@Builder` | Строитель | Генерация билдера для класса |
| `@CompileStatic` | Статическая компиляция | Отключает динамическую типизацию, повышает производительность |
| `@TypeChecked` | Проверка типов | Включает статическую проверку типов |

**3. Сравнение @CompileStatic и @TypeChecked**

| Характеристика | `@TypeChecked` | `@CompileStatic` |
|----------------|----------------|------------------|
| Проверка типов | Да | Да |
| Динамические возможности (EMC) | Запрещены | Запрещены |
| Производительность | Java-подобная | Java-подобная (иногда быстрее) |
| Байткод | Динамический вызов | Статический вызов |
| Использование в JMeter | Рекомендуется для тяжелых скриптов | Рекомендуется для критических участков |

**4. Жизненный цикл AST Transformation**

| Этап | Описание |
|------|----------|
| **Синтаксический разбор** | Исходный код → AST |
| **Аннотирование** | Обнаружение аннотаций-трансформаций |
| **Преобразование** | Модификация AST согласно аннотации |
| **Генерация байткода** | Преобразованный AST → байткод |

**5. Локальные vs Глобальные трансформации**

| Критерий | Локальные | Глобальные |
|----------|-----------|------------|
| Активация | Аннотацией | Файлом `META-INF/services` |
| Область действия | Аннотированный элемент | Весь проект/пакет |
| Примеры | `@ToString`, `@Delegate` | `groovy.transform.*` |

**6. Преимущества и недостатки**

| Преимущество | Недостаток |
|--------------|------------|
| Нет накладных расходов в runtime | Усложняет отладку (сгенерированный код) |
| Повышает производительность (`@CompileStatic`) | Время компиляции увеличивается |
| Уменьшает boilerplate-код | Сложность написания своих трансформаций |
| Статическая безопасность типов | Динамические возможности теряются |

**7. Идиоматическое применение**

| Задача | Решение |
|--------|---------|
| DTO с toString и equals | `@Canonical` |
| Immutable объект | `@Immutable` |
| Бины с билдером | `@Builder` |
| Высокопроизводительный скрипт | `@CompileStatic` |
| Singleton-сервис | `@Singleton` |
| Ленивая инициализация тяжелого ресурса | `@Lazy` |

[🔄 К содержанию - главы](#metaprogramming-глава)    
[🔼 К содержанию](#content)  

---

### Методы runtime добавления и category <a id="runtime-methods-category"></a>

**Методы runtime добавления и Category**

Два подхода к динамическому добавлению методов в Groovy: Categories (лексическое расширение) и runtime-методы (прямое добавление).

**1. Categories (Категории)**

Механизм временного добавления методов в определенной области видимости (блоке кода).

| Характеристика | Описание |
|----------------|----------|
| Область действия | Только внутри блока `use` |
| Время жизни | Лексическое (по окончании блока методы исчезают) |
| Синтаксис | `use(Категория) { ... }` |
| Безопасность | Не влияет на другие потоки и участки кода |

**Структура категории:**
| Компонент | Требование |
|-----------|------------|
| Класс категории | Обычный класс со статическими методами |
| Сигнатура метода | `static returnType methodName(расширяемыйТип self, ...args)` |
| Первый параметр | Тип, к которому добавляется метод |

**2. Runtime-методы (прямое добавление)**

Добавление методов непосредственно в метакласс класса или объекта.

| Способ | Синтаксис | Область |
|--------|-----------|---------|
| Классу | `ClassName.metaClass.newMethod = { ... }` | Все экземпляры класса |
| Экземпляру | `object.metaClass.newMethod = { ... }` | Только конкретный объект |
| Статический | `ClassName.metaClass.'static'.newMethod = { ... }` | Классу (статический контекст) |

**3. Сравнение подходов**

| Критерий | Categories | Runtime-методы (EMC) |
|----------|-----------|---------------------|
| Область | Блок кода | Глобальная / экземпляр |
| Время жизни | Временная | Постоянная (до сброса) |
| Потокобезопасность | Да (локальная) | Нет (глобальные изменения) |
| Производительность | Высокая | Средняя |
| Сложность | Низкая | Средняя |
| Использование в тестах | Часто | Часто |
| Использование в production | Редко | Осторожно |

**4. Сравнение всех подходов метапрограммирования**

| Характеристика | AST | EMC | Categories |
|----------------|-----|-----|------------|
| Время | Компиляции | Выполнения | Выполнения |
| Область | Класс/метод | Глобальная | Блок кода |
| Производительность | Высокая | Средняя | Высокая |
| Сложность | Высокая | Средняя | Низкая |
| Boilerplate | Удаляет | Добавляет динамику | Добавляет динамику |
| Типизация | Статическая | Динамическая | Динамическая |
| Отладка | Сложная | Прямая | Прямая |

**5. Когда что использовать**

| Сценарий | Рекомендация |
|----------|--------------|
| Добавление методов на время теста | Categories |
| DSL внутри одного скрипта | Categories |
| Расширение JDK-классов для всего приложения | EMC (с осторожностью) |
| Мокирование конкретного объекта в тесте | EMC (экземпляр) |
| Генерация кода на этапе компиляции | AST |
| Утилитные методы без boilerplate | AST (`@Delegate`, `@Lazy`) |

[🔄 К содержанию - главы](#metaprogramming-глава)  
[🔼 К содержанию](#content)  

---

## 🏆 Взаимодействие с Java <a id="java-integration"></a>   

### Использование Java-классов <a id="java-classes"></a>

**Использование Java-классов**

Groovy полностью совместим с Java-кодом, позволяя использовать любые Java-классы, библиотеки и фреймворки без модификаций.

**1. Способы импорта Java-классов**

| Способ | Синтаксис | Пример | 
|--------|-----------|--------|
| Явный импорт | `import java.util.ArrayList` | Стандартный Java-стиль |
| Импорт всего пакета | `import java.util.*` | Стандартный Java-стиль |
| По умолчанию | Без импорта | `java.lang.*`, `java.io.*`, `java.math.*`, `java.net.*`, `java.util.*` уже импортированы |
| Статический импорт | `import static Math.*` | Импорт статических методов |

**2. Создание экземпляров Java-классов**  

| Стиль | Синтаксис | Примечание |
|-------|-----------|------------|
| Java-стиль | `new ArrayList<String>()` | Полностью совместим |
| Groovy-стиль (типы) | `new ArrayList<String>()` | Те же дженерики, но проверка позже |
| Без new | `ArrayList list = []` | Только для коллекций |
| С параметрами | `new HashMap(initialCapacity)` | Любой конструктор Java |

**3. Вызов Java-методов**

| Особенность | Пример в Java | Эквивалент в Groovy |
|-------------|---------------|---------------------|
| Скобки опциональны | `obj.method(a, b)` | `obj.method a, b` |
| Getters/setters | `obj.getX()`, `obj.setX(10)` | `obj.x`, `obj.x = 10` (свойства) |
| Статические методы | `Math.max(1, 2)` | `Math.max(1, 2)` или `Math.max 1, 2` |
| Varargs | `method(new String[]{"a","b"})` | `method("a", "b")` (автораспаковка) |

**4. Особенности взаимодействия**

| Аспект | Поведение |
|--------|-----------|
| **Дженерики** | Проверяются только на уровне байткода, Groovy их игнорирует | 
| **Проверяемые исключения** | Не требуют обработки (в отличие от Java) |
| **Примитивы** | Автоматически преобразуются в объектные типы и обратно |
| **Null** | Java-метод, ожидающий примитив, получит null → NPE в рантайме |
| **Аннотации** | Работают, но для генерации кода нужны AST-трансформации |

**5. Java vs Groovy вызовы**

| Действие | Java-код | Groovy-код |
|----------|----------|------------|
| Вызов геттера | `user.getName()` | `user.name` |
| Вызов сеттера | `user.setName("John")` | `user.name = "John"` |
| Массивы | `String[] arr = new String[3]` | `String[] arr = new String[3]` или `["a","b"] as String[]` |
| Цикл по массиву | `for(String s : arr)` | `arr.each { s -> }` |
| Работа с файлами | `try(FileReader fr = ...)` | `new File("x").text` или `.withReader` |

**6. Типичные проблемы и решения**

| Проблема | Решение |
|----------|---------|
| Перегрузка методов с примитивами | Groovy выбирает наиболее специфичный, но может запутаться → использовать явное приведение |
| Java-метод возвращает null → примитив | Проверять на null перед присвоением |
| Дженерики не проверяются | Обеспечивать корректность типов вручную |
| Статические импорты конфликтуют | Использовать полное имя класса | 

**7. Интеграция с Java-фреймворками** 

| Фреймворк | Особенности |
|-----------|-------------|
| Spring | Полная совместимость, бины можно писать на Groovy |
| Hibernate | Groovy-классы как сущности (требуют `@CompileStatic` для производительности) |
| Log4j/SLF4J | `log` переменная доступна по умолчанию в скриптах |
| JDBC | Полная совместимость, можно использовать `Sql` из `groovy.sql` |

[🔄 К содержанию - главы](#java-integration-глава)    
[🔼 К содержанию](#content)    

---

### Java Collections vs Groovy Collections <a id="java-vs-groovy-collections"></a> 

**Java Collections vs Groovy Collections**  

| Аспект | Java Collections | Groovy Collections |
|--------|------------------|---------------------|
| **Создание списка** | `List<String> list = new ArrayList<>();` <br> `List.of(1,2,3);` (Java 9+) | `def list = [1, 2, 3]` <br> `[]` — пустой список |
| **Создание карты** | `Map<String,Integer> map = new HashMap<>();` <br> `Map.of("a",1, "b",2);` (Java 9+) | `def map = [a:1, b:2]` <br> `[:]` — пустая карта |
| **Создание множества** | `Set<String> set = new HashSet<>();` <br> `Set.of(1,2,3);` (Java 9+) | `[1,2,3] as Set` <br> `[] as Set` — пустое множество |
| **Тип по умолчанию** | `ArrayList`, `HashMap`, `HashSet` | `ArrayList`, `LinkedHashMap`, `HashSet` |
| **Доступ к элементу списка** | `list.get(index)` | `list[index]` <br> `list.get(index)` |
| **Доступ к элементу карты** | `map.get(key)` | `map[key]` <br> `map.key` <br> `map.get(key)` |
| **Установка элемента списка** | `list.set(index, value)` | `list[index] = value` |
| **Установка элемента карты** | `map.put(key, value)` | `map[key] = value` <br> `map.key = value` |
| **Добавление в список** | `list.add(item)` | `list << item` <br> `list.add(item)` |
| **Добавление в карту** | `map.put(key, value)` | `map << [key: value]` <br> `map.put(key, value)` |
| **Объединение списков** | `list1.addAll(list2)` | `list1 + list2` (новый список) <br> `list1.addAll(list2)` (мутация) |
| **Объединение карт** | `map1.putAll(map2)` | `map1 + map2` (новая карта) <br> `map1.putAll(map2)` (мутация) |
| **Вычитание списка** | `list1.removeAll(list2)` | `list1 - list2` (новый список) |
| **Вычитание карты** | `map1.keySet().removeAll(keys)` | `map1 - keys` (новая карта) |
| **Проверка вхождения** | `list.contains(item)` <br> `map.containsKey(key)` | `item in list` <br> `key in map` |
| **Итерация списка** | `for(T item : list) { }` <br> `list.forEach(item -> {})` | `list.each { item -> }` <br> `list.eachWithIndex { item, i -> }` |
| **Итерация карты** | `for(Map.Entry<K,V> e : map.entrySet()) { }` <br> `map.forEach((k,v) -> {})` | `map.each { k, v -> }` |
| **Трансформация** | `list.stream().map(f).collect(Collectors.toList())` | `list.collect { it }` <br> `list*.property` |
| **Фильтрация** | `list.stream().filter(p).collect(Collectors.toList())` | `list.findAll { condition }` |
| **Поиск элемента** | `list.stream().filter(p).findFirst().orElse(null)` | `list.find { condition }` |
| **Аккумуляция** | `list.stream().reduce(init, acc)` | `list.inject(init) { acc, item -> }` |
| **Группировка** | `list.stream().collect(Collectors.groupingBy(f))` | `list.groupBy { key }` |
| **Сортировка** | `Collections.sort(list)` <br> `list.sort(comparator)` | `list.sort()` <br> `list.sort { a, b -> a <=> b }` |
| **Удаление дубликатов** | `new LinkedHashSet<>(list)` | `list.unique()` |
| **Срез списка** | `list.subList(start, end)` | `list[start..end]` <br> `list[start..<end]` |
| **Отрицательный индекс** | `list.get(list.size() - 1)` | `list[-1]` (последний) <br> `list[-2]` (предпоследний) |
| **Добавление null** | Разрешено (кроме `List.of`) | Разрешено |
| **Пустая коллекция** | `Collections.emptyList()` <br> `List.of()` (immutable) | `[]` (mutable) <br> `[].asImmutable()` |
| **Неизменяемая коллекция** | `Collections.unmodifiableList(list)` | `list.asImmutable()` |
| **Проверка на пустоту** | `list.isEmpty()` | `!list` (Groovy Truth) |
| **Преобразование в строку** | `list.toString()` | `list.toString()` <br> `list.join(", ")` | 
| **Многопоточность** | `ConcurrentHashMap`, `CopyOnWriteArrayList` | Те же Java-классы, нет встроенных аналогов |
| **Ленивые вычисления** | `Stream` (ленивый по умолчанию) | `*.lazy`, `*.findAllLazy`, `*.collectLazy` |
| **Параллельная обработка** | `list.parallelStream()` | Требует GPars или `parallel` |
| **Null-безопасность при доступе** | NPE при null коллекции | `list?.size()` <br> `map?.key` (безопасная навигация) |
| **Сравнение на равенство** | `list1.equals(list2)` (поэлементно) | `list1 == list2` (поэлементно) |
| **Ссылочное равенство** | `list1 == list2` | `list1.is(list2)` |
| **Производительность** | Высокая (нативный байткод) | Высокая (те же коллекции) с оверхедом на динамику |
| **Дженерики** | Строгая проверка на этапе компиляции | Проверка только в рантайме (при использовании `@CompileStatic` — как в Java) |
| **Модификация во время итерации** | `ConcurrentModificationException` | То же поведение, что в Java |
| **Добавление методов** | Невозможно | `list.metaClass.newMethod = {}` через EMC |
| **Spread оператор** | Нет | `list*.property` <br> `[*:map1, *:map2]` <br> `method(*list)` |
| **Диапазоны (Range)** | Нет (только `IntStream.range`) | `1..10`, `'a'..'z'`, `list[1..3]` |
| **Elvis с коллекциями** | Нет | `list ?: []` (дефолт при null или пустой) |

[🔄 К содержанию - главы](#java-integration-глава)     
[🔼 К содержанию](#content)    

---

### Аннотации и Reflection <a id="annotations-reflection"></a>

**Аннотации и Reflection**

| Аспект | Java | Groovy |
|--------|------|--------|
| **Создание аннотации** | `@interface MyAnn { String value(); }` | Идентичный синтаксис |
| **Применение аннотации** | `@MyAnn("test")` <br> `@MyAnn(value="test")` | То же, плюс именованные параметры как в Java |
| **Значения по умолчанию** | `String value() default "default";` | То же |
| **Retention политика** | `SOURCE`, `CLASS`, `RUNTIME` | То же |
| **Target** | `TYPE`, `METHOD`, `FIELD`, `PARAMETER` и др. | То же |
| **Аннотации для аннотаций** | `@Target(AnnotationTarget.ANNOTATION_CLASS)` | То же |
| **Встроенные аннотации Groovy** | Нет | `@ToString`, `@EqualsAndHashCode`, `@Immutable`, `@Builder`, `@Singleton`, `@Delegate`, `@Lazy`, `@CompileStatic`, `@TypeChecked`, `@Canonical`, `@TupleConstructor`, `@InheritConstructors` |
| **Обработка аннотаций (APT)** | `AbstractProcessor`, `javax.annotation.processing.*` | То же, плюс AST Transformations |
| **Получение аннотаций в runtime** | `Class.getAnnotation(MyAnn.class)` <br> `Method.getAnnotation()` | То же, полная совместимость |
| **Рефлексия: получение класса** | `Class.forName("com.Example")` <br> `obj.getClass()` | То же <br> `obj.class` |
| **Рефлексия: методы** | `Class.getMethods()` <br> `Class.getDeclaredMethods()` | То же, плюс `metaClass.methods` |
| **Рефлексия: поля** | `Class.getFields()` <br> `Class.getDeclaredFields()` | То же |
| **Вызов метода через рефлексию** | `method.invoke(obj, args)` | То же <br> `obj."$methodName"(args)` (динамическое имя) |
| **Доступ к приватным полям** | `field.setAccessible(true)` | То же, плюс `obj.@fieldName` |
| **Получение конструкторов** | `Class.getConstructors()` | То же |
| **Создание экземпляра через рефлексию** | `constructor.newInstance(args)` <br> `Class.newInstance()` (deprecated) | То же <br> `Class.newInstance()` работает |
| **Прокси (динамические)** | `Proxy.newProxyInstance()`, `InvocationHandler` | То же, плюс `ExpandoMetaClass`, `Interceptors` |
| **Геттеры/сеттеры через рефлексию** | Нужно искать методы `getX`/`setX` | `obj.hasProperty('name')` <br> `obj.propertyMissing` |
| **Проверка наличия метода** | `Class.getMethod(name)` + try-catch | `obj.respondsTo('methodName')` |
| **Проверка наличия свойства** | Нет прямого способа | `obj.hasProperty('propName')` |
| **Динамическое обращение к свойству** | `Class.getField(name).get(obj)` | `obj."$propName"` |
| **Динамическое присвоение свойству** | `Class.getField(name).set(obj, val)` | `obj."$propName" = value` |
| **Производительность рефлексии** | Низкая (с JIT-оптимизациями) | Аналогично Java (те же механизмы) |
| **Безопасность** | `setAccessible` требует разрешения | То же |
| **Аннотации в рантайме** | Доступны только с `Retention.RUNTIME` | То же |
| **Получение аннотированных элементов** | Сканирование classpath (библиотеки) | То же, плюс AST в compile-time |
| **Параметризованные типы (Generics)** | `Type`, `ParameterizedType` | То же |
| **Работа с массивами через рефлексию** | `Array.newInstance(componentType, length)` <br> `Array.get(arr, index)` | То же, плюс `arr[index]` |
| **Метапрограммирование** | Ограничено (Proxy, ByteBuddy, CGLIB) | `ExpandoMetaClass`, `Categories`, `methodMissing`, `propertyMissing` |
| **Создание аннотаций в runtime** | Невозможно (требуется компиляция) | То же (только через AST) |
| **Получение аннотаций у замыканий** | Нет замыканий | `closure.getClass().annotations` |
| **Reflection API для примитивов** | `int.class`, `Integer.TYPE` | То же |

[🔄 К содержанию - главы](#java-integration-глава)        
[🔼 К содержанию](#content)   

---

## 👑 Работа с файлами и потоками <a id="io"></a>  

### Чтение и запись файлов <a id="file-io"></a>

**Чтение и запись файлов (Groovy)** 

| Операция | Метод / Оператор | Пример |
|----------|------------------|--------|
| **Чтение всего файла** | `.text` | `new File("file.txt").text` |
| **Запись всего файла** | `.text =` | `new File("file.txt").text = "content"` |
| **Дозапись в файл** | `<<` | `new File("file.txt") << "append"` |
| **Чтение всех строк** | `.readLines()` | `def lines = new File("file.txt").readLines()` |
| **Построчное чтение** | `.eachLine {}` | `file.eachLine { line -> println line }` |
| **Построчное чтение с индексом** | `.eachLine { line, num -> }` | `file.eachLine { line, n -> println "$n: $line" }` |
| **Запись строк** | `.withWriter {}` | `file.withWriter { w -> w.writeLine("text") }` |
| **Дозапись строк** | `.withWriterAppend {}` | `file.withWriterAppend { w -> w.writeLine("new") }` |
| **Бинарное чтение** | `.bytes` | `byte[] data = new File("file.bin").bytes` |
| **Бинарная запись** | `.bytes =` | `new File("file.bin").bytes = data` |
| **Потоковое чтение** | `.withInputStream {}` | `file.withInputStream { stream -> stream.read() }` |
| **Потоковая запись** | `.withOutputStream {}` | `file.withOutputStream { stream -> stream.write(data) }` |
| **Буферизованное чтение** | `.withReader {}` | `file.withReader { reader -> reader.readLine() }` |
| **Буферизованная запись** | `.withWriter {}` | `file.withWriter { writer -> writer.write("text") }` |
| **Чтение с кодировкой** | `.getText("UTF-8")` | `file.getText("UTF-8")` |
| **Запись с кодировкой** | `.setText("text", "UTF-8")` | `file.setText("text", "UTF-8")` |
| **Копирование файла** | `.copyTo()` | `new File("src.txt").copyTo(new File("dst.txt"))` |
| **Рекурсивный обход** | `.eachFileRecurse {}` | `dir.eachFileRecurse { file -> println file.name }` |
| **Фильтрация при обходе** | `.eachFileMatch {}` | `dir.eachFileMatch(~/.*\.txt/) { file -> }` |
| **Листинг директории** | `.eachFile {}` | `dir.eachFile { file -> println file.name }` |
| **Фильтрация файлов** | `.listFiles {}` | `dir.listFiles { it.isFile() && it.name.endsWith(".txt") }` |
| **Создание директорий** | `.mkdirs()` | `new File("a/b/c").mkdirs()` |
| **Удаление файла** | `.delete()` | `file.delete()` |
| **Проверка существования** | `.exists()` | `file.exists()` | 
| **Проверка на файл** | `.isFile()` | `file.isFile()` |
| **Проверка на директорию** | `.isDirectory()` | `file.isDirectory()` |
| **Размер файла** | `.length()` | `file.length()` |
| **Последнее изменение** | `.lastModified()` | `file.lastModified()` |
| **Абсолютный путь** | `.absolutePath` | `file.absolutePath` |
| **Канонический путь** | `.canonicalPath` | `file.canonicalPath` |
| **Работа с CSV** | `.splitEachLine() {}` | `file.splitEachLine(",") { fields -> println fields[0] }` |
| **Работа с текстом и замыканием** | `.filterLine {}` | `file.filterLine { it.contains("error") }.each { println it }` |
| **Трансформация строк** | `.transformLine {}` | `file.transformLine { it.toUpperCase() }` |
| **Безопасная навигация** | `?.` | `file?.text ?: "default"` |

[🔄 К содержанию - главы](#io-глава)      
[🔼 К содержанию](#content)      

---

### Working with Streams <a id="streams"></a>

В Groovy работа с потоками ввода-вывода (I/O streams) значительно упрощена по сравнению с Java. Главная цель — автоматически управлять ресурсами, избавляя от необходимости писать громоздкие `try-catch-finally` для закрытия потоков.

**1. Основные методы-расширения для потоков**

Groovy добавляет методы в Java-классы `InputStream`, `OutputStream`, `Reader` и `Writer`. Все эти методы следуют одному принципу: **"выполни действие и закрой за меня"**.

| Метод | На каком классе | Что делает | Пример |
|:------|:----------------|:-----------|:--------|
| **`withStream { }`** | `InputStream`, `OutputStream` | Выполняет замыкание с потоком, затем закрывает его. | `new FileInputStream("data.bin").withStream { stream -> ... }` |
| **`withReader { }`** | `InputStream`, `File` | Создает `BufferedReader`, выполняет замыкание, затем закрывает. | `new File("log.txt").withReader { reader -> ... }` |
| **`withWriter { }`** | `OutputStream`, `File` | Создает `BufferedWriter`, выполняет замыкание, затем закрывает. | `new File("out.txt").withWriter { writer -> ... }` |
| **`newReader()`** | `InputStream`, `File` | Создает новый `InputStreamReader`. | `def reader = new File("data.txt").newReader()` |
| **`newWriter()`** | `File` | Создает новый `FileWriter`. | `def writer = new File("report.log").newWriter()` |

**2. Работа с потоками байт (`InputStream`/`OutputStream`)**

| Задача | Java-код | Groovy-код | Преимущество |
|:-------|:---------|:------------|:--------------|
| Прочитать все байты | `byte[] data = new byte[1024];`<br>`input.read(data);` | `byte[] data = input.bytes` | Однострочное чтение всего потока |
| Скопировать поток | `int len; byte[] buf = new byte[4096];`<br>`while ((len = in.read(buf)) > 0) out.write(buf, 0, len);` | `in << out` (или `out << in`) | Оператор `<<` сам копирует данные |
| Работа с Zip | `ZipInputStream zis = new ZipInputStream(in);`<br>`ZipEntry entry; while((entry = zis.getNextEntry())!=null){...}` | `in.withZipInputStream { zipStream -> ... }` | Утилитный метод для Zip |

**3. Работа с текстовыми потоками (`Reader`/`Writer`)**

| Задача | Groovy-код | Пояснение |
|:-------|:------------|:------------|
| Прочитать все строки | `def lines = reader.readLines()` | Возвращает `List<String>` |
| Прочитать одну строку | `def line = reader.readLine()` | Требуется цикл для всех строк |
| Обработать каждую строку | `reader.eachLine { line -> println line }` | Самый идиоматичный способ |
| Записать строку | `writer.writeLine("text")` | Добавляет `\n` в конец |
| Записать несколько строк | `writer << "line1\n" << "line2\n"` | Через оператор `<<` |

**4. Идиоматичные комбинации для работы с файлами**

| Сценарий | Groovy-код (потоковый) | Groovy-код (упрощенный) |
|:---------|:----------------------|:------------------------|
| Чтение большого файла | `new File("big.log").withReader { reader ->`<br>`    reader.eachLine { line ->`<br>`        process(line)`<br>`    }`<br>`}` | `new File("big.log").eachLine { line -> process(line) }` |
| Копирование файла | `new File("src.bin").withInputStream { input ->`<br>`    new File("dst.bin").withOutputStream { output ->`<br>`        output << input`<br>`    }`<br>`}` | `new File("src.bin").bytes = new File("dst.bin").bytes` |
| Фильтрация строк | `new File("input.txt").withReader { reader ->`<br>`    def out = new StringWriter()`<br>`    reader.filterLine(out) { it.contains("ERROR") }`<br>`    return out.toString()`<br>`}` | `def errors = new File("input.txt").filterLine { it.contains("ERROR") }.text` |

**5. Важные нюансы и производительность**

| Нюанс | Описание | Как избежать |
|:------|:---------|:---------------|
| **Закрытие ресурсов** | `withStream`/`withReader` закрывают поток **автоматически**, даже если в замыкании было исключение. | Всегда используйте `withXxx` вместо ручного `close()`. |
| **Кодировка** | Методы `newReader()`, `newWriter()` и `withReader` по умолчанию используют **системную кодировку** (не UTF-8!). | Указывайте кодировку явно: `new File("file.txt").newReader("UTF-8")` |
| **Большие файлы** | `input.bytes` и `file.text` читают **весь файл в память**. Для файлов > 100 MB это может вызвать `OutOfMemoryError`. | Используйте `eachLine`, `withReader` и обрабатывайте данные по частям. |
| **Оператор `<<`** | Работает для копирования потоков, но создает промежуточный буфер. Для гигантских файлов (GB) лучше использовать ручной цикл с буфером. | `int len; byte[] buf = new byte[8192]; while((len = in.read(buf)) > 0) out.write(buf, 0, len);` |

**6. Потоки в JMeter (JSR223 Sampler)**  

В нагрузочном тестировании потоки часто используются для чтения тестовых данных (CSV) или записи результатов.

```groovy
// Потокобезопасное чтение CSV через new File().withReader
def lines = []
new File(vars.get("testDataPath")).withReader("UTF-8") { reader ->
    reader.eachLine { line ->
        if (!line.startsWith("#")) {
            def parts = line.split(",")
            lines << [userId: parts[0], amount: parts[1]]
        }
    }
}

// Парсинг JSON из HTTP-ответа (InputStream)
import groovy.json.JsonSlurper
def jsonSlurper = new JsonSlurper()
def responseData = SampleResult.getResponseData() // byte[]
new ByteArrayInputStream(responseData).withStream { stream ->
    def json = jsonSlurper.parse(stream)
    vars.put("extractedId", json.id.toString())
}

// Запись лога ошибок с буферизацией
def errorFile = new File("/tmp/errors.log")
if (!SampleResult.isSuccessful()) {
    errorFile.withWriterAppend("UTF-8") { writer ->
        writer.writeLine("${System.currentTimeMillis()}, ${SampleResult.getResponseCode()}")
    }
}
```

[🔄 К содержанию - главы](#io-глава)   
[🔼 К содержанию](#content)  

---

### Serialization и JSON/XML <a id="serialization-json-xml"></a>

**Сериализация (Java/JavaEE)**

| Тип сериализации | Механизм | Особенности | Применение |
|-----------------|----------|-------------|------------|
| Стандартная Java | `Serializable` + `ObjectOutputStream` | Сохраняет весь граф объектов, медленная, версионность через `serialVersionUID` | Кэширование, удаленное взаимодействие (RMI) |
| Externalizable | `Externalizable` (writeExternal/readExternal) | Полный контроль над форматом, быстрее, требует ручной реализации | Оптимизированные протоколы, большие объемы данных |
| XML-сериализация | `XMLEncoder`/`XMLDecoder` | Человекочитаемый формат, кросс-платформенный | Конфигурации, обмен с системами без Java |
| JSON-сериализация | Jackson, Gson, JsonSlurper | Компактный, нативный для веб, поддержка всех языков | REST API, микросервисы, хранение в NoSQL |

**Требования к сериализуемым классам** 

| Требование | Serializable | Externalizable |
|------------|--------------|----------------|
| Конструктор по умолчанию | Не обязателен | Обязателен (public no-arg) |
| Поля `transient` | Игнорируются при сериализации | Требуют ручной обработки |
| Статические поля | Не сериализуются | Не сериализуются |
| `serialVersionUID` | Рекомендуется (явный) | Рекомендуется |
| Наследование | Если родитель не Serializable — нужен конструктор по умолчанию | То же |

**Аннотации Groovy для сериализации** 

| Аннотация | Эффект |
|-----------|--------|
| `@Serializable` | Автоматически реализует Serializable, генерирует serialVersionUID |
| `@ToString(includeNames=true)` | toString() для отладки, не влияет на сериализацию |
| `@Canonical` | Комбинация ToString + EqualsAndHashCode + TupleConstructor |

**JSON: парсинг (JsonSlurper)**

| Метод | Входной тип | Возврат | Особенность |
|-------|-------------|---------|-------------|
| `parseText(String)` | JSON-строка | Map/List/примитив | Базовый, 90% сценариев |
| `parse(File)` | Файл | Map/List/примитив | Удобно для тестовых данных |
| `parse(Reader)` | java.io.Reader | Map/List/примитив | Для потоковой обработки |
| `parse(InputStream)` | Бинарный поток | Map/List/примитив | Для HTTP-ответов |
| `parse(URL)` | URL | Map/List/примитив | Для прямых вызовов API |

**JsonParserType (стратегии парсинга)**

| Тип | Потребление памяти | Скорость | Когда использовать |
|-----|-------------------|----------|-------------------|
| `CHAR_BUFFER` | Высокое (весь текст) | Очень высокая | JSON < 1 МБ, API-ответы |
| `INDEX_OVERLAY` | Низкое (индексы) | Высокая | JSON > 10 МБ, логи, дампы |
| `LAX` | Высокое | Средняя | Конфиги, невалидный JSON (без кавычек, комментарии) |
| `PARSER` | Среднее | Низкая | Сложные JSON, нужна максимальная совместимость |

**Возвращаемые типы JsonSlurper**  

| Тип в JSON | Тип в Groovy | Примечание |
|------------|--------------|-------------|
| `{}` | `LinkedHashMap` | Сохраняет порядок ключей |
| `[]` | `ArrayList` | Динамический список |
| `"текст"` | `String` | Обычная строка |
| `123` | `Integer` или `BigDecimal` | Автоопределение |
| `true`/`false` | `Boolean` | - |
| `null` | `null` | - |

**JSON: генерация (JsonOutput)**

| Метод | Вход | Выход | Примечание |
|-------|------|-------|------------|
| `toJson(Object)` | Map, List, String, Number, Boolean, null | JSON-строка | Без форматирования, в одну строку |
| `prettyPrint(String)` | JSON-строка (результат toJson) | Отформатированный JSON | С отступами, переводами строк |
| `toJson(Iterable)` | Любая коллекция | JSON-массив | То же что `toJson(list)` |
| `toJson(Map)` | Map | JSON-объект | То же что `toJson(map)` |

**Особенности JsonOutput**

| Ситуация | Поведение |
|----------|-----------|
| `null` значение | Включается как `null` (если не настроено иначе) |
| `GString` | Преобразуется в обычную строку |
| `Date`/`Calendar` | Преобразуется в строку `yyyy-MM-dd HH:mm:ss Z` |
| Циклические ссылки | `StackOverflowError` |
| `Map` с нестроковыми ключами | Ключ преобразуется в строку (`.toString()`) |
| Спецсимволы в строках | Экранируются (`"`, `\n`, `\t`, `\uXXXX`) |

**JSON: кастомизация (JsonGenerator)**

| Конфигурация | Метод | Эффект |
|--------------|-------|--------|
| Исключение null | `.excludeNulls()` | Поля с null не попадают в JSON |
| Pretty print | `.prettyPrint()` | Добавляет отступы (2 пробела) |
| Формат дат | `.dateFormat("pattern")` | Заменяет стандартный формат |
| Кодировка | `.encoding("UTF-8")` | Для потоковой записи |
| Замена null | `.nullValue("N/A")` | null → заданное значение |
| Экранирование Unicode | `.disableUnicodeEscaping()` | Отключает \uXXXX для спецсимволов |

**Стадии создания кастомного генератора**
1. `JsonGenerator.Options()` — создание билдера
2. Цепочка методов конфигурации
3. `.build()` — получение готового генератора

**XML: чтение (XmlSlurper)**

| Характеристика | XmlSlurper |
|---------------|------------|
| Стратегия | Ленивая (lazy) — разбирает по мере доступа |
| Возвращаемый тип | `GPathResult` (не Node) |
| Память | Низкая (не строит полное DOM-дерево) |
| Модификация | Не поддерживается (только чтение) |
| Производительность | Высокая для больших XML |
| XPath-подобные запросы | Да, через GPath |

**GPath — навигация по XML**

| Синтаксис | Назначение | Аналог в XPath |
|-----------|-----------|----------------|
| `root.child` | Доступ к первому дочернему элементу | `root/child` |
| `root.children()` | Все дочерние элементы | `root/*` |
| `root.child[0]` | Доступ по индексу | `root/child[1]` |
| `root.child*.text()` | Получить текст всех элементов | `root/child/text()` |
| `root.'**'` | Поиск на любой глубине | `//` |
| `root.depthFirst()` | Обход в глубину | - |
| `root.breadthFirst()` | Обход в ширину | - |
| `@attribute` | Доступ к атрибуту | `@attribute` |
| `node.parent()` | Родительский узел | `..` |
| `find { условие }` | Поиск первого | Предикат |
| `findAll { условие }` | Поиск всех | Предикат |

**Работа с пространствами имен (XmlSlurper)**

| Подход | Синтаксис | Пример |
|--------|-----------|--------|
| Глобальное объявление | `.declareNamespace(prefix:"uri")` | `root.declareNamespace(soap:"http://...")` |
| Локальное игнорирование | `'*:' + localName` | `root.'*:Body'` |
| Получение URI | `.lookupNamespaceURI(prefix)` | `root.lookupNamespaceURI("soap")` |

**XML: модификация (XmlParser)**

| Характеристика | XmlParser |
|---------------|-----------|
| Стратегия | Жадная (eager) — строит полное DOM-дерево |
| Возвращаемый тип | `Node` |
| Память | Высокая |
| Модификация | Полная поддержка (добавление, удаление, изменение) |
| Производительность | Средняя (один проход, но дерево в памяти) |

**Операции с Node (XmlParser)**

| Операция | Метод/Синтаксис | Примечание |
|----------|----------------|------------|
| Чтение атрибута | `node.@attribute` | Возвращает строку |
| Изменение атрибута | `node.@attribute = "value"` | Меняет существующий или создает новый |
| Добавление атрибута | `node.@newAttr = "value"` | То же что изменение |
| Удаление атрибута | `node.attributes().remove("attr")` | Работает через Map |
| Добавление узла | `new Node(parent, name, attrs, value)` | Value может быть текстом или списком детей |
| Добавление текста | `new Node(parent, name, "text")` | Узел без атрибутов |
| Удаление узла | `parent.remove(node)` | Физически удаляет из дерева |
| Замена узла | Удалить + добавить | Нет прямого метода |
| Копирование узла | `new Node(parent, node.name(), node.attributes(), node.value())` | Глубокое копирование |

**XML: генерация (MarkupBuilder)**

| Особенность | Описание |
|-------------|----------|
| Стиль | DSL — методы вызываются как элементы XML |
| Экранирование | Автоматическое (`&` → `&amp;`, `<` → `&lt;`) |
| Атрибуты | Передаются как Map (именованные параметры) |
| Вложенность | Замыкания определяют дочерние элементы |
| Текст | Передается как параметр или внутри строки |
| CDATA | Через `.mkp.yieldUnescaped("<![CDATA[...]]>")` |
| Комментарии | Через `.mkp.comment("text")` |

**Правила именования в MarkupBuilder**

| Ситуация | Решение |
|----------|---------|
| Имя элемента с дефисом | `"my-element"("value")` в кавычках |
| Имя с двоеточием (namespace) | `"prefix:local"("value")` |
| Имя, совпадающее с методом Object | `"class"("value")` в кавычках |
| Динамическое имя | `"$dynamicName"("value")` |

**StreamingMarkupBuilder (для больших XML)**

| Особенность | MarkupBuilder | StreamingMarkupBuilder |
|-------------|---------------|------------------------|
| Выход | String | String или Writer |
| Буферизация | Полная | Частичная (потоковая) |
| Память | Высокая | Низкая |
| Скорость | Высокая | Средняя |
| Когда использовать | XML < 1 МБ | XML > 10 МБ, потоковая отправка |

**Сравнение XmlSlurper vs XmlParser**  

| Критерий | XmlSlurper | XmlParser |
|----------|-----------|-----------|
| Стратегия | Ленивая | Жадная |
| DOM в памяти | Нет | Да |
| Модификация | Нет | Да |
| Доступ по индексу | Да | Да |
| XPath-подобные запросы | Да (GPath) | Нет (только вложенные вызовы) |
| Производительность (чтение) | Лучше | Хуже |
| Производительность (модификация) | N/A | Средняя |
| Использование памяти | Низкое | Высокое |
| Сложность кода (чтение) | Низкая | Средняя |
| Поддержка namespaces | Да | Да |

**Конвертация между форматами**

| Направление | Сложность | Стратегия |
|-------------|----------|-----------|
| JSON → XML | Средняя | JSON → Map → рекурсивный обход → MarkupBuilder |
| XML → JSON | Средняя | XmlSlurper → рекурсивный обход → JsonOutput |
| JSON → Объект | Низкая | JsonSlurper → передача в конструктор |
| Объект → JSON | Низкая | JsonOutput.toJson(object) |
| XML → Объект | Средняя | XmlSlurper → ручное заполнение полей |
| Объект → XML | Низкая | MarkupBuilder + вызовы геттеров |

**Практические рекомендации для нагрузочного тестирования (JMeter)**

| Сценарий | Инструмент | Причина |
|----------|-----------|---------|
| Парсинг JSON-ответа API | JsonSlurper (CHAR_BUFFER) | Быстро, компактно, стандартный формат REST |
| Парсинг большого JSON (>5MB) | JsonSlurper (INDEX_OVERLAY) | Экономия памяти при высокой нагрузке |
| Формирование JSON-запроса | JsonOutput | Лаконично, не требует доп. библиотек |
| Парсинг SOAP-ответа | XmlSlurper | Ленивый, не нагружает GC |
| Извлечение одного значения из XML | XmlSlurper + GPath | Однострочный код, высокая скорость |
| Модификация XML перед отправкой | XmlParser + MarkupBuilder | Нужно и читать, и менять |
| Генерация сложного XML-запроса | StreamingMarkupBuilder | Экономия памяти при большом количестве потоков |
| Конвертация XML → JSON для проверки | XmlSlurper + JsonOutput | Унификация проверок |

**Ключевые отличия от Java**

| Аспект | Java | Groovy |
|--------|------|--------|
| Парсинг JSON | Jackson/Gson (нужны библиотеки) | JsonSlurper (встроен) |
| Генерация JSON | Jackson/Gson (объект → JSON) | JsonOutput (Map → JSON) |
| Парсинг XML | JAXP (SAX/DOM) — много кода | XmlSlurper — одна строка |
| Навигация по XML | XPath или DOM-методы | GPath (как навигация по коллекциям) |
| Генерация XML | JAXB (аннотации) или DOM | MarkupBuilder (DSL) |
| Сериализация объектов | Только Serializable/Externalizable | + `@Serializable` аннотация |

**Потоковая обработка (для больших данных)**  

| Ситуация | Решение Groovy | Альтернатива |
|----------|---------------|--------------|
| JSON > 20MB | JsonSlurper(INDEX_OVERLAY) + итерация | Потоковый JSON-парсер (Jackson) |
| XML > 20MB | XmlSlurper (ленивый) | SAX-парсер |
| Последовательная запись JSON | JsonOutput.toJson() в цикле | JsonGenerator + Writer |
| Последовательная запись XML | StreamingMarkupBuilder | XMLStreamWriter |

**Признаки, что нужна потоковая обработка**
1. Время парсинга > 1 секунды
2. Использование памяти превышает 200MB
3. GC pauses > 100ms во время парсинга
4. OutOfMemoryError при обработке

**Обработка ошибок и валидация**

| Проблема | Признак | Решение |
|----------|---------|---------|
| Невалидный JSON | JsonException | try-catch + fallback (значение по умолчанию) |
| Невалидный XML | SAXParseException | XmlParser.setFeature() + валидация через XSD |
| Неожиданный тип поля | ClassCastException | Проверка через `instanceof` или `?.` |
| Отсутствие поля в JSON | null | Elvis-оператор (`?: defaultValue`) |
| Отсутствие элемента в XML | GPathResult (не null, но .text() = "") | Проверка `.size() > 0` |
| Namespace не найден | Пустой результат | Объявить namespace перед парсингом |

[🔄 К содержанию - главы](#io-глава)     
[🔼 К содержанию](#content)    

---

## 💡 Практические концепции для нагрузочного тестирования <a id="performance"></a>

### Groovy скрипты для JMeter <a id="jmeter-groovy"></a>

**Groovy скрипты для JMeter**  

**Типы сэмплеров для Groovy**

| Сэмплер | Назначение | Приоритет |
|---------|-----------|-----------|
| JSR223 Sampler | Выполнение произвольного Groovy кода | Высший (рекомендуемый) |
| JSR223 PreProcessor | Подготовка данных перед запросом | Высокий |
| JSR223 PostProcessor | Обработка ответа после запроса | Высокий |
| JSR223 Assertion | Проверка результатов | Высокий |
| JSR223 Listener | Сбор статистики, логирование | Средний |
| BeanShell Sampler | Устаревший аналог (медленнее) | Низкий (избегать) |

**Ключевые переменные JMeter в Groovy**

| Переменная | Тип | Область видимости | Назначение |
|-----------|-----|------------------|------------|
| `vars` | JMeterVariables | Поток (thread) | Чтение/запись пользовательских переменных |
| `props` | java.util.Properties | Глобальная (JVM) | Чтение/запись системных свойств JMeter |
| `log` | org.slf4j.Logger | Скрипт | Логирование (info, warn, error, debug) |
| `ctx` | JMeterContext | Поток | Доступ к контексту выполнения |
| `sampler` | Sampler | Сэмплер | Текущий сэмплер (в Pre/PostProcessor) |
| `prev` | SampleResult | Поток | Предыдущий результат (в PostProcessor) |
| `SampleResult` | SampleResult | Сэмплер | Текущий результат (в JSR223 Sampler) |
| `parameters` | String | Скрипт | Параметры, переданные в сэмплер |
| `OUT` | PrintWriter | Скрипт | Вывод в консоль JMeter (jmeter.log) |

**Методы vars (JMeterVariables)**

| Категория | Метод | Возврат | Назначение |
|-----------|-------|---------|------------|
| Чтение | `get(String key)` | String | Получить переменную (null если нет) |
| Чтение | `getObject(String key)` | Object | Получить объект |
| Запись | `put(String key, String value)` | void | Установить строковую переменную |
| Запись | `putObject(String key, Object value)` | void | Установить объект |
| Существование | `containsKey(String key)` | boolean | Проверить наличие |
| Удаление | `remove(String key)` | void | Удалить переменную |
| Все ключи | `keySet()` | Set | Получить все имена переменных |

**Методы props (Properties)**

| Категория | Метод | Возврат | Примечание |
|-----------|-------|---------|------------|
| Чтение | `get(String key)` | String | Глобальные настройки JMeter |
| Чтение | `getProperty(String key)` | String | Аналогично get |
| Запись | `put(String key, String value)` | void | Изменяет глобально (все потоки) |
| Загрузка | `load(InputStream)` | void | Загрузить свойства из файла |
| Системные | `getProperty(String key, String default)` | String | Доступ к System.getProperty() |

**Методы log (Logger)**

| Уровень | Метод | Аргументы |
|---------|-------|-----------|
| debug | `debug(String msg)` | Простое сообщение |
| debug | `debug(String msg, Throwable t)` | Сообщение + исключение |
| info | `info(String msg)` | Информационное |
| info | `info(String msg, Throwable t)` | Информационное + исключение |
| warn | `warn(String msg)` | Предупреждение |
| warn | `warn(String msg, Throwable t)` | Предупреждение + исключение |
| error | `error(String msg)` | Ошибка |
| error | `error(String msg, Throwable t)` | Ошибка + исключение |

**Методы ctx (JMeterContext)**

| Метод | Возврат | Назначение |
|-------|---------|------------|
| `getVariables()` | JMeterVariables | Получить vars (альтернативный доступ) |
| `getProperties()` | Properties | Получить props |
| `getPreviousResult()` | SampleResult | Получить предыдущий результат |
| `getCurrentSampler()` | Sampler | Текущий сэмплер |
| `getThreadGroup()` | ThreadGroup | Группа потоков |
| `getThread()` | JMeterThread | Текущий поток |
| `getEngine()` | StandardJMeterEngine | Движок JMeter |

**Методы SampleResult**

| Категория | Метод | Назначение |
|-----------|-------|------------|
| Статус | `setSuccessful(boolean flag)` | Успешность сэмплера (true/false) |
| Статус | `isSuccessful()` | Проверить успешность |
| Ответ | `setResponseData(String data)` | Установить тело ответа |
| Ответ | `setResponseData(byte[] data)` | Установить бинарный ответ |
| Ответ | `getResponseDataAsString()` | Получить тело ответа как строку |
| Код | `setResponseCode(String code)` | HTTP-код (200, 500 и т.д.) |
| Сообщение | `setResponseMessage(String msg)` | Сообщение об ошибке или успехе |
| Заголовки | `setRequestHeaders(String headers)` | Установить заголовки запроса |
| Тайминги | `setStartTime(long time)` | Установить время начала |
| Тайминги | `setEndTime(long time)` | Установить время окончания |

**Типичные операции в JMeter скриптах**  

| Операция | Переменные | Ключевые методы |
|----------|-----------|-----------------|
| Чтение пользовательской переменной | vars | `get()`, `getObject()` |
| Запись пользовательской переменной | vars | `put()`, `putObject()` |
| Чтение глобального свойства | props | `get()`, `getProperty()` |
| Запись глобального свойства | props | `put()` |
| Логирование ошибки | log | `error()`, `warn()` |
| Доступ к ответу сервера | prev, SampleResult | `getResponseDataAsString()` |
| Установка статуса сэмплера | SampleResult | `setSuccessful()`, `setResponseCode()` |
| Парсинг JSON | JsonSlurper | `parseText()` |
| Формирование JSON | JsonOutput | `toJson()` |
| Чтение файла | new File() | `text`, `readLines()`, `eachLine()` |
| Выполнение HTTP запроса | sampler (HTTP) | `sample()` |

**Правила работы с переменными**

| Что делать | Почему | Как |
|-----------|--------|-----|
| Использовать vars вместо props для данных потока | props общие для всех потоков → race condition | `vars.put("key", "value")` |
| Проверять переменные на null перед использованием | Отсутствующая переменная → NPE | `vars.get("key") ?: "default"` |
| Избегать хранения больших объектов в vars | Каждый поток держит копию → OutOfMemoryError | Хранить в props или внешнем кэше |
| Использовать `vars.putObject()` для сложных типов | `put()` принимает только String | `vars.putObject("list", myList)` |
| Приводить типы при чтении объекта | `getObject()` возвращает Object | `def list = vars.getObject("list") as List` |

**Производительность Groovy в JMeter**

| Фактор | Влияние | Рекомендация |
|--------|---------|--------------|
| Компиляция скрипта | Высокое (первое выполнение) | Кэшировать скрипт (галка "Cache compiled script") |
| Динамическая типизация | Среднее | Использовать `@CompileStatic` для тяжелых скриптов |
| Создание объектов | Высокое | Переиспользовать объекты, избегать `new` в циклах |
| Парсинг JSON/XML | Среднее | Использовать `INDEX_OVERLAY` для больших данных |
| Логирование | Низкое (на уровне debug) | Отключать debug в production нагрузке | 
| Доступ к файлам | Высокое | Читать файлы один раз в `setup thread group` |

**Сравнение с BeanShell**

| Характеристика | Groovy (JSR223) | BeanShell |
|---------------|-----------------|-----------|
| Скорость выполнения | Высокая (компилируется в байткод) | Низкая (интерпретируется) |
| Поддержка Java 8+ | Полная | Ограниченная |
| Доступ к JMeter API | Полный | Полный |
| Синтаксис | Как Java + расширения | Как Java (старый) |
| Кэширование скриптов | Да | Да |
| Рекомендация JMeter | **Официально рекомендуется** | Устаревший |

**Общие паттерны для нагрузочного тестирования**

| Паттерн | Описание | Реализация |
|---------|----------|------------|
| Data-driven test | Чтение тестовых данных из CSV/JSON перед тестом | `setup thread group` → чтение файла → vars |
| Динамические параметры | Генерация уникальных данных на каждый запрос | UUID, timestamp, счетчик в vars |
| Корреляция | Извлечение значения из ответа для следующего запроса | JsonSlurper/XmlSlurper → vars.put() |
| Conditional logic | Ветвление сценария на основе ответа | if (prev.isSuccessful()) { ... } |
| Обработка ошибок | Логирование ошибок, fallback действия | try-catch + log.error() + setSuccessful(false) |
| Throttling | Контроль частоты запросов | System.currentTimeMillis() + Thread.sleep() |
| Тайминги | Измерение времени выполнения операций | setStartTime/setEndTime |

**Настройки JSR223 Sampler для максимальной производительности**

| Параметр | Значение | Влияние |
|----------|---------|---------|
| Language | groovy | Обязательно (не Java) |
| Cache compiled script | true | Скрипт компилируется один раз |
| Script file | Внешний файл (опционально) | Удобно для больших скриптов |
| Parameters | ${parameter} | Передача JMeter-переменных |
| Script compilation caching | true (по умолчанию) | Кэширование скомпилированного кода |

**Ограничения и подводные камни**

| Проблема | Проявление | Решение |
|----------|-----------|---------|
| Утечка памяти через vars | OutOfMemoryError | Очищать vars через `vars.remove()` после использования |
| Гонка потоков при записи в props | Непредсказуемое поведение | Использовать синхронизацию `synchronized(props)` |
| Долгая компиляция при первом запуске | Высокий latency первых сэмплеров | Использовать "Cache compiled script" |
| Загрузка классов через скрипт | ClassNotFoundException | Загружать классы в test plan (jar в /lib/ext) |
| Неправильный тип в `vars.get()` | ClassCastException | Использовать `?.` и явное приведение |
| Слишком частый GC | Падение производительности | Минимизировать создание временных объектов |

[🔄 К содержанию - главы](#performance-глава)       
[🔼 К содержанию](#content)     

---

### Параллельное выполнение и GPars <a id="gpars"></a>      

GPars (Groovy Parallel Systems) — это фреймворк для Groovy и Java, который предоставляет интуитивно понятные и безопасные способы распараллеливания задач. Он включает в себя несколько высокоуровневых абстракций для параллелизма: **параллельные коллекции**, **акторы**, **агенты** и ** Dataflow (потоки данных)** .

**1. Основные компоненты GPars**

| Компонент | Назначение | Ключевая концепция |
| :--- | :--- | :--- |
| **Parallel Collections** | Параллельная обработка элементов коллекций (аналог Java Parallel Streams). | Замена `collect` на `collectParallel`, `each` на `eachParallel` и т.д. . |
| **Actors (Акторы)** | Модель параллелизма, основанная на обмене сообщениями, которая полностью исключает общее изменяемое состояние. | Акторы взаимодействуют, отправляя друг другу сообщения, и обрабатывают их по одному за раз . |
| **Agents (Агенты)** | Потокобезопасная, неблокирующая обертка для изменяемого состояния. | Агент асинхронно применяет функции к своему внутреннему состоянию . |
| **Dataflow (Потоки данных)** | Декларативная модель параллелизма, безопасная по своей природе. | Переменные, которые можно присвоить **только один раз**. Чтение блокируется до тех пор, пока значение не будет присвоено . |

**2. Parallel Collections (Параллельные коллекции)**

Это самый простой способ начать использовать GPars. Он позволяет выполнять знакомые операции над коллекциями, распределяя работу по потокам.

| Метод | Описание | Пример (в блоке `withPool`) |  
| :--- | :--- | :--- |
| **`collectParallel`** | Аналог `collect`/`map`. Преобразует элементы параллельно. | `nums.collectParallel{ it ** 2 }`  |
| **`eachParallel`** | Аналог `each`. Выполняет замыкание для каждого элемента параллельно. | `(1..9).eachParallel { println it }` |
| **`findAllParallel`** | Аналог `findAll`/`filter`. Фильтрует коллекцию параллельно. | `(1..9).findAllParallel { it % 2 == 0 }`  |

```groovy
import static groovyx.gpars.GParsPool.withPool

def nums = [1, 2, 3, 4, 5]

// Классический пример: возведение в квадрат в несколько потоков
withPool {
    def squares = nums.collectParallel { it ** 2 }
    println squares // [1, 4, 9, 16, 25]
}
```

**3. Виртуальные потоки (Virtual Threads)**

Начиная с Java 21, GPars можно настроить для работы с виртуальными потоками. Это позволяет создавать огромное количество "легковесных" потоков, что особенно полезно для задач с большим временем ожидания (например, для тысяч параллельных HTTP-запросов в JMeter). Для этого используется метод `withExistingPool` с кастомным `ExecutorService`, использующим виртуальные потоки .

```groovy
import static groovyx.gpars.GParsPool.withExistingPool
import java.util.concurrent.Executors

// Создаем пул из виртуальных потоков (Java 21+)
var vtPool = Executors.newVirtualThreadPerTaskExecutor()

withExistingPool(vtPool) {
    // Все операции внутри этого блока будут выполняться в виртуальных потоках
    def results = (1..10_000).collectParallel { /* тяжелая операция ввода-вывода */ }
}
```

**4. Dataflow (Потоки данных)**  

Модель, основанная на **DataflowVariable**. Такая переменная может быть установлена (привязана) только один раз. Если задача пытается прочитать значение переменной, которая еще не установлена, она блокируется и ждет, пока это сделает другая задача .

| Тип | Класс | Описание |
| :--- | :--- | :--- |
| **Переменная** | `DataflowVariable` | Однократно присваиваемая переменная. Идеально подходит для возврата одного значения из асинхронной задачи. |
| **Поток** | `DataflowStream`, `DataflowQueue` | Канал для передачи последовательности значений от одного таска к другому. |
| **Пространство** | `Dataflows` | Удобная обертка для группы переменных, позволяющая обращаться к ним по имени, как к свойствам. |

```groovy
import static groovyx.gpars.dataflow.Dataflow.task
import groovyx.gpars.dataflow.Dataflows

def df = new Dataflows()

// Задача 3: Складывает результаты из df.x и df.y
task {
    df.z = df.x + df.y // Ждет, пока df.x и df.y будут готовы
}

// Задача 1: Производит значение для x
task {
    Thread.sleep(1000) // Симуляция долгой работы
    df.x = 10
}

// Задача 2: Производит значение для y 
task {
    df.y = 5
}

println "Результат: ${df.z}" // Вывод: 15 (после того, как все данные будут готовы)
```

**5. Акторы (Actors)**

Акторы — это объекты, которые обладают собственным почтовым ящиком и потоком. Они идеально подходят для моделирования независимых сущностей (воркеров, сервисов), которые общаются друг с другом, отправляя асинхронные сообщения. Это гарантирует отсутствие состояния гонки, так как состояние актора не разделяется между потоками .

```groovy
import groovyx.gpars.actor.Actor

// Определяем простого актора, который приветствует пользователя
def greeter = Actors.actor {
    loop {
        react { String name ->
            println "Hello, $name!"
            reply "Hello back to you, $name"
        }
    }
}

// Отправляем сообщение актору и ждем ответа
def reply = greeter.sendAndWait("World")
println "Received reply: $reply"
```

**6. Практический пример для нагрузочного тестирования (JMeter)**

В JMeter GPars часто используется в JSR223 Sampler для распараллеливания операций, которые сами по себе не являются нативными запросами, например, для массовой обработки данных, скачивания множества файлов или вызовов вспомогательных API.

```groovy
import groovyx.gpars.GParsPool

// Допустим, vars содержит список URL-ов для проверки
def urls = vars.get("urlList").split(",") as List

GParsPool.withPool(5) { // Используем пул из 5 потоков
    def results = urls.collectParallel { url ->
        try {
            // В реальности здесь может быть HTTP-запрос через java.net.http.HttpClient
            def connection = new URL(url).openConnection()
            connection.connect()
            return "OK: $url (Response code: ${connection.responseCode})"
        } catch (Exception e) {
            return "FAIL: $url (Error: ${e.message})"
        }
    }

    // Сохраняем результат обработки обратно в переменную JMeter
    vars.put("parallelResults", results.join("\n"))
}
```

**7. Управление пулами потоков**

Вы можете контролировать, сколько потоков будет использоваться.

| Метод | Путь импорта | Описание |
| :--- | :--- | :--- |
| `withPool()` | `groovyx.gpars.GParsPool` | Использует пул потоков по умолчанию (обычно, количество ядер процессора). |
| `withPool(int threads)` | `groovyx.gpars.GParsPool` | Использует пул с заданным количеством потоков. |
| `withExistingPool(ExecutorService)` | `groovyx.gpars.GParsPool` | Использует переданный вами пул (например, из виртуальных потоков) . |

[🔄 К содержанию - главы](#performance-глава)         
[🔼 К содержанию](#content)      

---

### Оптимизация скриптов и memory footprint <a id="optimization-memory"></a>

**1. Главные правила**

| Правило | Почему |
|:---------|:-------|
| Не создавайте объекты в циклах | Лишний GC → паузы |
| Включите "Cache compiled script" в JSR223 | Скрипт компилируется 1 раз |
| Используйте `@CompileStatic` для тяжелых скриптов | Скорость как в Java |
| Не храните большие объекты в `vars` | 1000 потоков → OOM |
| Читайте файлы построчно, а не целиком | Экономия памяти |

**2. `@CompileStatic` — когда включать**

| Ситуация | Использовать |
|:---------|:-------------|
| Циклы на 10k+ итераций | ✅ Да |
| Простая логика (фильтрация, трансформация) | ✅ Да |
| Динамический DSL с метапрограммированием | ❌ Нет (сломается) |
| Короткий скрипт (<10 строк) | ❌ Бессмысленно |

**3. Жадные vs ленивые операции**

```groovy
// ❌ ПЛОХО: две промежуточные коллекции
def result = list.findAll{ it > 0 }.collect{ it * 2 }

// ✅ ХОРОШО: одна коллекция
def result = list.findResults{ it > 0 ? it * 2 : null }

// ❌ ПЛОХО: весь файл в память
def lines = new File("big.csv").readLines()

// ✅ ХОРОШО: построчно
new File("big.csv").eachLine { line -> process(line) }
```

**4. Строки: что использовать?** 

| Ситуация | Решение | Пример |
|:---------|:--------|:-------|
| Конкатенация в цикле | `StringBuilder` | `sb.append(it)` |
| Редкая конкатенация | `"$a $b"` (GString) | `"User $name"` |
| Простое склеивание | `+` | `"a" + "b"` |

```groovy
// ❌ ПЛОХО: создает 10000 строк
def s = ""; (1..10000).each{ s += it }

// ✅ ХОРОШО: один StringBuilder
def sb = new StringBuilder(); (1..10000).each{ sb.append(it) }
```

**5. Управление памятью: vars**

```groovy
// ❌ ПЛОХО: храним гигантский список
vars.putObject("bigList", (1..100000).toList())

// ✅ ХОРОШО: очищаем после использования
vars.putObject("temp", data)
process(data)
vars.remove("temp")

// ✅ ЛУЧШЕ: не храним вообще, читаем по мере необходимости
def reader = new FileReader("data.txt")
vars.putObject("reader", reader)  // только ссылка
```

**6. Регулярные выражения**

```groovy
// ❌ ПЛОХО: компилируем при каждом вызове
list.findAll { it ==~ /\d+/ }

// ✅ ХОРОШО: компилируем один раз
def pattern = ~/\d+/
list.findAll { pattern.matcher(it).matches() }

// ✅ ЛУЧШЕ: без regex, если можно
list.findAll { it.isNumber() }
```

**7. Быстрая проверка памяти**

```groovy
def usedMemory() {
    Runtime.runtime.totalMemory() - Runtime.runtime.freeMemory()
}

log.info("Memory before: ${usedMemory() / 1024 / 1024} MB")
// ... ваш код
log.info("Memory after: ${usedMemory() / 1024 / 1024} MB")
```

**8. Anti-patterns — кратко**  

| ❌ Плохо | ✅ Хорошо |
|:---------|:----------|
| `vars.get("x").toInteger()` | `vars.get("x")?.toInteger() ?: 0` |
| `if (list.size() > 0)` | `if (list)` |
| `Thread.sleep(1000)` | JMeter Timer или `pause()` |
| `println("debug")` | `log.debug("debug")` |
| `new JsonSlurper().parseText(...)` | Создать 1 раз, переиспользовать |

**9. Итоговая таблица оптимизаций**

| Что оптимизировать | Эффект |
|:-------------------|:-------|
| Включить кэш скриптов | **10-50x** ускорение |
| `@CompileStatic` | **2-10x** ускорение |
| `StringBuilder` вместо `+` в циклах | **10-100x** ускорение + меньше GC |
| Ленивое чтение файлов | Экономия **GB** памяти |
| Очистка `vars` | Предотвращает **OOM** |
| Переиспользование Pattern/JsonSlurper | **2-5x** ускорение |

[🔄 К содержанию - главы](#performance-глава)       
[🔼 К содержанию](#content)    

---




