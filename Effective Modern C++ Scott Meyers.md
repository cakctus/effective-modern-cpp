# Template Deduction Types

<h1>Параметрический полиморфизм</h1>
обрабатывать значения разных [типов](https://ru.wikipedia.org/wiki/%D0%A2%D0%B8%D0%BF_%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85 "Тип данных") идентичным образом, то есть исполнять физически один и тот же код для данных разных типов

<h1>Syntax</h1>

```cpp
template<typename T> 
void ff() 
{ 
	T x; // x — переменная типа T (то, что подставили при вызове) x = 10;
}

template<typename T> 
void f2() 
{ 
	using type = T; // СОЗДАЁМ новое имя "type", означающее T type x; 
	// используем своё новое имя 
	x = 10; std::cout << x << std::endl; 
}

struct Wrapper 
{
    using type = int;
};

template<typename T> // T - это Wrapper f<Wrapper>()
void f() 
{
	// Это работает только если у `T` внутри реально объявлен using type ...;
	// Если такого нет — ошибка компиляции.
    typename T::type x;
    x = 10;
    std::cout << x << std::endl;
}

// Template specialization
template<typename T>
struct RemoveConst {
    using type = T;   // если T обычный — оставляем как есть
};

template<typename T>
struct RemoveConst<const T> {   // если T — это "const что-то"
    using type = T;              // убираем const
};

int main() 
{
    f<Wrapper>(); // тут T::type существует и равен int
    
    RemoveConst<int>::type a = 5;          // type = int
    RemoveConst<const int>::type b = 10;   // type = int (const убран!)
    //const int b = 10;

    a = 100;  // ок
    b = 200;  // тоже ок, потому что type — это int, а не const int
}
```

<h1>Understanding Template Type Deduction</h1>

```cpp
template<typename T> 
void f(const T& param);
```

В С++ лутче передавать по ссылки  обьекты , можно и в шаблонный функциях передавать 

<h1>Case 1 ParamType is a Reference or Pointer, but not a Universal Reference </h1>

```cpp
template<typename T> 
void check(T& param) { // ЭТО НЕ universal reference! Это обычная lvalue-ссылка 
}
```

```cpp
// T&& - универсальная ссылка (только в контексте вывода типа шаблона) - // может связываться и с lvalue, и с rvalue // 
// T& - ОБЫЧНАЯ lvalue-ссылка (даже несмотря на шаблонный T) - // может связываться ТОЛЬКО с lvalue, как любая lvalue-ссылка
```

```cpp
#include <iostream>

template<typename T>
void check(T& param) {
    std::cout << param << "\n";
}

int main() {
    int x = 5;
    check(x);   // OK: x - lvalue, подходит под T&

    check(5);   // ОШИБКА КОМПИЛЯЦИИ:
    // error: cannot bind non-const lvalue reference of type 'int&'
    //        to an rvalue of type 'int'
}
```

```cpp
// Это ТОЧНО ТАКАЯ ЖЕ ошибка, как если бы ты написал БЕЗ шаблона:
void f(int& param) { ... }

f(5);   // ОШИБКА: нельзя привязать rvalue (5) к обычной lvalue-ссылке int&
        // (компилятор вообще не даёт скомпилироваться такому коду)
```

```cpp
// T& param  - здесь T& это НЕ универсальная ссылка (нет двух && в сигнатуре),
// значит НЕТ особого правила вывода типа для rvalue.
// Действует обычное правило C++: lvalue-ссылка не может привязаться к rvalue.
//
// Компилятор даже не пытается вывести T для check(5) - он сразу видит,
// что 5 (rvalue) нельзя привязать к T& (lvalue-ссылке), и выдаёт ошибку компиляции.
```

```cpp
template<typename T>
void check(T&& param) {   // ДВЕ амперсанды - universal reference
    
}
```

<h1>T это всегда передаваемый тип но ссылки игрорируетья если T сама не ссылка</h1>

```cpp
#include <iostream>

// 1. Шаблон с T& (Обычная ссылка)
template<typename T>
void f_ref(T& param) {}

// 2. Шаблон с const T& (Ссылка на константу)
template<typename T>
void f_const_ref(const T& param) {}

// 3. Шаблон с T* (Указатель)
template<typename T>
void f_ptr(T* param) {}

int main() {
    int x = 27;
    const int cx = x;
    const int& rx = x;

    // === ТЕСТ 1: void f(T& param) ===
    f_ref(x);   // T = int,           param = int&
    f_ref(cx);  // T = const int,     param = const int&
    f_ref(rx);  // T = const int,     param = const int& (ссылка rx   игнорируется)

    // === ТЕСТ 2: void f(const T& param) ===
    f_const_ref(x);  // T = int,      param = const int&
    f_const_ref(cx); // T = int,      param = const int&
    f_const_ref(rx); // T = int,      param = const int&

    // === ТЕСТ 3: void f(T* param) ===
    const int* px = &x;
    f_ptr(&x); // T = int,           param = int*
    f_ptr(px); // T = const int,     param = const int*
}
```
передает только lvalue хначения если T&
компилятор сохроняет оригинальное значения обьекта если const int передаеться T& param будет const int& 


<h1>Case 2 ParamType is a Universal Reference</h1>

```cpp
#include <iostream>
#include <utility>

// Целевые функции, куда мы хотим передавать данные
void process(int& lval)       { std::cout << "Lvalue обработан\n"; }
void process(int&& rval)      { std::cout << "Rvalue (призрак) обработан\n"; }

// Переменные для теста
int x = 10;
int get_ghost() { return 20; } // Возвращает Rvalue (призрака)


// === ПОПЫТКА 1: Принимаем по обычной ссылке T& ===
template<typename T>
void wrapper_1(T& param) {
    process(param);
}

void test_1() {
    wrapper_1(x);         // МОЖНО: x — это lvalue.
    // wrapper_1(get_ghost()); // НЕЛЬЗЯ! Ошибка компиляции. Ссылка T& не может привязаться к призраку.
}


// === ПОПЫТКА 2: Принимаем по константной ссылке const T& ===
template<typename T>
void wrapper_2(const T& param) {
    // process(param); // НЕЛЬЗЯ! Ошибка компиляции. Мы стерли константность? Нет, param стал const,
                       // а функции process требуют либо изменять данные, либо перемещать их.
}


//если в wrapper 3 попадет rvalue то она будет lvalue автоматически потому что это именованая переменая

// === ПОПЫТКА 3: Принимаем по обычной rvalue-ссылке T&& (если бы она не была универсальной) ===
// Представим, что мы передаем конкретный тип int&&, а не шаблон
void wrapper_3(int&& param) {
    process(std::move(param));
}

void test_3() {
    wrapper_3(get_ghost()); // МОЖНО: передаем призрака.
    // wrapper_3(x);        // НЕЛЬЗЯ! Ошибка компиляции. Обычную переменную x нельзя передать в int&&.
}


// === РЕШЕНИЕ: Универсальная ссылка T&& + std::forward ===
template<typename T>
void perfect_wrapper(T&& param) {
    // std::forward<T> сохраняет оригинальную природу: lvalue передает как lvalue, rvalue — как rvalue
    process(std::forward<T>(param)); 
}

void test_final() {
    perfect_wrapper(x);           // МОЖНО! Сработает для живой переменной.
    perfect_wrapper(get_ghost()); // МОЖНО! Сработает для призрака.
}

int main() {
    test_1();
    test_final();
}
```

```cpp
#include <iostream>
#include <type_traits>

template<typename T>
void check(T&& param) {
    // T          - это шаблонный параметр (то, что вывелось)
    // T&&        - это ТИП переменной param (universal reference)
    // Это НЕ одно и то же!
    // Вопрос 1: каким T ВЫВЕЛСЯ - зависит от того, что передали (lvalue или rvalue)

    std::cout << "T is lvalue-ref? " << std::is_lvalue_reference<T>::value << "\n";
    std::cout << "T is rvalue-ref? " << std::is_rvalue_reference<T&&>::value << "\n";

    // Вопрос 2: САМ param, когда мы его используем внутри функции - ВСЕГДА lvalue,
    // независимо от того, что было передано снаружи!
    std::cout << "param itself is lvalue-ref type? "
              << std::is_lvalue_reference<decltype(param)>::value << "\n";
}

int main() {
    int x = 5;
    std::cout << std::boolalpha;
    
    // std::cout << "-- passing lvalue --\n";
    // check(x);             // T выводится как int&

    std::cout << "-- passing rvalue --\n";
    check(5);              // T выводится как int (не ссылка!)
    // check(std::move(x));   // T выводится как int
}
```

Важно запомнить 
- **`T&&`** в template и для rvalue и для lvalue
	
- **`T&&`** в функии wrapper это rvalue но так как у переменной есть имя она каститься в lvalue и если мы передаем ее дальше по цепочки мы уже передаем arg как lvalue а не как rvalue что являеться T&&
	  
- **`T&&`** (а точнее `int&&`) — это **тип** переменной.
    
- **`arg`** — это **категория значения** (а именно — `lvalue`), потому что у выражения есть имя.
	
- `std::forward` просто берет категорию значения `arg` и насильно меняет её обратно на `rvalue`, основываясь на типе `T`.
	
- Внутри функции `wrapper` мы работаем с `arg` как с **`lvalue`**.
  Даже если изначально снаружи пришло `rvalue`, внутри функции у него появилось имя — `arg`. А раз есть имя, значит для компилятора это `lvalue`.

Важный помент с const lvalue ссылкой 

```cpp
// Online C++ compiler to run C++ program online
#include <iostream>

struct Person {
    std::string name;
    int age;
};


void process(Person& lval) 
{
    std::cout << " process lval " << std::endl;
    std::cout << " param " << lval.age << std::endl;
}

//Причина, по которой вызвалась const Person&, заключается в правилах связывания ссылок в C++:

//Person& (неконстантная lvalue-ссылка) НЕ может привязываться к rvalue. Компилятор жестко запрещает это, чтобы вы случайно не модифицировали временный объект.

//const Person& (константная lvalue-ссылка) МОЖЕТ привязываться и к lvalue, и к rvalue.

//Person&& (rvalue-ссылка) привязывается к rvalue и при этом позволяет изменять объект (он НЕ const).

//Поскольку в вашем исходном коде варианта process(Person&&) не было, компилятор просто выкинул process(Person&) как невалидный и выбрал единственный оставшийся доступный вариант — process(const Person&).
void process(const Person& lval) 
{
    std::cout << " process const lval " << std::endl;
    std::cout << " param " << lval.age << std::endl;
}


// param is reference
template<typename T>
void f(T& param)
{
    process(param);
}

void wrapper_3(Person&& param) {
    process(std::move(param));
}

// 3. Шаблон с T* (Указатель)
template<typename T>
void f_ptr(T* param) {}

int main() {
    
    Person pers = Person{"John", 25};
    
    wrapper_3(Person{"John", 25});
    

    return 0;
}
```
<h1> Case 3 ParamType is Neither a Pointer nor a Reference </h1>

```cpp
#include <iostream>

template<typename T>
void f(T param) {
    // param — это всегда копия!
    param = 100; // Мы можем её менять внутри функции, даже если оригинал был const
}

int main() {
    int x = 27;
    const int cx = x;
    const int& rx = x;

    f(x);   // T = int,       param = int (копия x)
    f(cx);  // T = int,       param = int (копия cx, const стерт!)
    f(rx);  // T = int,       param = int (копия rx, const и & стерты!)

    // Особый случай: копирование указателя
    const char* const ptr = "Fun";
    
    // Передаем указатель по значению
    // Правый const (самого указателя) стирается, левый const (данных) остается
    // T = const char*, param = const char* (копия адреса)
    f(ptr); 
}
```
если T param без & и * то param всегда копия

<h1>Case 4 Array Argument</h1>

Если передаем по  по ссылке: `T& param`

Ссылка жестко привязывается к оригинальному объекту. А так как оригинал — это массив со строгим размером, компилятор **видит и сохраняет этот размер**.

```cpp
template<typename T> void f(T& param);
int arr[7];
f(arr); // T = int[7], param = int(&)[7] (размер сохранен!)
```

```cpp
//param = int(&)[7] (размер сохранен!)
template <typename T> 
constexpr std::size_t f(T& param) noexcept 
{  // std::extent_v извлекает размер массива из типа T
	return std::extent_v<T>; 
}
```

```cpp
template<typename T, std::size_t N> 
constexpr std::size_t arraySize(T (&)[N]) noexcept { return N; }
```

**`constexpr`**: Указывает, что функция может быть вычислена _на этапе компиляции_.
**`noexcept`**: Гарантия того, что функция никогда не генерирует исключения. Помогает компилятору оптимизировать код.
`**ссылка на массив**` T (&)[N]

<h1>Case 5 Function Argument</h1>

Если  передавть массив в функцию без знака ссылки `&`, компилятор **уничтожает** массив и делает из него обычный указатель.

```cpp
#include <iostream>

template <typename T>
void bad_function(T param) {
    // Внутри этой функции param — это ПУСТЫШКА (просто адрес в памяти)
    // Мы ПОТЕРЯЛИ размер массива! Он равен размеру обычного указателя (8 байт на 64-битной системе)
    std::cout << sizeof(param) << std::endl; 
}

int main() {
    int my_array[3] = {10, 20, 30}; // Его реальный размер: 3 элемента * 4 байта = 12 байт
    
    bad_function(my_array); // Компилятор выведет: 8 (или 4 на старых системах)
                            // Ошибка! T вывелся как int*, размер потерян.
}
```

 ПРАВИЛЬНО: Передача по ссылке (Разрушение остановлено)

Если ты добавляешь знак ссылки `&`, компилятор не имеет права разрушать массив. Он обязан замерить его оригинальный размер.

```cpp
#include <iostream>

template <typename T>
void good_function(T& param) {
    // Внутри этой функции param — это ЖИВОЙ оригинальный массив
    // Компилятор видит его реальный размер: 12 байт!
    std::cout << sizeof(param) << std::endl; 
}

int main() {
    int my_array[3] = {10, 20, 30}; // Реальный размер: 12 байт
    
    good_function(my_array); // Компилятор выведет: 12
                             // Ура! T вывелся как int[3], размер сохранен!
}
```

<h1>Вывод </h1>
## Кейс 1: Идеальное зеркало (`T&` или `T*`)

Параметр функции объявлен как **обычная ссылка** или **указатель**.

- **Главная фишка:** Компилятор сохраняет «оригинальное лицо» объекта. Если объект был константным — ссылка станет константной.
    
- **Ограничение:** Сюда **нельзя** передавать "призраков" (`rvalue`, временные значения вроде чисел напрямую).
    

```cpp
template<typename T> void f(T& param);

int x = 10;
const int cx = x;

f(x);  // Передали int -> T = int, param = int&
f(cx); // Передали const int -> T = const int, param = const int& (константность сохранилась!)
// f(5); // ОШИБКА! Пятерка — призрак, обычная ссылка на неё не сядет.
```

## Кейс 2: Всеядный Хамелеон (`T&&` внутри шаблона)

Параметр объявлен как **универсальная ссылка**. Внешне выглядит как `&&`, но из-за шаблона меняет свойства.

- **Главная фишка:** Принимает **абсолютно всё** (и живые переменные, и призраков).
    
- **Как работает:**
    
    - Суешь **живую переменную (lvalue)** — всё превращается в обычную ссылку `&`.
        
    - Суешь **призрака (rvalue)** — всё превращается в rvalue-ссылку `&&`.
        


```cpp
template<typename T> void f(T&& param);

int x = 10;

f(x); // Передали живую переменную -> T = int&, param = int&
f(5); // Передали призрака -> T = int, param = int&&
```

## Кейс 3: Эгоистичная Копия (`T param`)

Параметр передается **по значению** (без значков `&` и `*`).

- **Главная фишка:** Функция делает **абсолютно новый независимый объект (копию)** в памяти.
    
- **Как работает:** Раз это копия, ей плевать на ограничения оригинала. Компилятор полностью **стирает и ссылки, и `const`**.
    

```cpp
template<typename T> void f(T param);

int x = 10;
const int cx = x;

f(x);  // T = int, param = int (просто копия числа)
f(cx); // T = int, param = int (оригинал нельзя менять, а копию — можно! const стерт)
```

# Auto Type Deduction

auto теряет const и ссылки
```cpp
const int x = 5;
const int& rx = x;

auto a = x;   // int         — const снят
auto b = rx;  // int         — const и ссылка сняты
auto& c = rx; // const int&  — если сам явно пишешь &, const сохранится
```

Если нужна ссылка `&`
```cpp
int original = 10;

auto  x = original; // Создалась КОПИЯ. x = 10. Если изменить x, original НЕ изменится.
auto& y = original; // Это ССЫЛКА. Изменишь y — изменится и original.

```

Если нужен `const`

```cpp
int original = 10;

auto       x = original; // Обычная копия. Можно менять: x = 20;
const auto y = original; // Константная копия. Менять НЕЛЬЗЯ (выдаст ошибку компиляции).
```

Если нужно `const auto&`

```cpp
std::string huge_text = "Очень длинная строка...";

const auto& ref = huge_text; // Быстро (без копирования) и безопасно (нельзя изменить original).
```

Исключение из правила: Универсальная ссылка (`auto&&`)

Есть один хитрый случай, который мы разбирали в самом начале (как с шаблонами `T&&`). Если написать `auto&&`, то эта штука подстроится под всё:

```cpp
auto&& r1 = 42;       // Привяжется к rvalue (к временному числу)
auto&& r2 = original; // Привяжется к lvalue (станет обычной ссылкой &)
```

```cpp
#include <iostream>

// Функция, которая красиво выведет тип переменной в консоль
template <typename T>
void print_type(const char* name) {
    // __PRETTY_FUNCTION__ (в GCC/Clang) или __FUNCSIG__ (в MSVC) 
    // покажет, какой тип T вывелся на самом деле.
    std::cout << name << " type: " << __PRETTY_FUNCTION__ << "\n";
}

// Какая-то функция для демонстрации
void someFunc(int a, double b) {}

int main() {
    // --- Подготовка ---
    int x = 27;
    const int cx = x;
    const char name[] = "R. N. Briggs"; // массив из 13 символов (включая \0)

    std::cout << "=== CASE 2: Universal References (auto&&) ===\n";

    auto&& uref1 = x;   // x это lvalue -> int&
    print_type<decltype(uref1)>("uref1");

    auto&& uref2 = cx;  // cx это const lvalue -> const int&
    print_type<decltype(uref2)>("uref2");

    auto&& uref3 = 27;  // 27 это rvalue -> int&&
    print_type<decltype(uref3)>("uref3");


    std::cout << "\n=== Arrays Decay ===\n";

    auto arr1 = name;   // Чистый auto -> тип затухает до указателя (const char*)
    // создаеться отленое место для нового массива
    print_type<decltype(arr1)>("arr1");

    auto& arr2 = name;  // Ссылка -> сохраняет массив (const char(&)[13])
    // не создаеться новая память а создаеться ссылка на массив
    // строка это массив 
    // или можно самим создать
    // подерживаеться c++17
    const char(&name2)[] = "R. N. Briggs"
    

    print_type<decltype(arr2)>("arr2");


    std::cout << "\n=== Functions Decay ===\n";

    auto func1 = someFunc;   // Чистый auto -> указатель на функцию (void(*)(int, double))
    print_type<decltype(func1)>("func1");

    auto& func2 = someFunc;  // Ссылка -> ссылка на функцию (void(&)(int, double))
    print_type<decltype(func2)>("func2");

    return 0;
}
```


auto для функций
**`void(*)(int, double)` — указатель на функцию**

- Это объект (переменная), хранит адрес функции.
- Занимает память (`sizeof` = 8 байт на 64-бит).
- Можно переприсвоить: `func1 = otherFunc;` или обнулить `func1 = nullptr;`.
- Можно копировать, передавать по значению, класть в массив/контейнер.
- Синтаксис вызова: `func1(1, 1.2)` или `(*func1)(1, 1.2)` — оба варианта равнозначны.

**`void(&)(int, double)` — ссылка на функцию**

- Это alias (другое имя) для уже существующей функции, не отдельный объект.
- Не занимает своей памяти — во время компиляции просто резолвится в саму функцию.
- **Нельзя переприсвоить** — ссылка на функцию, как и любая ссылка, "привязывается" один раз при инициализации и не может указывать на что-то другое.
- Нельзя сделать null.
- Вызывается так же просто: `func2(1, 1.2)`.
```cpp
void someFunc(int, double); // someFunc is a function; // type is void(int, double)

auto func1 = someFunc; // func1's type is // void (*)(int, double)

auto& func2 = someFunc; // func2's type is // void (&)(int, double)
```

```cpp
auto x1 = 27; // type is int, value is 27

auto x2(27); // ditto

auto x3 = { 27 }; // type is std::initializer_list<int>,

// value is { 27 }

auto x4{ 27 }; // ditto
```

```cpp
template<typename T> void f(std::initializer_list<T> initList); 

f({11, 23, 9}); // OK, T = int
```

примеры 

```cpp
#include <iostream>

// 1. УКАЗАТЕЛЬ НА ОБЪЕКТ
// Принимает: указатель (int*)
void changeValue(int* ptr) {
    if (ptr != nullptr) {
        *ptr = 100; // Разыменовываем, чтобы изменить значение
    }
}

// 2. УКАЗАТЕЛЬ НА МАССИВ
// Принимает: указатель на массив из 3 элементов (int (*arrPtr)[3])
void printArray(int (*arrPtr)[3]) {
    // Чтобы поработать с массивом, его нужно сначала разыменовать: (*arrPtr)
    for (int num : *arrPtr) {
        std::cout << num << " ";
    }
    std::cout << std::endl;
}

// 3. УКАЗАТЕЛЬ НА ФУНКЦИЮ
void sayHello() {
    std::cout << "Привет!" << std::endl;
}

// Принимает: указатель на функцию (void (*funcPtr)())
void callFunction(void (*funcPtr)()) {
    funcPtr(); // Вызываем (в C++ можно не разыменовывать явно)
}

int main() {
    // 1. Работа с объектом (int)
    int number = 5;
    changeValue(&number); // ОБЯЗАТЕЛЬНО передаем АДРЕС через &

    // 2. Работа с массивом
    int numbers[3] = {10, 20, 30};
    printArray(&numbers); // ОБЯЗАТЕЛЬНО передаем АДРЕС массива через &

    // 3. Работа с функцией
    // А вот тут исключение: для функций sayHello и &sayHello — это одно и то же.
    // Но для наглядности и симметрии можно написать с &:
    callFunction(&sayHello); 

    return 0;
}
```

# Understand decltype

разница между decltype и auto то что auto отбрасывает ссылки и const

```cpp
#include <iostream>
#include <type_traits>

int& getRef(int& x) { return x; }  

auto func1(int& x) {              // auto -> отбрасывает &
    return getRef(x);
}

decltype(auto) func2(int& x) {    // decltype(auto) -> берёт ТОЧНЫЙ тип
    return getRef(x);              // decltype(getRef(x)) == int&
}

int main() {
    std::cout << std::boolalpha;
    int x = 5;
    std::cout << "func1 returns reference? "
              << std::is_reference<decltype(func1(x))>::value << "\n"; // false
    std::cout << "func2 returns reference? "
              << std::is_reference<decltype(func2(x))>::value << "\n"; // true
}
```


```cpp
#include <iostream>
#include <type_traits>

int main() {
    int x = 5;
    int& rx = x;

    auto     a = rx;   // auto ОТБРАСЫВАЕТ ссылку -> a имеет тип int
    decltype(rx) b = x; // decltype СОХРАНЯЕТ ссылку -> b имеет тип int&

    std::cout << std::boolalpha;
    std::cout << "auto:     is reference? " << std::is_reference<decltype(a)>::value << "\n"; // false
    std::cout << "decltype: is reference? " << std::is_reference<decltype(b)>::value << "\n"; // true
}
```

```cpp
#include <iostream>
#include <type_traits>

int main() {
    int x = 5;

    decltype(x)      a = x;       // x - просто имя переменной -> тип: int
    decltype((x))    b = x;       // (x) - это ВЫРАЖЕНИЕ (в скобках!) -> тип: int&  !!

    std::cout << std::boolalpha;
    std::cout << std::is_reference<decltype(a)>::value << "\n"; // false
    std::cout << std::is_reference<decltype(b)>::value << "\n"; // true (ловушка!)
}
```

`auto` — заглушка "тип возврата смотри дальше", а `decltype(a + b)` — "тип возврата равен типу выражения `a + b`", и на этом моменте `a` и `b` уже определены (они в скобках левее), поэтому `decltype` может их использовать.
```cpp
template<typename T, typename U> 
auto add(T a, U b) -> decltype(a + b) 
{ 
	return a + b; 
}
```

```cpp
template<typename Container, typename Index>
auto access(Container& c, Index i) -> decltype(c[i]) {
    return c[i];
}
```


# Distinguish between () and {} when creating objects.

```cpp
Widget w1; // call default constructor

Widget w2 = w1; // not an assignment; calls copy ctor

w1 = w2; // an assignment; calls copy operator=
```
### 1. `Widget w1;` — Конструктор по умолчанию (Default Constructor)

- **Что происходит:** Создается новый объект `w1` типа `Widget`.
    
- **Как работает:** Поскольку никаких начальных значений не передано, компилятор вызывает **конструктор по умолчанию** (тот, который не принимает аргументов). Он выделяет память и задает объекту базовое состояние.
### `Widget w2 = w1;` — Конструктор копирования (Copy Constructor)

- **Что происходит:** Создается **новый** объект `w2`, который инициализируется данными из уже существующего объекта `w1`.
    
- **Почему это НЕ присваивание:** Несмотря на знак `=`, это именно _инициализация_, потому что объект `w2` только появляется на свет. Знак `=` здесь — это просто альтернативный синтаксис для `Widget w2(w1);` (так называемая _copy-initialization_).
    
- **Как работает:** Вызывается **конструктор копирования**. Он копирует все поля из `w1` в новый объект `w2`.
### 3. `w1 = w2;` — Оператор присваивания (Copy Assignment Operator)

- **Что происходит:** Значение объекта `w2` копируется в **уже существующий** объект `w1`.
    
- **Почему это присваивание:** Объект `w1` уже был создан на первой строчке. Сейчас мы не создаем ничего нового, а просто заменяем старые данные внутри `w1` на данные из `w2`.
    
- **Как работает:** Вызывается **оператор копирующего присваивания** (`operator=`). Перед тем как записать новые данные, он обычно очищает старые ресурсы, которые хранились в `w1` (например, освобождает динамическую память), чтобы избежать утечек.

Если совсем просто и без заумных терминов:

Старые данные из `w1` **полностью стираются**. Они исчезают.

Вместо них в `w1` записываются данные из `w2`.

Данные из w2 никуда не пропадают

```cpp
class Widget {
private:
	int x{ 0 }; // fine, x's default value is 0
	int y = 0; // also fine
	int z(0); // error!
};
```

```cpp
#include <iostream>
#include <vector>

class Widget {
public:
    Widget(int i, bool b): field1(i), field2(b) {}
    Widget(int i, double d): field1(i), field3(d) {}
    
    int field1;
    bool field2;
    double field3;
};

struct SWidget {
    SWidget(int i) {}
};


int main() {
    Widget w1(10.5, true); // w(10, 10) ambiguos calling (компилятор не знает какой конструктор приминить)
    Widget w2{15, true};
    Widget w3(10.5, 5.0);
    Widget w4{10, 5.0};
    
    SWidget w5(10.5);
    SWidget w6{10};
    
    std::cout << "w1 field1 " << w1.field1 << " w1 field2 " << w1.field2 << std::endl;
    std::cout << "w2 field1 " << w2.field1 << " w2 field2 " << w2.field2 << std::endl;
    
    int x(10.5); // 10
    double y{10.5}; // 10.5
    
    std::vector<int> v(5);   // vector из 5 элементов, каждый = 0
    std::vector<int> vv{5};   // vector из 1 элемента со значением 5!

    std::vector<int> v1(5, 2);   // vector из 5 элементов, каждый = 2
    std::vector<int> v2{5, 2};   // vector из 2 элемента со значением 5, 2!

    // Write C++ code here
    // v1[4] = 4;
    std::cout << v1[1] << std::endl;
    std::cout << v2[1];

    return 0;
}
```

# Prefer nullptr to 0 and NULL

`void*` — это адрес в памяти без информации о типе

```cpp
// C-style подход 
void process(void* data, int type); 

// C++-style подход через 
templates template<typename T> 
void process(T* data);
```

`nullptr` это `std::nullptr_t`

```cpp
void f(int i) { std::cout << "int version\n"; }
void f(void* p) { std::cout << "pointer version\n"; }

f(0);        // вызывает f(int)! компилятор видит целое число
f(NULL);     // тоже, скорее всего, f(int)! потому что NULL это 0 или 0L
f(nullptr);  // ВСЕГДА вызывает f(void*), потому что nullptr имеет свой тип
```

# Prefer alias declarations to typedefs

**синтаксис** 

```cpp
// FP is a synonym for a pointer to a function taking an int and // a const std::string& and returning nothing
typedef void (*FP)(int, const std::string&); // typedef

// same meaning as above
using FP = void (*)(int, const std::string&);// alias // declaration
```


`typedef` есть огромный минус: его **нельзя напрямую шаблонизировать**

```cpp

template<typename T> 
using MyAllocList = std::list<T, MyAlloc<T>>;
// MyAllocList<T>  is synonym for  std::list<T, MyAlloc<T>>

MyAllocList<Widget> lw; // client code
```

```cpp
template<typename T> 
struct MyAllocList 
{ 
	typedef std::list<T, MyAlloc<T>> type; 
};

MyAllocList<Widget> lw; // client code
```


# Prefer scoped enums to unscoped enums

 Unscoped enums (C++98-style)


```cpp
enum Color { black, white, red };
```

- Имена enumerator'ов **утекают** в область видимости, где объявлен enum → нельзя использовать те же имена рядом:

```cpp
auto white = false; // ошибка! white уже занято
```

```cpp
Color c = red;
if (c < 14.5) { ... }        // компилируется, хотя это бред
primeFactors(c);              // Color передаётся как std::size_t
```

- До C++11 **нельзя forward-declare**, если только не указан underlying type явно (`enum Color: std::uint8_t;`).

 Scoped enums (`enum class`, C++11)

```cpp
enum class Color { black, white, red };
```

- Имена **не утекают** — только через `Color::white`.
- **Нет неявных конвертаций** — только через `static_cast`:


```cpp
if (static_cast<double>(c) < 14.5) { ... }
```

- **Underlying type всегда известен** (по умолчанию `int`), поэтому scoped enum **всегда** можно forward-declare:

```cpp
enum class Status;               // ок, underlying type = int
enum class Status: std::uint32_t; // можно переопределить
```

- Это уменьшает зависимости компиляции: изменение enum (добавление enumerator'а) не требует перекомпиляции всего, что зависит от заголовка.

Когда unscoped всё же полезен

Работа с `std::tuple` через `std::get<N>` — неявная конвертация в `std::size_t` упрощает код:

```cpp
enum UserInfoFields { uiName, uiEmail, uiReputation };
auto val = std::get<uiEmail>(uInfo); // просто и понятно
```

Со scoped enum пришлось бы писать `static_cast<std::size_t>(...)` каждый раз — для этого делают constexpr-шаблон `toUType()`:

```cpp
template<typename E>
constexpr auto toUType(E enumerator) noexcept {
    return static_cast<std::underlying_type_t<E>>(enumerator);
}
// std::get<toUType(UserInfoFields::uiEmail)>(uInfo);
```

 Итог (Things to Remember)

1. C++98-style enum = **unscoped**.
2. Enumerators scoped enum видны только внутри enum; конвертация — только через cast.
3. Оба вида поддерживают явное указание underlying type. По умолчанию: scoped → `int`, unscoped → нет дефолта.
4. Scoped enum можно forward-declare всегда; unscoped — только если указан underlying type.

# Prefer deleted functions to private undefined ones

## Запрет копирования объектов (Классический кейс)

```cpp
#include <iostream>

class DatabaseConnection98 {
public:
    DatabaseConnection98() {
        std::cout << "Соединение установлено.\n";
    }

private:
    // 1. Объявляем в private, чтобы внешние клиенты не могли их вызвать.
    // 2. НЕ пишем тело (определения) функций.
    DatabaseConnection98(const DatabaseConnection98&); 
    DatabaseConnection98& operator=(const DatabaseConnection98&);
    
    // ДРУЖЕСТВЕННЫЙ КЛАСС (friend) имеет доступ к private секции!
    friend class BackupSystem98; 
};

class BackupSystem98 {
public:
    void makeBackup(const DatabaseConnection98& db) {
        // ОШИБКА НА ЭТАПЕ ЛИНКОВКИ!
        // Компилятор разрешает этот вызов, так как BackupSystem98 — друг (friend).
        // Но при сборке линкер скажет: "Не могу найти тело DatabaseConnection98(const DatabaseConnection98&)"
        DatabaseConnection98 copyOfDb(db); 
    }
};

class DatabaseConnection11 {
public:
    DatabaseConnection11() {
        std::cout << "Соединение установлено.\n";
    }

    // Ключевое слово = delete появилось в стандарте C++11. 
    // Оно указывает компилятору: «Если кто-то в коде попытается 
    // скопировать один объект этого класса в другой через знак =, заблокируй 
    // еще на этапе компиляции и выдай ошибку».
    
    //Copy Constructor
    DatabaseConnection11(const DatabaseConnection11&) = delete;
    
    // Copy assigment operator
    DatabaseConnection11& operator=(const DatabaseConnection11&) = delete;
    
    friend class BackupSystem11;
};

class BackupSystem11 {
public:
    void makeBackup(const DatabaseConnection11& db) {
        // МГНОВЕННАЯ ОШИБКА КОМПИЛЯЦИИ (не линковки!):
        // "DatabaseConnection11::DatabaseConnection11(const DatabaseConnection11&)" is deleted.
        // Ошибка ловится сразу, даже несмотря на то, что это класс-friend.
        
        // DatabaseConnection11 copyOfDb(db); // Раскомментируйте для проверки
    }
};

int main() {
    DatabaseConnection98 db1;
    
    DatabaseConnection11 db2;
    //DatabaseConnection11 db3(db2);
    
    // DatabaseConnection98 db2(db1); 
    // ^ ОШИБКА КОМПИЛЯЦИИ: "DatabaseConnection98::DatabaseConnection98" is inaccessible.
    // Ошибка понятна, но компилятор жалуется на ДОСТУП (private), а не на саму суть запрета.
}
```

## Запрет нежелательных приведений типов (Обычные функции)

```cpp
#include <iostream>

// Наша основная функция — принимает ТОЛЬКО целые числа.
bool isLuckyNumber(int number) {
    return number == 7;
}

// Запрещаем вызов функции с типом char (например, isLuckyNumber('a'))
bool isLuckyNumber(char) = delete;

// Запрещаем вызов функции с типом bool (например, isLuckyNumber(true))
bool isLuckyNumber(bool) = delete;

// Запрещаем вызов с double. 
// Важно: тип float при вызове тоже пойдет сюда, так как компилятор 
// предпочитает приводить float к double, а не к int.
bool isLuckyNumber(double) = delete;

int main() {
    isLuckyNumber(10);     // ОТЛИЧНО: вызывается isLuckyNumber(int)
    
    // isLuckyNumber('a');   // ОШИБКА КОМПИЛЯЦИИ: вызов удаленной функции (isLuckyNumber(char))
    // isLuckyNumber(true);  // ОШИБКА КОМПИЛЯЦИИ: вызов удаленной функции (isLuckyNumber(bool))
    // isLuckyNumber(3.5);   // ОШИБКА КОМПИЛЯЦИИ: вызов удаленной функции (isLuckyNumber(double))
    // isLuckyNumber(3.5f);  // ОШИБКА КОМПИЛЯЦИИ: float приводится к double, которая удалена!
}
```

## Запрет некорректных специализаций шаблонов

```cpp
#include <iostream>

class Widget {
public:
    // Универсальный шаблон для обработки любых указателей
    template<typename T>
    void processPointer(T* ptr) {
        std::cout << "Обработка указателя на полезные данные.\n";
    }
};

// Выносим специализации за пределы класса (на уровень пространства имен) и УДАЛЯЕМ их.

// Запрещаем обрабатывать нетипизированные указатели void*
template<>
void Widget::processPointer<void>(void*) = delete;

// Запрещаем обрабатывать C-style строки (указатели char*)
template<>
void Widget::processPointer<char>(char*) = delete;
template<>
void Widget::processPointer<const char>(const char*) = delete;

int main() {
    Widget w;
    int x = 42;
    
    w.processPointer(&x); // ОТЛИЧНО: Скомпилируется, T = int
    
    // нетепизированый указатель
    // не ссылаеться ни на какой тип 
    // int* pv = &x ссылаеться на int типа
    // void* pv = &x ссылаеться ни на какой тип
    void* pv = &x;
    // w.processPointer(pv); // ОШИБКА КОМПИЛЯЦИИ: вызов удаленного шаблона <void>
    
    // w.processPointer("Hello"); // ОШИБКА КОМПИЛЯЦИИ: вызов удаленного шаблона <const char>
}
```

# Declare overriding functions override

В C++ виртуальные функции позволяют вызывать методы дочернего класса (Derived) через указатель на базовый класс (Base). Однако совершить ошибку при переопределении (overriding) невероятно легко: достаточно пропустить одну деталь в сигнатуре, и вместо переопределения вы получите совершенно новую функцию, а компилятор при этом промолчит.

**Решение C++11:** Всегда используйте ключевое слово **`override`** для функций в наследниках, которые должны переопределять виртуальные функции родителя.

## В чем сложность переопределения (overriding)?

Чтобы компилятор связал функцию наследника с функцией родителя, должны совпасть **6 условий**:

1. Функция в базовом классе обязана быть виртуальной (`virtual`).
2. Имена функций должны быть абсолютно идентичны.
3. Типы параметров должны совпадать на 100%.
4. Константность (`const`) функций должна быть одинаковой.
5. Типы возвращаемых значений и спецификации исключений должны быть совместимы.
6. **(Новое в C++11)** Референтные квалификаторы (`&` или `&&`) функций должны совпадать.

Если нарушить хотя бы одно из этих требований, переопределения не произойдет. В C++98 это приводило к «молчаливым» багам в логике программы, которые было крайне тяжело отыскать.

## Код-пример 1: Тихие ошибки (C++98) против жесткого контроля (`override` в C++11)

Ниже представлен полный, готовый к компиляции код, который наглядно показывает, как легко ошибиться без `override`, и как этот спецификатор мгновенно спасает ситуацию.

```cpp
#include <iostream>
#include <memory>

class Base {
public:
    virtual ~Base() = default;

    // Четыре виртуальные функции в базовом классе
    virtual void mf1() const { std::cout << "Base::mf1 (const)\n"; }
    virtual void mf2(int x)  { std::cout << "Base::mf2 (int)\n"; }
    virtual void mf3() &     { std::cout << "Base::mf3 (lvalue)\n"; }
    void mf4() const         { std::cout << "Base::mf4 (not virtual!)\n"; } // Не virtual!
};

// ==========================================
// Сценарий А: Тихие ошибки (стиль C++98)
// ==========================================
class BadDerived : public Base {
public:
    // ОШИБКА 1: Пропущена константность (const)
    virtual void mf1() { std::cout << "BadDerived::mf1 (no const)\n"; }

    // ОШИБКА 2: Другой тип параметра (unsigned int вместо int)
    virtual void mf2(unsigned int x) { std::cout << "BadDerived::mf2 (unsigned int)\n"; }

    // ОШИБКА 3: Другой референтный квалификатор (&& вместо &)
    virtual void mf3() && { std::cout << "BadDerived::mf3 (rvalue)\n"; }

    // ОШИБКА 4: Базовый метод вообще НЕ виртуальный
    void mf4() const { std::cout << "BadDerived::mf4 (const)\n"; }
};

// ==========================================
// Сценарий Б: Строгий контроль C++11 (Раскомментируйте для проверки ошибок компилятора)
// ==========================================
/*
class GoodDerived : public Base {
public:
    // Компилятор сразу выдаст ошибку, так как в Base нет чисто виртуальной "void mf1()" (без const)
    void mf1() override; 

    // Ошибка: типы аргументов не совпадают
    void mf2(unsigned int x) override; 

    // Ошибка: не совпадают квалификаторы ссылок & и &&
    void mf3() && override; 

    // Ошибка: Base::mf4() не является виртуальной
    void mf4() const override; 
};
*/

// Правильная реализация GoodDerived, которая компилируется:
class GoodDerived : public Base {
public:
    void mf1() const override { std::cout << "GoodDerived::mf1 (const)\n"; }
    void mf2(int x) override  { std::cout << "GoodDerived::mf2 (int)\n"; }
    void mf3() & override     { std::cout << "GoodDerived::mf3 (lvalue)\n"; }
    // Для mf4 мы должны сделать ее virtual в Base, чтобы переопределить здесь
};

int main() {
    std::unique_ptr<Base> ptr = std::make_unique<BadDerived>();
    
    std::cout << "--- Вызовы через указатель на Base (C++98-стиль ошибок) ---\n";
    ptr->mf1(); // Вызовет Base::mf1! (Хотя мы думали, что переопределили её в BadDerived)
    ptr->mf2(10); // Вызовет Base::mf2!
    
    return 0;
}
```

## Что такое референтные квалификаторы (`&` и `&&`) для методов?

Это относительно редкая, но мощная фича C++11. Она позволяет вызывать разные версии одного и того же метода в зависимости от того, является ли сам объект **lvalue** (постоянным объектом с именем) или **rvalue** (временным объектом без имени, «кадавром»).

### Проблема неэффективного копирования

Представьте класс `Widget`, который хранит тяжелый массив данных `std::vector<double>`. Мы хотим дать пользователю доступ к этим данным:


```cpp
#include <iostream>
#include <vector>
#include <utility>

class Widget {
public:
    using DataType = std::vector<double>;

    Widget() : values(1000000, 1.0) {} // Создаем тяжелый вектор

    // Традиционный геттер возвращает ссылку
    DataType& data() { return values; }

private:
    DataType values;
};

Widget makeWidget() {
    return Widget(); // Фабрика, возвращает временный объект (rvalue)
}

int main() {
    Widget w;
    auto vals1 = w.data(); // 1. Нормальный объект 'w'. Копирование вектора неизбежно.
    
    // 2. Временный объект! 
    // makeWidget() создает Widget, мы берем его данные и... полностью КОПИРУЕМ их в vals2.
    // Сразу после этого временный Widget уничтожается вместе со своим внутренним вектором.
    // Это гигантская и глупая трата ресурсов! Было бы круче применить move-семантику.
    auto vals2 = makeWidget().data(); 
}
```

## Решение: Оптимизация через `&` и `&&` перегрузки

Мы можем написать две версии метода `data()`: одну для постоянных объектов, другую — для временных. Во втором случае мы сможем безопасно «вытащить» данные с помощью `std::move`.


```cpp
#include <iostream>
#include <vector>
#include <utility>

class OptimizedWidget {
public:
    using DataType = std::vector<double>;

    OptimizedWidget() : values(1000000, 1.0) {}

    // Метод с суффиксом '&' вызывается ТОЛЬКО для lvalue (постоянных объектов)
    DataType& data() & {
        std::cout << "Вызван lvalue data() -> Копирование\n";
        return values;
    }

    // Метод с суффиксом '&&' вызывается ТОЛЬКО для rvalue (временных объектов)
    DataType data() && {
        std::cout << "Вызван rvalue data() -> Перемещение (Move)\n";
        return std::move(values); // Перемещаем тяжелый вектор, предотвращая копирование!
    }

private:
    DataType values;
};

OptimizedWidget makeWidget() {
    return OptimizedWidget();
}

int main() {
    OptimizedWidget w;
    
    auto vals1 = w.data();             // Вызовет data() &, данные скопируются.
    auto vals2 = makeWidget().data();  // Вызовет data() &&, данные БЫСТРО переместятся!
}
```

## Что нужно запомнить:

1. **Всегда пишите `override`** у переопределяемых виртуальных функций. Это спасет от многочасовых поисков глупых опечаток.
    
2. `override` и `final` — это **контекстные ключевые слова**. Они зарезервированы только в конце объявлений функций. Вы можете продолжать использовать переменные или функции с именем `override` в старом коде, это ничего не сломает.
    
3. Референтные квалификаторы (`&` и `&&`) настраивают работу функций-членов для постоянных (`lvalue`) и временных (`rvalue`) объектов, позволяя внедрять агрессивную move-оптимизацию "под капотом".

# Prefer const_iterators to iterators

find(cbing, cend) возрощает конатснтый итератор

в константом итератоне мы не может менять обьекты

Функция `cend()` (как и обычный `end()`) возвращает итератор, который указывает **не на последний элемент, а на воображаемую ячейку СРАЗУ ПОСЛЕ последнего элемента**.

В C++ это называется **полуоткрытым интервалом** и обозначается математически как $[cbegin, cend)$. То есть первый элемент включается в диапазон, а элемент, на который указывает `cend()`, — нет.

### Визуальная схема контейнера

Представьте, что у нас есть вектор из 4 элементов: `std::vector<int> v = {10, 20, 30, 40};`

В памяти это выглядит следующим образом:

```
 Индексы:     [0]     [1]     [2]     [3]      [За границей]
 Элементы:  |  10  |  20  |  30  |  40  |  [???]  |
              ▲                            ▲
              │                            │
          cbegin()                      cend()
     (указывает на 10)           (указывает за 40)
```

### Почему `cend()` указывает «в пустоту»?

Для такого решения у создателей C++ было две важнейшие причины:
#### 1. Идеальное условие для циклов

Если бы `cend()` указывал на последний элемент (на число `40`), то стандартный цикл `for` писать было бы крайне неудобно. Благодаря тому, что `cend()` указывает за границу, проверка «дошли ли мы до конца» пишется изящно и просто с помощью оператора `!=`:


```cpp
// Цикл работает, пока итератор 'it' НЕ дошел до границы 'cend'
for (auto it = v.cbegin(); it != v.cend(); ++it) {
    std::cout << *it << " "; 
}
```
## пример cpp98 cpp11 cpp14

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <iterator>

// ============================================================================
// Вспомогательный шаблон для C++11 (в C++11 забыли добавить не-членный cbegin)
// ============================================================================
namespace MyStd {
    // Если мы пишем код строго в C++11, нам нужно реализовать не-членный cbegin вручную.
    // Принимая константную ссылку на контейнер (const C&), вызов std::begin(container)
    // гарантированно вернет const_iterator (или pointer-to-const для встроенных массивов).
    template <typename C>
    auto cbegin(const C& container) -> decltype(std::begin(container)) {
        return std::begin(container);
    }

    template <typename C>
    auto cend(const C& container) -> decltype(std::end(container)) {
        return std::end(container);
    }
}

// ============================================================================
// Максимально обобщенный шаблонный метод (Стиль C++14 / Modern C++)
// ============================================================================
template <typename Container, typename Value>
void findAndInsert(Container& container, const Value& targetVal, const Value& insertVal) {
    // Используем using-объявления для ADL (Argument-Dependent Lookup).
    // В реальном C++14 мы берем std::cbegin. В C++11 используем наш кастомный MyStd.
    using std::cbegin;
    using std::cend;

    // Ищем первый элемент, равный targetVal, используя const_iterator
    auto it = std::find(cbegin(container), cend(container), targetVal);

    // Вставляем новое значение. Метод insert в C++11/14 отлично принимает const_iterator!
    container.insert(it, insertVal);
}

int main() {
    // ------------------------------------------------------------------------
    // 1. Демонстрация проблемы C++98 (концептуальный, но нерабочий/сложный код)
    // ------------------------------------------------------------------------
    std::vector<int> values98 = { 1970, 1980, 1983, 1990 };
    
    // В C++98 нам приходилось писать тонны явных приведений типов:
    // std::vector<int>::const_iterator ci = std::find(static_cast<std::vector<int>::const_iterator>(values98.begin()), ...);
    // values98.insert(static_cast<std::vector<int>::iterator>(ci), 1998); // ОШИБКА: нет легального каста обратно!
    
    // Поэтому в C++98 все просто использовали обычные итераторы:
    std::vector<int>::iterator it98 = std::find(values98.begin(), values98.end(), 1983);
    values98.insert(it98, 1998); // Работает, но нарушает логическую константность чтения

    // ------------------------------------------------------------------------
    // 2. Изящное решение в C++11 (для стандартных контейнеров)
    // ------------------------------------------------------------------------
    std::vector<int> values11 = { 1970, 1980, 1983, 1990 };
    
    // Легко получаем const_iterator через cbegin()/cend()
    auto it11 = std::find(values11.cbegin(), values11.cend(), 1983);
    
    // insert без проблем принимает const_iterator в качестве позиции
    values11.insert(it11, 1998); 

    std::cout << "Результат работы в C++11: ";
    for (int val : values11) {
        std::cout << val << " ";
    }
    std::cout << "\n";

    // ------------------------------------------------------------------------
    // 3. Универсальный шаблонный подход (C++14 и наш кастомный cbegin для C++11)
    // ------------------------------------------------------------------------
    std::vector<int> genericVector = { 1970, 1980, 1983, 1990 };
    
    // Шаблон идеально отрабатывает для вектора
    findAndInsert(genericVector, 1983, 1998);

    std::cout << "Результат универсального шаблона: ";
    for (int val : genericVector) {
        std::cout << val << " ";
    }
    std::cout << "\n";

    return 0;
}
```
## cbegin cend

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main() {
    // 1. Создаем обычный, НЕ константный вектор. Мы можем делать с ним что угодно.
    const std::vector<int> numbers = {1, 2, 3};

    // 2. Создаем "окно просмотра" (const_iterator) для безопасного чтения
    auto reader = numbers.cbegin(); 

    // *reader = 10; // ОШИБКА компилятора! "Окно просмотра" защищает данные от изменения.
    std::cout << "Читаем через const_iterator: " << *reader << "\n"; // Выведет 1

    // 3. А теперь меняем сам вектор напрямую! Ему ничего не мешает, он не константный.
    //numbers[0] = 99; // Работает без проблем!
    //numbers.push_back(4); // Тоже работает!

    // Наш вектор успешно изменился:
    std::cout << "Измененное значение в векторе: " << numbers[0] << "\n"; // Выведет 99
    
    auto it = std::find(numbers.cbegin(), numbers.cend(), 999); // Ищем число, которого нет

    if (it != numbers.cend()) {
        // Этот код НЕ выполнится, так как элемент не найден
        std::cout << "Нашли элемент: " << *it << "\n";
    } else {
        // Выполнится эта ветка
        std::cout << "Число 999 не найдено в векторе!\n";
    }

    return 0;
}
```

# Declare functions noexcept if they won't emit exceptions

<h1>Зачем вообще noexcept</h1>
когда  в сигнатури функии есть **`noexcep`** компилятор оптимизирует функцию чтоб убрать с нее логику выброса исклюбчения значит если мы не ставим **`noexcept`** компилятор невидимо ставитм дополнительную логику к нашей функции да и не только одной в к всем функий которые не и меет такой сигратуры **`noexcept`**

В C++98 exception specifications (`throw(int, char)` и т.п.) компиляторы почти не помогали следить за **`согласованностью`**, поэтому все в итоге забили. В C++11 придумали проще: либо функция **точно** не кинет исключение (`noexcept`), либо может кинуть (без пометки). Черное/белое, без полутонов.


```cpp
int f(int x) throw(); // C++98 style — устарело
int f(int x) noexcept; // C++11 style — так и надо
```

`noexcept` — часть **интерфейса** функции, как и `const` для метода. Если ты знаешь, что функция не кинет исключение — и не помечаешь её `noexcept` — это просто плохой дизайн интерфейса.

<h1>Что компилятор добавляет в функции без noexcept?</h1>
Когда компилятор видит обычную функцию, он рассуждает так: _«Внутри этой функции (или тех, что она вызывает) может произойти сбой. Если вылетит исключение, я обязан гарантировать, что все созданные к этому моменту локальные объекты будут правильно уничтожены (вызовутся их деструкторы), иначе сгорит память»_.

Поэтому для каждой функции без `noexcept` компилятор делает две вещи:

1. **Генерирует «таблицы развертывания стека» (Unwind Tables):** Это скрытые структуры данных, в которых записано: _«Если исключение вылетело на строке X, нужно уничтожить объект А, если на строке Y — объекты А и Б»_. Эти таблицы увеличивают размер бинарного файла (код "толстеет").
2. **Создает невидимые блоки обертки (похожие на `try-catch`):** Вокруг вызовов других функций создаются невидимые переходы. Если вызываемая функция выбросит исключение, управление передается специальному коду, который чистит стек этой функции и передает исключение выше по цепочке.

> Если у тебя в программе тысячи мелких функций без `noexcept`, компилятор для каждой из них создает этот невидимый «страховочный трос». Это тратит память и мешает процессору оптимально выполнять код.

<h1>Что происходит, когда мы пишем noexcept?</h1>

Когда ты явно говоришь компилятору `noexcept`, ты заявляешь: _«Я гарантирую, что отсюда ничего не вылетит»_.

Компилятор с облегчением **выбрасывает всю скрытую логику страховки**.

- Ему больше не нужно строить сложные таблицы для развертывания этой функции.
- Ему не нужно генерировать невидимый защитный код вокруг вызовов внутри этой функции.
- **Главный бонус:** Компилятор теперь может спокойно делать **инлайнинг (inlining)** — то есть встраивать код этой функции прямо в место вызова, не боясь нарушить логику обработки исключений. Это дает колоссальный прирост скорости.

<h1>Что реально происходит при исключении</h1>

Если исключение всё-таки вылетает из функции вопреки спецификации:

- **C++98 `throw()`**: стек **гарантированно разворачивается** (unwind) до вызова `std::unexpected`/`std::terminate`.
- **C++11 `noexcept`**: стек **может быть развёрнут, а может и нет** — компилятору не обязательно оставлять стек в «разворачиваемом» состоянии.

Из-за этого компилятор с `noexcept` может **не готовить откат** объектов (не следить, что всё уничтожается в обратном порядке конструирования) — а значит генерирует более компактный и быстрый код.

```cpp
RetType function(params) noexcept; // самый оптимизируемый вариант
RetType function(params) throw();  // хуже
RetType function(params);          // тоже хуже (без спецификации вообще)
```

<h1>Главный кейс: move-операции и std::vector</h1>

Когда `std::vector` растёт (`push_back` при `size == capacity`), он должен перенести старые элементы в новый чанк памяти.

- **C++98**: перенос = **копирование** старых элементов + удаление старых. Так гарантируется strong exception safety: если копирование где-то упадёт — оригинальный vector остаётся нетронутым (старые элементы ещё живы).
- **C++11 (наивно)**: было бы круто заменить копирование на **move** (быстрее). Но если move n-го элемента упадёт с исключением, а элементы 0..n-1 уже перемещены (испорчены) — откатить назад может быть невозможно. Гарантия сломана.

**Решение**: `push_back` использует "**move if you can, but copy if you must**":

cpp

```cpp
std::vector<Widget> vw;
Widget w;
vw.push_back(w); // добавление в vector
```

Если move-конструктор `Widget` помечен `noexcept` → vector **будет двигать** элементы (быстро). Если move-конструктор **не** noexcept → vector **скопирует** (медленнее, но безопасно).

Как это работает под капотом:

```
push_back → std::move_if_noexcept → std::is_nothrow_move_constructible
```

Компилятор сам проставляет этот type trait в зависимости от того, объявлен ли move-конструктор `noexcept` (или `throw()`).

Та же логика в `std::vector::reserve`, `std::deque::insert` и других функциях со strong exception guarantee из C++98.

Когда vector переносит **старые** элементы в новую память, он должен выбрать: **copy** или **move**. У него для этого есть простое правило внутри (грубо говоря):

```cpp
if (move-конструктор noexcept) {
    используем move();      // безопасно — move гарантированно не кинет исключение
} else {
    используем copy();      // безопаснее оставить оригинал нетронутым
}
```

```cpp
#include <iostream>
#include <vector>

// ===== Класс БЕЗ noexcept на move-конструкторе =====
class WidgetThrowing {
public:
    WidgetThrowing() { std::cout << "  [ctor] default\n"; }

    // Copy-конструктор
    WidgetThrowing(const WidgetThrowing&) {
        std::cout << "  [COPY] сработало копирование\n";
    }

    // Move-конструктор БЕЗ noexcept (компилятор не доверяет)
    WidgetThrowing(WidgetThrowing&&) /* тут нет noexcept! */ {
        std::cout << "  [move] move-ctor вызван, но он не noexcept\n";
    }
};

// ===== Класс С noexcept на move-конструкторе =====
class WidgetSafe {
public:
    WidgetSafe() { std::cout << "  [ctor] default\n"; }

    WidgetSafe(const WidgetSafe&) {
        std::cout << "  [COPY] сработало копирование\n";
    }

    // Move-конструктор С noexcept — vector будет ему доверять
    WidgetSafe(WidgetSafe&&) noexcept {
        std::cout << "  [MOVE] сработал move (noexcept!)\n";
    }
};

template <typename T>
void demo(const char* name) {

// так работает emplace_back()
// std::vector<Widget> v;

// v.emplace_back();        // 0 аргументов — вызовет Widget()
// v.emplace_back(5);       // 1 аргумент — вызовет Widget(5)
// v.emplace_back(1, 2.5);  // 2 аргумента — вызовет Widget(1, 2.5)

    std::cout << "=== " << name << " ===\n";
    std::vector<T> v;
    v.reserve(2); // сначала capacity = 1

    std::cout << "-- добавляем 1-й элемент --\n";
    v.emplace_back(); // одна операция: конструктор вызывается ПРЯМО в памяти vector'а

    std::cout << "-- добавляем 2-й элемент --\n";
    v.emplace_back();  // одна операция: конструктор вызывается ПРЯМО в памяти vector'а
                     // вот тут и происходит перенос старого элемента
    
    std::cout << "-- добавляем 3-й элемент --\n";
    v.emplace_back(); // одна операция: конструктор вызывается ПРЯМО в памяти vector'а
                     // вот тут и происходит перенос старого элемента

    std::cout << "\n";
}

template <typename T>
void demo2(const char* name) {
    std::cout << "=== " << name << " ===\n";
    std::vector<T> v;
    v.reserve(2); // capacity = 1

    T w1; // <-- ЭТО отдельная операция! Тут вызывается default-конструктор
    std::cout << "-- push_back w1 --\n";
    v.push_back(w1);

    T w2; // <-- ЭТО отдельная операция! Тут вызывается default-конструктор
    std::cout << "-- push_back w2  --\n";
    v.push_back(w2); // тут и происходит перенос старого элемента
    
    T w3; // <-- ЭТО отдельная операция! Тут вызывается default-конструктор
    std::cout << "-- push_back w3  --\n";
    v.push_back(w3); // тут и происходит перенос старого элемента

    std::cout << "\n";
}

int main() {
    demo<WidgetThrowing>("WidgetThrowing (move БЕЗ noexcept)");
    demo<WidgetSafe>("WidgetSafe (move С noexcept)");
    
    std::cout << "==============================================" << "\n";
    
    demo2<WidgetThrowing>("WidgetThrowing (move БЕЗ noexcept)");
    demo2<WidgetSafe>("WidgetSafe (move С noexcept)");
}
```

<h1>swap — ещё один важный кейс</h1>

`swap` активно используется в STL-алгоритмах и в copy-assignment операторах, поэтому оптимизация через `noexcept` там особенно ценна.

Фишка: **noexcept у swap для составных типов зависит от noexcept у swap для их частей** — это называется **conditional noexcept**.

cpp

```cpp
template <class T, size_t N>
void swap(T (&a)[N], T (&b)[N]) noexcept(noexcept(swap(*a, *b)));

template <class T1, class T2>
struct pair {
    void swap(pair& p) noexcept(noexcept(swap(first, p.first)) &&
                                 noexcept(swap(second, p.second)));
};
```

Т.е. `swap` для `std::pair<Widget, Widget>` будет noexcept **только если** `swap` для `Widget` — noexcept. А значит `swap` для массива массивов `Widget` тоже зависит от этого. Вывод: **автор `Widget::swap` определяет цепочку noexcept выше по стеку типов** — стоит делать swap noexcept, если реально можешь.

<h1>Осторожно: noexcept — это обещание навсегда</h1>

Оптимизация — это хорошо, но **корректность важнее**. `noexcept` — часть интерфейса: если потом захочешь его снять — это будет breaking change для клиентского кода.

Если объявил `noexcept`, а потом понял, что implementation может кинуть исключение — варианты все плохие:

1. Убрать `noexcept` (ломаешь интерфейс).
2. Оставить `noexcept`, но пропустить исключение → **`std::terminate`** при первом же реальном throw.
3. Не трогать implementation, забить на то, что хотел исправить.

**Большинство функций exception-neutral** — сами не кидают, но вызывают что-то, что может кинуть. Такие функции **никогда** не должны быть `noexcept`, т.к. пропускают чужое исключение дальше по стеку.

cpp

```cpp
void setup();   // объявлены где-то ещё, без noexcept
void cleanup();

void doWork() noexcept {
    setup();    // не noexcept, но по факту не кидает
    // ... работа ...
    cleanup();  // аналогично
}
```

Это легально — компилятор не проверяет и не ругается на несоответствие. Например `setup`/`cleanup` могут быть из C-библиотеки или старого C++98-кода без noexcept-разметки (см. `std::strlen` — тоже без noexcept).

<h1>Wide contract vs Narrow contract</h1>

- **Wide contract** — функция без предусловий, можно звать в любом состоянии программы с любыми аргументами. Никогда не UB.
- **Narrow contract** — есть предусловия; нарушишь — получишь undefined behavior.

Для wide contract пометить `noexcept`, если функция реально не кидает — просто и однозначно.

Для narrow contract сложнее:

cpp

```cpp
void f(const std::string& s) noexcept; // precondition: s.length() <= 32
```

Если хочешь **проверять** precondition (для дебага/тестов) и **репортить** нарушение через исключение — это несовместимо с `noexcept` (кинутое исключение = `terminate`). Поэтому библиотечные дизайнеры обычно **резервируют `noexcept` только для wide contract функций**.

<h1>Что noexcept по умолчанию</h1>

- **Деструкторы** (пользовательские и сгенерированные компилятором) — implicitly `noexcept` по умолчанию.
- **operator delete / operator delete[]** — тоже implicitly noexcept.

Исключение: если у класса есть член, чей деструктор явно помечен `noexcept(false)` — тогда деструктор класса тоже не noexcept. Такое редкость, в стандартной библиотеке таких нет. Если деструктор объекта в контейнере/алгоритме STL кинет исключение — UB.

<h1>Итог (Things to Remember)</h1>

1. `noexcept` — часть интерфейса функции, клиенты могут на него полагаться.
2. `noexcept`-функции оптимизируются лучше, чем не-noexcept.
3. `noexcept` особенно ценен для: **move-операций, swap, деструкторов, memory deallocation функций**.
4. Большинство функций **exception-neutral** и НЕ должны быть noexcept.
5. `noexcept` стоит навешивать только если готов держать это обещание **надолго** — снять его потом больно.

# Use constexpr whenever possible

<h1>Что такое constexpr</h1>

`constexpr` — одно из самых запутанных слов в C++11, потому что для объектов и для функций оно означает разные вещи.

- Для **объектов** — это "усиленный const": значение не просто константа, оно известно **во время компиляции**.
- Для **функций** — это "функция, которая _может_ дать результат во время компиляции, если её аргументы известны во время компиляции". Никаких гарантий, что результат всегда будет const или всегда будет вычислен на этапе компиляции — это фича, а не баг.

<h1>Case 1: constexpr объекты</h1>

Такие объекты всегда `const`, и их значение известно на этапе трансляции (компиляция + линковка, но для нас это просто "компиляция").

```cpp
int sz;                          // обычная переменная, значение неизвестно компилятору

constexpr auto arraySize1 = sz;  // ОШИБКА! sz не константа времени компиляции
std::array<int, sz> data1;       // ОШИБКА! то же самое

constexpr auto arraySize2 = 10;  // ОК, 10 — константа времени компиляции
std::array<int, arraySize2> data2; // ОК
```

Важно: `const` **не даёт** такой гарантии!

```cpp
int sz;
const auto arraySize = sz;         // ОК, arraySize — это const-копия sz
std::array<int, arraySize> data;   // ОШИБКА! значение arraySize неизвестно во время компиляции
```

<h1>Вывод по Case 1</h1>

```
Все constexpr объекты — это const.
Но не все const объекты — это constexpr.
```

Если компилятору нужно гарантированно знать значение переменной на этапе компиляции (размер массива, шаблонный параметр, enum-значение, alignas и т.д.) — нужен именно `constexpr`, а не `const`.

Пример

```cpp
#include <iostream>
#include <array>

int get_number_from_user() {
    return 5; // Представим, что это ввод пользователя
}

int main() {
    // 1. Обычная const-переменная:
    const int a = get_number_from_user(); 
    // a нельзя менять, но значение становится известно ТОЛЬКО при запуске программы.
    // std::array<int, a> arr1; // ОШИБКА! Компилятор еще не знает, чему равно 'a'.

    // 2. constexpr-переменная:
    constexpr int b = 5 * 10; 
    // Компилятор сам посчитал 50 еще до того, как программа скомпилировалась.
    std::array<int, b> arr2; // ОК! Размер массива известен зарание (50).

    return 0;
}
```

Итог

`Для переменных`

> Главное правило `constexpr`  вычисляеться во время компиляции если компилятору извесно значение во время компиляции то это будет `constexpr`

`Для функций`

> **Ключевое слово `constexpr` у функции НЕ гарантирует, что она будет вычислена во время компиляции!**

Оно лишь дает компилятору **ВОЗМОЖНОСТЬ** выполнить ее во время компиляции, **ЕСЛИ** её результат нужен там, где требуется константа времени компиляции (например, в качестве размера `std::array`).


<h1>Case 2: constexpr функции</h1>

Правило простое:

- Если аргументы **известны во время компиляции** → результат вычисляется во время компиляции.
- Если аргументы **известны только во время выполнения** → функция работает как обычная, результат считается в runtime.

Т.е. не нужно писать две версии функции — одна и та же constexpr-функция обслуживает оба случая.

```cpp
constexpr int pow(int base, int exp) noexcept
{
    return (exp == 0 ? 1 : base * pow(base, exp - 1)); // C++11: только один return,
                                                        // поэтому тернарник + рекурсия
}

constexpr auto numConds = 5;
std::array<int, pow(3, numConds)> results; // pow посчитан на этапе компиляции!

// Но также можно вызвать и в рантайме:
auto base = readFromDB("base");   // значение известно только в рантайме
auto exp  = readFromDB("exponent");
auto baseToExp = pow(base, exp);  // теперь pow считается в рантайме
```

В C++14 ограничения ослаблены — можно писать почти обычный код (циклы, несколько statement'ов):

```cpp
constexpr int pow(int base, int exp) noexcept // C++14
{
    auto result = 1;
    for (int i = 0; i < exp; ++i) result *= base;
    return result;
}
```

<h1>Примеры constexpr переменые и функции</h1>

```cpp
#include <iostream>
#include <array>

const int get_number_from_user() {
    return 5; // Представим, что это ввод пользователя
}

// Функция может быть вычислена на этапе компиляции
constexpr int square(int x) {
    return x * x;
}

int main() {
    // Случай A
    // 1. Обычная const-переменная:
    const int a = get_number_from_user(); 
    // a нельзя менять, но значение становится известно ТОЛЬКО при запуске программы.
    // std::array<int, a> arr1; // ОШИБКА! Компилятор еще не знает, чему равно 'a'.

    // 2. constexpr-переменная:
    int x1 = 10;
    int x2 = 20;
    // constexpr int b = x1 * x2; // we can't x1 * x2 is runtime;
    
    constexpr int x3 = 10;
    constexpr int x4 = 20;
    // const
    
    constexpr int b = x3 * x4;
    // we can becouse x3 x4 is compile time
    
    // Компилятор сам посчитал 50 еще до того, как программа скомпилировалась.
    std::array<int, b> arr2; // ОК! Размер массива известен зарание.
    
    // Случай A: Аргумент известен при компиляции
    constexpr int size = square(5); // Вычислится в 25 во время компиляции
    std::array<int, size> data;      // ОК, размер 25
    
    //---------------------------------------------
    
    // Случай B: Аргумент известен только в runtime
    int n;
    std::cin >> n;
    int result = square(n); // Переключается на обычный вызов во время работы программы!

    std::cout << "Square: " << result << '\n';

    return 0;
}
```
<h1>Ограничение: только литеральные типы</h1>

constexpr-функции могут принимать и возвращать только **литеральные типы** — то есть типы, чьи значения могут быть определены во время компиляции.

- В C++11 все встроенные типы, кроме `void`.
- Пользовательские типы тоже могут быть литеральными, если их конструкторы и методы — constexpr.

```cpp
class Point {
public:
    constexpr Point(double xVal = 0, double yVal = 0) noexcept
    : x(xVal), y(yVal) {}

    constexpr double xValue() const noexcept { return x; }
    constexpr double yValue() const noexcept { return y; }

    void setX(double newX) noexcept { x = newX; } // не constexpr в C++11:
    void setY(double newY) noexcept { y = newY; } // 1) меняет объект (constexpr-методы неявно const)
                                                   // 2) возвращает void (не литеральный тип в C++11)
private:
    double x, y;
};
```

Если конструктор и геттеры constexpr — можно создавать объекты и вызывать функции над ними прямо во время компиляции:


```cpp
constexpr Point p1(9.4, 27.7); // конструктор "выполняется" на этапе компиляции
constexpr Point p2(28.8, 5.3);

constexpr Point midpoint(const Point& p1, const Point& p2) noexcept
{
    return { (p1.xValue() + p2.xValue()) / 2,
             (p1.yValue() + p2.yValue()) / 2 };
}

constexpr auto mid = midpoint(p1, p2); // mid тоже constexpr, лежит в read-only памяти!
```

<h1>C++14: constexpr сеттеры</h1>

В C++14 сняты оба ограничения (implicit const и запрет void), поэтому можно писать даже изменяющие методы:

cpp

```cpp
class Point {
public:
    ...
    constexpr void setX(double newX) noexcept { x = newX; } // C++14, ОК
    constexpr void setY(double newY) noexcept { y = newY; } // C++14, ОК
};

constexpr Point reflection(const Point& p) noexcept
{
    Point result;            // создаём НЕ-const Point
    result.setX(-p.xValue()); // меняем его
    result.setY(-p.yValue());
    return result;            // возвращаем копию
}

constexpr auto reflectedMid = reflection(mid); // значение известно на этапе компиляции!
```

<h1>Почему constexpr — это часть интерфейса</h1>

`constexpr` заявляет клиентскому коду: _"меня можно использовать там, где C++ требует constant expression"_.

Если убрать `constexpr` позже (например, чтобы добавить отладочный вывод в функцию — I/O не разрешён в constexpr-функциях), может сломаться **любой** клиентский код, который полагался на это свойство.

→ `constexpr` — это долгосрочное обязательство, а не просто оптимизация "на всякий случай".

<h1>Вывод</h1>

## constexpr объект

- Всегда `const`.
- Значение известно во время компиляции.
- Можно использовать там, где нужен compile-time constant (размер массива, шаблонные параметры, enum, alignas).


```cpp
constexpr auto arraySize2 = 10;
std::array<int, arraySize2> data2; // ОК
```

## constexpr функция

- Если аргументы — compile-time константы → результат считается на этапе компиляции.
- Если аргументы — обычные runtime-значения → работает как обычная функция.
- Одна функция закрывает оба сценария — не нужно дублировать код.


```cpp
constexpr int pow(int base, int exp) noexcept { ... }

std::array<int, pow(3, 5)> results; // compile-time
auto r = pow(readFromDB("x"), readFromDB("y")); // runtime
```

## constexpr и пользовательские типы

- Конструкторы/методы могут быть constexpr → объект и вычисления над ним попадают в compile-time (и даже read-only память).
- В C++11: методы неявно const, void — не литеральный тип → сеттеры нельзя.
- В C++14: оба ограничения сняты → можно писать даже изменяющие constexpr-методы.

## Главное правило

```
Используй constexpr везде, где это возможно —
это расширяет диапазон контекстов, в которых можно использовать
твои объекты и функции. Но помни: constexpr — часть интерфейса,
убрать его потом — значит потенциально сломать клиентский код.
```

## Зачем нужен constexpr

### 1. Убирает лишнюю работу во время работы программы (Максимальная скорость)

- **Проблема:** Если программа при каждом запуске делает одни и те же сложные вычисления (считает математические таблицы, парсит строки, строит матрицы), она тратит впустую время процессора и батарею устройства.
    
- **Решение:** `constexpr` заставляет компилятор сделать эту работу **один раз на твоем ПК** во время сборки. В готовый `.exe` вшивается уже чистый результат. Программа запускается мгновенно.
    

### 2. Позволяет создавать массивы и шаблоны на основе вычислений

- **Проблема:** В C++ размер обычного массива `std::array<int, N>` или параметры шаблонов требуют значение _до_ старта программы. Обычная функция или `const`-переменная не могут передать туда результат своего расчета.
    
- **Решение:** `constexpr`-функцию можно вызвать прямо внутри `std::array<int, calcSize()>` — компилятор сам посчитает размер и создаст массив нужной длины.
    

### 3. Заменяет опасные макросы `#define`

- **Проблема:** Раньше, чтобы задать константу или быструю мини-функцию для компилятора, использовали макросы (`#define CUBE(x) ((x)*(x)*(x))`). Они не знают типов данных, часто приводят к багам и их тяжело отлаживать.
    
- **Решение:** `constexpr` делает то же самое, но это **безопасный, строгий C++ код**, который проверяет типы и выдает понятные ошибки еще до запуска.

# Const member functions должны быть thread-safe

### Проблема

`mutable` позволяет изменять поле класса даже внутри `const`-метода или у `const`-объекта.

`const` функция = "только чтение" по логике. Но если внутри есть **кэширование** (mutable поля), то два потока, читающие "одновременно", на самом деле могут **одновременно писать** в один и тот же mutable-член. Это data race → undefined behavior, даже если снаружи функция выглядит как read-only.


```cpp
class Polynomial {
public:
    using RootsType = std::vector<double>;
    RootsType roots() const {
        if (!rootsAreValid) {      // читаем И потенциально пишем
            // ... вычисляем корни
            rootsAreValid = true;
        }
        return rootVals;
    }
private:
    mutable bool rootsAreValid{ false };
    mutable RootsType rootVals{};
};
```

Два потока зовут `p.roots()` одновременно → оба видят `rootsAreValid == false` → оба пишут в `rootVals`/`rootsAreValid` без синхронизации → UB.

### Решение 1: mutex

**Mutex** блокирует поток execution, пока другой поток держит замок. В современном C++ мьютексы почти никогда не закрывают вручную (`lock`/`unlock`), а используют RAII-обёртку **`std::lock_guard`** (или `std::unique_lock`), которая автоматически освобождает замок при выходе из зоны видимости.

```cpp
class Polynomial {
public:
    RootsType roots() const {
        std::lock_guard<std::mutex> g(m);   // lock
        if (!rootsAreValid) {
            // ... вычисляем
            rootsAreValid = true;
        }
        return rootVals;
    }                                        // unlock (автоматом)
private:
    mutable std::mutex m;
    mutable bool rootsAreValid{ false };
    mutable RootsType rootVals{};
};
```

- `std::mutex` объявлен `mutable` — потому что `lock()`/`unlock()` не-const операции, а мы вызываем их внутри const-функции.
- Побочный эффект: `std::mutex` — **move-only** тип (не копируется, только двигается). Значит и `Polynomial` теперь move-only, копироваться не может.

### Решение 2: std::atomic (когда это оправдано)

Если нужно синхронизировать **одну** переменную (например, счётчик вызовов) — mutex это overkill, атомик дешевле:


```cpp
class Point {
public:
    double distanceFromOrigin() const noexcept {
        ++callCount;   // атомарный инкремент
        return std::sqrt((x*x) + (y*y));
    }
private:
    mutable std::atomic<unsigned> callCount{ 0 };
    double x, y;
};
```

`std::atomic` — тоже move-only, так что класс с ним тоже теряет копируемость.

### Ловушка: два atomic вместо mutex — НЕ работает

Соблазн — закэшировать дорогое значение через **пару** атомиков вместо мьютекса:


```cpp
class Widget {
public:
    int magicValue() const {
        if (cacheValid) return cachedValue;
        else {
            auto val1 = expensiveComputation1();
            auto val2 = expensiveComputation2();
            cachedValue = val1 + val2;   // (1)
            cacheValid = true;           // (2)
            return cachedValue;
        }
    }
private:
    mutable std::atomic<bool> cacheValid{ false };
    mutable std::atomic<int> cachedValue;
};
```

**Баг А (порядок cachedValue → cacheValid):** пока поток 1 ещё считает `val1`+`val2`, поток 2 тоже видит `cacheValid == false` и **повторяет** те же дорогие вычисления. Кэш не спасает от дублирования работы.

**Баг Б (если поменять порядок — `cacheValid = true` раньше `cachedValue = ...`):** ещё хуже — поток 2 видит `cacheValid == true` и возвращает `cachedValue`, **до того как** поток 1 успел его записать. Возвращается мусорное/старое значение.

**Вывод:** атомик годится для **одной** переменной. Как только нужно согласованно менять **две и больше** переменных как единое целое — нужен mutex, а не набор атомиков.

```cpp
class Widget {
public:
    int magicValue() const {
        std::lock_guard<std::mutex> guard(m);
        if (cacheValid) return cachedValue;
        else {
            auto val1 = expensiveComputation1();
            auto val2 = expensiveComputation2();
            cachedValue = val1 + val2;
            cacheValid = true;
            return cachedValue;
        }
    }
private:
    mutable std::mutex m;
    mutable int cachedValue;   // уже не atomic
    mutable bool cacheValid{ false };  // уже не atomic
};
```

### Исключение из правила

Если гарантировано, что объект **никогда** не будет использоваться из нескольких потоков одновременно (например, класс строго для однопоточного кода) — thread safety не нужна, и можно не платить за mutex/atomic (в т.ч. не терять копируемость). Но автор отмечает: такие "точно однопоточные" сценарии становятся всё реже.

### Итог (Things to Remember)

- Делай `const`-функции thread-safe, если только не уверен на 100%, что они никогда не вызовутся конкурентно.
- `std::atomic` может быть дешевле mutex'а, но годится только для **одной** переменной/ячейки памяти за раз. Для двух и более — mutex.
- И `std::mutex`, и `std::atomic` — move-only типы, добавление их как членов класса убирает копируемость класса (move остаётся).

# Special Member Functions — правила генерации

### Что такое special member functions

Функции, которые компилятор готов сгенерировать **сам**, если код их требует, а явно они не объявлены:

**C++98 (четыре):**

- default constructor
- destructor
- copy constructor
- copy assignment operator

**C++11 добавляет ещё две:**

- move constructor
- move assignment operator


```cpp
class Widget {
public:
    Widget(Widget&& rhs);              // move constructor
    Widget& operator=(Widget&& rhs);   // move assignment
};
```

Сгенерированные функции: **public**, **inline**, **non-virtual** (кроме деструктора производного класса, если у базового класса деструктор virtual — тогда сгенерированный деструктор тоже virtual).

Default constructor генерируется, только если в классе **вообще нет** объявленных конструкторов.

### Move-операции = "memberwise move"

Move-конструктор поэлементно move-конструирует каждый нестатический член (и базовые части) из `rhs`; move-assignment — аналогично для присваивания.

**Важный нюанс:** "memberwise move" — это по факту "memberwise move _request_". Если тип члена не умеет двигаться (например, старый C++98-класс без move-поддержки), то вместо move тихо срабатывает **copy**. Механизм: к объекту применяется `std::move`, а дальше overload resolution сам решает — move это будет или copy (подробнее — Item 23).

### Copy-операции независимы, move — нет

**Copy:** объявил один (например, copy ctor) — второй (copy assignment) всё равно сгенерируется компилятором при необходимости. Независимы друг от друга. Так было в C++98, так осталось в C++11.

**Move:** объявил один (move ctor **или** move assignment) — **второй генерироваться не будет**. Логика: если ты сам пишешь move-конструктор, значит дефолтный memberwise move тебе не подходит — а значит, скорее всего, и memberwise move assignment тоже не подойдёт.

### Взаимное подавление copy ↔ move

- Объявил **copy**-операцию (ctor или assignment) → move-операции **не генерируются** вообще.
- Объявил **move**-операцию → copy-операции **удаляются** (не просто "не генерируются", а `= delete`, см. Item 11).

Обоснование: если memberwise copy не годится — с чего memberwise move будет годиться, и наоборот.

### Rule of Three и деструктор

**Rule of Three** (классическое правило до C++11): если объявил один из {copy ctor, copy assignment, destructor} — объявляй все три. Причина: обычно это значит, что класс управляет ресурсом (память и т.п.), и все три операции должны это учитывать.

Следствие для C++11: **пользовательский деструктор подавляет генерацию move-операций** (хотя из-за legacy-совместимости **не** подавляет генерацию copy-операций — это осталось как в C++98, но **deprecated**).

#### Итог — move-операции генерируются, только если ВСЕ три условия верны:

1. Нет объявленных copy-операций.
2. Нет объявленных move-операций.
3. Нет объявленного деструктора.

### `= default` — явное указание "сгенерируй как обычно"

Если поведение компилятора устраивает, но нужно явно его подтвердить (или деструктор мешает авто-генерации move):

```cpp
class Widget {
public:
    ~Widget();                                  // user-declared dtor
    Widget(const Widget&) = default;             // copy ctor — ОК
    Widget& operator=(const Widget&) = default;  // copy assign — ОК
};
```

**Частый паттерн для полиморфных базовых классов** (нужен virtual деструктор → он подавляет move → нужно явно вернуть move и copy):

```cpp
class Base {
public:
    virtual ~Base() = default;             // virtual dtor
    Base(Base&&) = default;                // move
    Base& operator=(Base&&) = default;
    Base(const Base&) = default;           // copy
    Base& operator=(const Base&) = default;
};
```

### Ловушка: незаметная потеря move при добавлении деструктора


```cpp
class StringTable {
public:
    StringTable() { /* ... */ }
    // изначально: без copy/move/dtor — всё генерится само, move работает эффективно
private:
    std::map<int, std::string> values;
};
```

Добавили логирование через деструктор:


```cpp
class StringTable {
public:
    StringTable()  { makeLogEntry("Creating StringTable object"); }
    ~StringTable() { makeLogEntry("Destroying StringTable object"); }  // добавили
private:
    std::map<int, std::string> values;
};
```

**Проблема:** деструктор подавил генерацию move-операций. Copy-операции по-прежнему генерируются. Код **компилируется и работает** — но там, где раньше был move, теперь тихо происходит **copy** (полное копирование `std::map`!) — на порядки медленнее. Баг незаметен, тесты проходят, но производительность падает.

**Решение:** объявить copy/move явно через `= default` с самого начала — тогда добавление деструктора позже ничего не сломает.

### Default constructor и destructor — почти без изменений

- **Default constructor:** как в C++98 — генерируется, только если нет **никаких** объявленных конструкторов.
- **Destructor:** как в C++98, но с C++11 **`noexcept` по умолчанию** (см. Item 14). Virtual — только если у базового класса деструктор virtual.

### Сводная таблица правил (C++11)

| Функция                | Генерируется, если...                                 | Дополнительно                                                                                                        |
| ---------------------- | ----------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Default ctor           | нет вообще объявленных конструкторов                  | —                                                                                                                    |
| Destructor             | почти всегда                                          | `noexcept` по умолчанию, virtual наследуется                                                                         |
| Copy ctor              | нет user-declared copy ctor                           | **deleted**, если объявлена move-операция; генерация **deprecated** при наличии user copy-assignment или деструктора |
| Copy assignment        | нет user-declared copy assignment                     | **deleted**, если объявлена move-операция; генерация **deprecated** при наличии user copy-ctor или деструктора       |
| Move ctor / assignment | нет copy-операций, нет move-операций, нет деструктора | если что-то из перечисленного объявлено — move не генерируется вообще                                                |

### Шаблоны членов не влияют на генерацию

Наличие **member function template**, даже такого, который мог бы инстанцироваться в сигнатуру copy ctor/assignment, **никак не мешает** компилятору сгенерировать настоящие copy/move операции:


```cpp
class Widget {
    template<typename T>
    Widget(const T& rhs);              // не помешает генерации copy ctor

    template<typename T>
    Widget& operator=(const T& rhs);   // не помешает генерации copy assignment
};
```

Компилятор всё равно сгенерирует обычные copy/move-операции по стандартным правилам (edge case, но важный — см. Item 26).

Примеры

```cpp
// Online C++ compiler to run C++ program online
#include <iostream>
#include <vector>

class Buffer
{
public:
    Buffer(size_t size)
        : m_size(size),
          m_data(new int[size])
    {
    }

    ~Buffer()
    {
        delete[] m_data;
    }

    Buffer(Buffer&& other) noexcept
        : m_data(other.m_data),
          m_size(other.m_size)
    {
        other.m_data = nullptr;
        other.m_size = 0;
    }

private:
    int* m_data;
    size_t m_size;
};

class Player
{
public:
    // default constructor Player player;
    Player()
        : m_health(0)
    {
        std::cout << "default constructor" << "\n";
    }
    
    Player(int health)
        : m_health(health)
    {
         std::cout << "constructor with params" << "\n";
    }
    
    // Player player1(100);
    // copy constructor Player player2(player1) or Player player2 = player1;
    Player(const Player& other)
        : m_health(other.m_health)
    {
         std::cout << "copy constructor" << "\n";
    }
    
    // copy assignment operator
    Player& operator=(const Player& other)
    {
        std::cout << "copy assignment constructor " << "\n";
        m_health = other.m_health;
    
        return *this;
    }
    
    // move constructor
    Player(Player&& other)
        : m_health(other.m_health)
    {
        std::cout << "move constructor " << "\n";
    }
    
    // destructor
    ~Player() 
    {
        std::cout << "Object destroyed" << "\n";
    }
    
    int getHealth() const noexcept { return m_health; }

private:
    int m_health;
};

// name returned value optimization
Player createPlayerNRVO()
{
    return Player(300);
}

// returned value optimization
Player createPlayerRVO()
{
    Player p(300);

    return p;
}


int main() {
    
    // default constructor
    Player player;
    
    // copy constructor
    Player player2{player};
    
    // constructor with params nrvo
    Player player3 = createPlayerNRVO();
    
    // constructor with params rvo
    Player player4 = createPlayerRVO();
    
    // copy constructor
    Player players[] = {
        player
    };
    
    std::vector<Player> players2;
    
    // copy constructor
    // players2.push_back(player);
    
    // Создаётся временный Player, а затем он передаётся vector.
    //players2.push_back(Player(100));
        
    // constructor with params
    players2.emplace_back(100);
    
    // coppy assignment operator
    player4 = player3;
    
    // default constructor
    Player player5;
    
    // move constructor
    Player player6 = std::move(player5);
    
    Buffer a1(1000000);

    // move constructor
    Buffer b1(std::move(a1));
    
    
    std::vector<int> a = {1, 2, 3}; // segmentation fault
    
    // move constructor
    std::vector<int> b = std::move(a);
    
    std:: cout << "b 0 " << b[0] << "\n";
    
    // Write C++ code here
    std::cout << "Start small. Ship something." << "\n";

    return 0;
} // here is called destructor
```

### Итог (Things to Remember)

- Special member functions: default ctor, destructor, copy-операции, move-операции — единственные, что компилятор может сгенерировать сам.
- Move-операции генерируются только для классов **без** явно объявленных move-операций, copy-операций и деструктора.
- Copy ctor генерируется только при отсутствии явного copy ctor, и **удаляется**, если объявлена move-операция. То же для copy assignment. Генерация copy-операций в классах с явным деструктором — **deprecated**.
- Member function templates **никогда** не подавляют генерацию special member functions.

#  Smart Pointers
<h1>Проблемы сырых указателей</h1>
Почему raw pointer — это плохо:

**Raw pointer** — это просто переменная, которая хранит адрес в памяти:

```cpp
Widget* w = new Widget();
```

`Обьект на стеке`

```cpp
void example()
{
	int x = 10;
	int* ptr = &x;
	
	*ptr = 10;
}
```

`Динамический обьек в кучу (heap)`

```cpp
int* ptr = new int(10);
delete ptr;
```

`С-style функций выделения памяти`

```cpp
int* ptr = (int*)malloc(sizeof(int));
free(ptr);
```

`Глобальные и статические переменные (статическая память)`

```cpp
int globap_var = 100;

void example()
{
	static int static_var = 50;
	
	int* p1 = &global_var;
	int* p2 = &static_var;
}
```

`Функция (function pointer)`
- Указатель может указывать не на данные, а на код функции в сегменте кода (text segment)

```cpp
void foo() {}

void (*func_ptr)() = &foo;

func_ptr(); // вызов
```

`Никуда (nullptr) или мусор`
- Указатель может ни на что не указывать или содержать случайный адрес

```cpp
int* p1 = nullptr;
int* p2; // мусор, если объявлен внутри функции
```

**Ключевые особенности**

- **Ручное управление памятью:** Если память выделена динамически (через `new` в C++ или `malloc` в C), разработчик обязан вручную освободить её (`delete` или `free`). Забытый вызов приводит к утечкам памяти.
- **Риск повисших указателей (Dangling Pointers):** Если объект удалён, указатель продолжает хранить старый адрес. Обращение по такому адресу приводит к неопределенному поведению (Undefined Behavior).
- **Отсутствие встроенных проверок:** Сырой указатель может указывать на нулевой адрес (`nullptr` / `NULL`) или на случайный участок памяти. Попытка разыменовать невалидный указатель приводит к сбою программы (segmentation fault).
- **Максимальная производительность:** Сырые указатели не несут накладных расходов во время выполнения — операции с ними компилируются напрямую в базовые инструкции процессора.

```cpp
#include <iostream>

int main() {
    int sum = 10;
    
    int* sum_ptr = &sum;
    
    std::cout << "Значение: " << *sum_ptr << std::endl; 
    std::cout << "Адрес в памяти: " << sum_ptr << std::endl;
    
    *sum_ptr = 100;
    
    std::cout << "Новое значения " << *sum_ptr << std::endl;
    std::cout << "Оригинальное значения " << sum << std::endl;

    return 0;
}
```

```cpp
#include <iostream>

// class Obj; incomplete type

class Obj {
    private:
        int age;
    
    public:
        void setAge(int age_) { age = age_; }
        int getAge() { return age; }
    
};

struct Person {
    std::string name;
    int age;
};


int main() {
    //Компилятор выделяет память на стеке под сам указатель (переменную obj).
    //Ему нужно знать только размер указателя.
    //На 64-битной архитектуре адрес памяти всегда занимает 8 байт (на 32-битной — 4 //байта).
    //Что находится по этому адресу (Obj), компилятору на этом этапе без разницы
    //Поэтому компилятору достаточно знать просто факт существования имени Obj.
    // нельзя создать incomplete type с new
    Obj* obj;
    
    //Компилятор должен выделить память на стеке под сам объект obj2.
    //Ему нужно посчитать суммарный размер всех полей внутри Obj (например, int + //double + std::string + выравнивание байтов).
    //Так как у него нет тела класса { ... }, размер Obj равен нулю / неизвестен.
    //Компилятор не знает, сколько байт выделить на стеке (8? 40? 256?), поэтому он //останавливает компиляцию с ошибкой.
    //Obj obj2; // throw error aggregate 'Obj obj2' has incomplete type and cannot be defined if  incomplete type class with no body {}
    
    Person prs = Person{"John", 25};
    
    Person* prs_ptr = &prs;
    
   

    return 0;
}
```

1. Непонятно из объявления, указывает ли он на один объект или на массив.
2. Непонятно, надо ли удалять то, на что он указывает (владеет ли указатель ресурсом).
3. Если надо удалять — непонятно как (`delete`, `delete[]`, или своя функция очистки).
4. Если перепутать `delete` и `delete[]` — undefined behavior.
5. Сложно гарантировать, что удаление произойдёт **ровно один раз** на каждом пути выполнения (включая исключения). Забыл удалить — утечка. Удалил дважды — UB.
6. Нет способа понять, не является ли указатель "висячим" (dangling) — то есть указывает на уже уничтоженный объект.

Смысл smart pointer — обёртка вокруг raw pointer, которая ведёт себя так же, но без этих проблем.

<h1>Четыре смарт-поинтера C++11</h1>

- `std::auto_ptr` — устаревший, из C++98. Плохой воркэраунд под move-семантику (копирование = обнуление оригинала). Не используем.
- `std::unique_ptr` — эксклюзивное владение, move-only.
- `std::shared_ptr` — совместное владение (следующий Item).
- `std::weak_ptr` — не владеющая ссылка на `shared_ptr`.

# Item 18: std::unique_ptr для эксклюзивного владения

## Основная идея

`unique_ptr` **по умолчанию** такого же размера, как raw pointer, и работает так же быстро (в том числе при разыменовании). Если тебе хватало raw pointer — хватит и `unique_ptr`.

```cpp
std::unique_ptr<Widget> up(new Widget());
```

- **Суть:** В один момент времени может существовать только _один_ `unique_ptr`, указывающий на конкретный объект в памяти.
- **Автоматическое управление:** При выходе `unique_ptr` из области видимости (например, при завершении функции) выделенная память освобождается автоматически (`delete`), предотвращая утечки памяти.
- Не-null `unique_ptr` **всегда** владеет тем, на что указывает.
- **Move** — передаёт владение от источника к цели (источник становится `nullptr`).
- **Copy запрещён** — иначе получили бы два указателя, каждый из которых думает, что должен удалить ресурс.
- Значит `unique_ptr` — **move-only** тип.
- При уничтожении не-null `unique_ptr` автоматически удаляет свой ресурс (по умолчанию через `delete`).

```cpp
std::unique_ptr<Widget> up1(new Widget());
std::unique_ptr<Widget> up2 = std::move(up1); // up1 теперь nullptr, up2 владеет объектом
// std::unique_ptr<Widget> up3 = up1; // ОШИБКА — копирование запрещено
```

<h1>Зачем всетаки нужен std:unique_ptr</h1>
### Исключение до вызова `delete` (Утечка памяти)

Если между выделением памяти и `delete` произойдет ошибка или вызов `throw`, оператор `delete` просто **не выполнится**.

```cpp
#include <iostream>
#include <memory>

void bad_raw_pointer() {
    int* ptr = new int(42);

    // Если здесь выбросится исключение, delete никогда не вызовется.
    // Память утекла навсегда.
    throw std::runtime_error("Something went wrong"); 

    delete ptr; // Не выполнится
}

void good_unique_ptr() {
    std::unique_ptr<int> ptr(new int(42)); // Или std::make_unique<int>(42)

    // Если здесь выбросится исключение, деструктор unique_ptr 
    // ВСЁ РАВНО вызовется при раскрутке стека и удалит память.
    throw std::runtime_error("Something went wrong"); 
}
```

### Ранний `return` из функции

В длинных функциях легко написать `return` и забыть очистить ресурсы.

```cpp
void process_raw() {
    int* data = new int[100];

    if (/* какое-то условие */ true) {
        return; // УТЕЧКА: забыли написать delete[] data перед return
    }

    delete[] data;
}

void process_unique() {
    // Память удалится автоматически при выходе из функции через ЛЮБОЙ return
    auto data = std::make_unique<int[]>(100);

    if (/* какое-то условие */ true) {
        return; // БЕЗОПАСНО: деструктор unique_ptr очистит память
    }
}
```

### Выражение явного владения в архитектуре (Классы)

Глядя на поля класса с `raw pointer`, невозможно понять, кто должен удалять объект в деструкторе.

```cpp
#include <iostream>
#include <memory>

struct Widget {
    Widget() { std::cout << "  [Widget] Создан\n"; }
    ~Widget() { std::cout << "  [Widget] Уничтожен\n"; }
    void doWork() { std::cout << "  [Widget] Работает...\n"; }
};

// -------------------------------------------------------------
// 1. Плохой пример: RawExample (непонятно владение, нет автоматической очистки)
// -------------------------------------------------------------
struct RawExample {
    Widget* w;

    RawExample(Widget* ptr) : w(ptr) {}

    // Если мы НЕ напишем delete w в деструкторе, память утечет.
    // Если НАПИШЕМ delete w, но ptr принадлежит кому-то еще — программа упадет (double free).
};

// -------------------------------------------------------------
// 2. Хороший пример: UniqueExample (четкое владение, авто-очистка)
// -------------------------------------------------------------
struct UniqueExample {
    std::unique_ptr<Widget> w;

    // Конструктор принимает владение объектом
    UniqueExample(std::unique_ptr<Widget> ptr) : w(std::move(ptr)) {}

    // Деструктор писать НЕ нужно.
    // unique_ptr автоматически вызовет delete для w при уничтожении UniqueExample.
};

int main() {
    std::cout << "=== 1. ТЕСТ СЫРОГО УКАЗАТЕЛЯ (RawExample) ===\n";
    {
        RawExample raw(new Widget());
        raw.w->doWork();
    } 
    // Блок завершился. RawExample уничтожился, 
    // но деструктор Widget НЕ вызвался! Произошла утечка памяти.
    std::cout << "Вышли из блока. (Widget утекает в памяти, деструктор не вызвался!)\n\n";


    std::cout << "=== 2. ТЕСТ UNIQUE_PTR (UniqueExample) ===\n";
    {
        // Создаем unique_ptr и передаем владение в struct UniqueExample
        auto w_ptr = std::make_unique<Widget>();
        UniqueExample unique(std::move(w_ptr));

        unique.w->doWork();
    } 
    // Блок завершился. UniqueExample уничтожился, 
    // и его unique_ptr автоматически вызвал деструктор Widget!
    std::cout << "Вышли из блока.\n\n";


    std::cout << "=== 3. ПОПЫТКА КОПИРОВАНИЯ ===\n";
    {
        RawExample raw1(new Widget());
        RawExample raw2 = raw1; // РАЗРЕШЕНО, но dangerous: теперь оба указывают на один сырой адрес.

        auto u1 = std::make_unique<UniqueExample>(std::make_unique<Widget>());
        // UniqueExample u2 = u1; 
        // ^ ОШИБКА КОМПИЛЯЦИИ! unique_ptr запрещает копирование, 
        // защищая от случайной дубликации владений.
    }

    return 0;
}
```

`Вывод`
- **Raw pointer (`T*`)** — использовать только для **доступа/просмотра** (без управления временем жизни).
- **`std::unique_ptr<T>`** — использовать всегда, когда код **создает и владеет** динамическим ресурсом. Нулевые накладные расходы по памяти и скорости, но полное отсутствие утечек.
- **`std::unique_ptr` / `std::shared_ptr`** — создают и хранят объект. Управляют его временем жизни.
- **`T*` (сырой указатель) или `T&` (ссылка)** — передаются в функции **только для чтения/изменения данных**. Они гарантируют, что **не будут** вызывать `delete`.

`Детальный пример с new unique_ptr и make_unique`

```cpp
#include <iostream>
#include <memory>

struct Widget {
    Widget() { std::cout << "Widget создан\n"; }
    ~Widget() { std::cout << "Widget уничтожен\n"; }
};

struct UniqueExample {
    std::unique_ptr<Widget> w;
    
    UniqueExample(std::unique_ptr<Widget> widget) : w(std::move(widget)) {}
};

int main() {
    // 1. Widget создается в КУЧЕ, new возвращает Widget*
    // Widget* widget = new Widget();
    
    // 2. Создаем сырой указатель UniqueExample* через new,
    // передавая ему внутрь unique_ptr<Widget> (также через new)
    // UniqueExample* uq = new UniqueExample(std::unique_ptr<Widget>(widget));
    
    {
        // 1 пример
        // auto w_ptr = std::make_unique<Widget>();
        // UniqueExample unique(std::move(w_ptr));

        // 2 пример
        // тоже самое что и ниже просто длинее
        //auto widget = std::make_unique<Widget>();
        //auto uq = std::make_unique<UniqueExample>(std::move(widget));

        auto uq = std::make_unique<UniqueExample>(std::make_unique<Widget>());

        // 3. Оборачиваем сырой указатель uq в unique_ptr<UniqueExample>

        //std::unique_ptr<UniqueExample> unique_owner(uq);

    } // <-- При выходе из блока unique_owner вызовет delete uq,

    //   а uq вызовет деструктор w (Widget тоже автоматически удали

    return 0;
}
```

| **Критерий**                    | **Вариант 1 (UniqueExample unique(...))**                 | **Вариант 2 (auto uq = std::make_unique...)**                                                                                                       |
| ------------------------------- | --------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Где лежит `UniqueExample`?**  | **На Стеке**                                              | **В Куче**                                                                                                                                          |
| **Количество аллокаций памяти** | **1** (только под `Widget`)                               | **2** (под `Widget` и под `UniqueExample`)                                                                                                          |
| **Производительность**          | Быстрее (выделение памяти на стеке бесплатное)            | Чуть медленнее (лишняя динамическая аллокация в куче)                                                                                               |
| **Зачем использовать?**         | Стандартный способ создания локальных объектов в функции. | Нужен, если объект `UniqueExample` должен жить дольше текущей функции (например, его нужно передать дальше или сохранить в динамическую коллекцию). |
## Типичное применение: фабричная функция

Классический паттерн — иерархия классов:

```cpp
class Investment { public: virtual ~Investment(); };
class Stock : public Investment {};
class Bond : public Investment {};
class RealEstate : public Investment {};
```

Фабрика создаёт объект в куче и возвращает `unique_ptr` — вызывающий код автоматически получает ответственность за удаление:

```cpp
template<typename... Ts>
std::unique_ptr<Investment>
makeInvestment(Ts&&... params);
```

```cpp
{
    auto pInvestment = makeInvestment(arguments); // pInvestment: std::unique_ptr<Investment>
    ...
} // *pInvestment уничтожается автоматически при выходе из скоупа
```


`Полный пример фабричнеый функции`

```cpp
#include <iostream>
#include <memory>
#include <string>
#include <utility>

class Investment {
public:
    virtual void show() const = 0;
    virtual ~Investment() = default;
};

class Stock : public Investment {
    std::string ticker;
    double price;
public:
    // Конструктор принимает строку и число
    Stock(std::string t, double p) : ticker(std::move(t)), price(p) {}

    void show() const override {
        std::cout << "Stock: " << ticker << " at $" << price << std::endl;
    }
};

class Bond : public Investment {
    int durationYears;
public:
    // Конструктор принимает только одно число
    explicit Bond(int duration) : durationYears(duration) {}

    void show() const override {
        std::cout << "Bond duration: " << durationYears << " years" << std::endl;
    }
};

// Универсальная фабричная функция
template<typename T, typename... Ts>
std::unique_ptr<Investment> makeInvestment(Ts&&... params) {
    // std::forward идеально пересылает параметры params в конструктор класса T
    return std::make_unique<T>(std::forward<Ts>(params)...);
}

int main() {
    // Передаем 2 аргумента — вызывается конструктор Stock(std::string, double)
    auto stock = makeInvestment<Stock>("AAPL", 185.5);
    stock->show();

    // Передаем 1 аргумент — вызывается конструктор Bond(int)
    auto bond = makeInvestment<Bond>(10);
    bond->show();

    return 0;
}
```
`unique_ptr` можно спокойно перемещать: в контейнер → в поле объекта → и когда объект будет уничтожен, поле-`unique_ptr` тоже уничтожится, а вместе с ним и ресурс. Работает даже при исключениях или раннем `return`/`break`.

## Кастомные deleter'ы

По умолчанию удаление идёт через `delete`, но можно задать свою функцию удаления (например, сначала логировать):

```cpp
auto delInvmt = [](Investment* pInvestment) // кастомный
{                                            // deleter
    makeLogEntry(pInvestment);
    delete pInvestment;
};

template<typename... Ts>
std::unique_ptr<Investment, decltype(delInvmt)> // тип deleter'а — второй
makeInvestment(Ts&&... params)                  // параметр шаблона
{
    std::unique_ptr<Investment, decltype(delInvmt)> pInv(nullptr, delInvmt);

    if (/* нужен Stock */)      { pInv.reset(new Stock(std::forward<Ts>(params)...)); }
    else if (/* нужен Bond */)  { pInv.reset(new Bond(std::forward<Ts>(params)...)); }
    else if (/* RealEstate */)  { pInv.reset(new RealEstate(std::forward<Ts>(params)...)); }

    return pInv;
}
```

Пример
```cpp
#include <iostream>
#include <memory>
#include <string>
#include <utility>

// Имитация функции логирования
class Investment;
void makeLogEntry(const Investment* pInvestment);

// Базовый класс
class Investment 
{
public:
    virtual void show() const = 0;
    virtual ~Investment() = default; // Обязательно виртуальный деструктор!
};

// Дочерние классы
class Stock : public Investment 
{
    std::string ticker;
public:
    explicit Stock(std::string t) : ticker(std::move(t)) {}
    void show() const override 
    {
        std::cout << "Инвестиция в акцию: " << ticker << std::endl;
    }
};

class Bond : public Investment 
{
    int duration;
public:
    explicit Bond(int d) : duration(d) {}
    void show() const override 
    {
        std::cout << "Инвестиция в облигацию на " << duration << " лет" << std::endl;
    }
};

void makeLogEntry(const Investment* pInvestment) 
{
    std::cout << "[LOG] Объект по адресу " << pInvestment 
              << " готовится к уничтожению..." << std::endl;
}

// Шаблонная фабричная функция: передаем тип создаваемого класса первым параметром шаблона
template<typename T, typename... Ts>
auto makeInvestment(Ts&&... params) 
{
    // 1. Определяем лямбду-кастомный deleter
    auto delInvmt = [](Investment* pInvestment) 
    {
        if (pInvestment) 
        {
            makeLogEntry(pInvestment); // Запись в лог
            delete pInvestment;        // Фактическое освобождение памяти
        }
    };

    // 2. Создаем и возвращаем unique_ptr с кастомным deleter'ом
    return std::unique_ptr<Investment, decltype(delInvmt)>(
        new T(std::forward<Ts>(params)...), 
        delInvmt
    );
}

int main() {
    std::cout << "--- Создание объектов ---" << std::endl;

    {
        // Явно указываем создаваемый тип в шаблоне: <Stock> или <Bond>
        auto myStock = makeInvestment<Stock>("AAPL");
        myStock->show();

        auto myBond = makeInvestment<Bond>(10);
        myBond->show();

        std::cout << "\n--- Выход из блока (уничтожение объектов) ---" << std::endl;
    } // Здесь автоматический вызов delInvmt для myBond и myStock!

    std::cout << "Конец программы." << std::endl;
    return 0;
}
```
Важные моменты:

- Кастомный deleter — это функция (или лямбда/функтор), принимающая **raw pointer** на удаляемый объект.
- Тип deleter'а указывается **вторым параметром шаблона**: `unique_ptr<Investment, decltype(delInvmt)>`.
- Присвоить raw pointer из `new` напрямую в `unique_ptr` **нельзя** (это был бы неявный convert raw → smart). Поэтому используем `.reset(...)`.
- `std::forward` прокидывает аргументы дальше в конструктор нужного класса (perfect forwarding).
- Т.к. удаляем производный класс (`Stock`/`Bond`/`RealEstate`) через указатель на базовый (`Investment*`), у базового класса **обязательно** должен быть **виртуальный деструктор**:

```cpp
class Investment {
public:
    virtual ~Investment(); // обязательно!
};
```

C++14 версия (короче, за счёт вывода типа возврата функции):

```cpp
template<typename... Ts>
auto makeInvestment(Ts&&... params) // C++14, тип выводится
{
    auto delInvmt = [](Investment* pInvestment)
    {
        makeLogEntry(pInvestment);
        delete pInvestment;
    };

    std::unique_ptr<Investment, decltype(delInvmt)> pInv(nullptr, delInvmt);

    if (/* ... */)      { pInv.reset(new Stock(std::forward<Ts>(params)...)); }
    else if (/* ... */) { pInv.reset(new Bond(std::forward<Ts>(params)...)); }
    else if (/* ... */) { pInv.reset(new RealEstate(std::forward<Ts>(params)...)); }

    return pInv;
}
```

## Размер unique_ptr с deleter'ом

- Без кастомного deleter — `unique_ptr` = размеру raw pointer (1 слово).
- Deleter — **function pointer** → размер растёт до 2 слов.
- Deleter — **stateless лямбда** (без захвата) → размер **не растёт**, остаётся 1 слово.
- Deleter — функтор с большим стейтом → размер `unique_ptr` растёт пропорционально стейту.

Вывод: если можно выбрать между функцией и лямбдой без захвата — **бери лямбду без захвата**, она бесплатна по размеру.

```cpp
// стейтлесс лямбда — deleter бесплатный по размеру
auto delInvmt1 = [](Investment* p) { makeLogEntry(p); delete p; };
template<typename... Ts>
std::unique_ptr<Investment, decltype(delInvmt1)> makeInvestment(Ts&&... args);

// обычная функция — deleter добавляет минимум размер указателя на функцию
void delInvmt2(Investment* p) { makeLogEntry(p); delete p; }
template<typename... Ts>
std::unique_ptr<Investment, void (*)(Investment*)> makeInvestment(Ts&&... params);
```

### `std::unique_ptr<T>` vs `std::unique_ptr<T[]>`

* **`unique_ptr<T>`** — для одиночного объекта. 
  * Есть `operator*` и `operator->`.
  * Нет `operator[]`.
* **`unique_ptr<T[]>`** — для динамического массива.
  * Есть `operator[]`.
  * Нет `operator*` и `operator->`.

> [!tip] Практика применения
> На практике `unique_ptr<T[]>` почти не нужен: `std::vector`, `std::array` или `std::string` практически всегда удобнее и безопаснее. 
> 
> Единственный разумный сценарий — интеграция с C-подобным API, которое возвращает указатель на выделенный в куче массив, владение которым нужно забрать себе.

---

### Конвертация в `std::shared_ptr`

`std::unique_ptr` легко и эффективно конвертируется в `std::shared_ptr`:

```cpp
std::shared_ptr<Investment> sp = makeInvestment(arguments); // unique_ptr -> shared_ptr
```

# Item 19: Предпочитай `std::make_unique` и `std::make_shared` прямому использованию `new`

## Основная идея

`std::make_unique` и `std::make_shared` — «make-функции»: принимают произвольный набор аргументов, perfect-forward'ят их в конструктор динамически создаваемого объекта и возвращают смарт-поинтер на этот объект.

```cpp
auto upw1(std::make_unique<Widget>());              // с make-функцией
std::unique_ptr<Widget> upw2(new Widget);            // без make-функции

auto spw1(std::make_shared<Widget>());               // с make-функцией
std::shared_ptr<Widget> spw2(new Widget);             // без make-функции
```

Третья make-функция — `std::allocate_shared`, работает как `make_shared`, но первым аргументом принимает аллокатор для управления памятью.

 `std::make_unique` появилась только в C++14. Если пишешь под C++11 — легко написать свою (без поддержки массивов и кастомных deleter'ов):

```cpp
template<typename T, typename... Ts>
std::unique_ptr<T> make_unique(Ts&&... params)
{
     return std::unique_ptr<T>(new T(std::forward<Ts>(params)...));
}
```

## Причина №1: избегание дублирования кода

В варианте с `new` тип объекта пишется дважды — в объявлении указателя и в самом `new`. С make-функцией тип указывается один раз.

Дублирование кода — плохо:

- увеличивает время компиляции;
- может раздувать объектный код;
- усложняет сопровождение кодовой базы;
- со временем приводит к рассинхронизации мест — а рассинхронизация часто рождает баги.

## Причина №2: exception safety (безопасность при исключениях)

```cpp
void processWidget(std::shared_ptr<Widget> spw, int priority);
int computePriority();

processWidget(std::shared_ptr<Widget>(new Widget), computePriority());
// потенциальная утечка ресурса!
```

Почему может утечь память, если оба конца работают через `shared_ptr`? Дело в порядке вычисления аргументов функции. Компилятор не обязан вычислять их в порядке слева направо — единственное жёсткое требование: `new Widget` должно выполниться раньше конструктора `shared_ptr`, потому что результат `new` — его аргумент. Но `computePriority()` может быть вызван:

1. до `new Widget`,
2. после конструктора `shared_ptr`,
3. **между** ними — и вот это опасно.

Если компилятор сгенерировал порядок `new Widget → computePriority() → конструктор shared_ptr`, а `computePriority` бросает исключение — динамически созданный `Widget` никогда не попадёт под управление `shared_ptr` и утечёт.

Решение — `make_shared`:

```cpp
processWidget(std::make_shared<Widget>(), computePriority()); // нет утечки
```

Теперь либо `make_shared`, либо `computePriority` вызывается первым целиком — вариант «выделили память, но не успели передать её под управление smart pointer» невозможен в принципе, потому что выделение памяти и создание smart pointer'а происходят внутри одного вызова.

То же самое верно и для `make_unique` вместо `new` + `unique_ptr`.

## Причина №3: эффективность (только для `shared_ptr`/`allocate_shared`)

Прямой `new`:

```cpp
std::shared_ptr<Widget> spw(new Widget);
```

Здесь **два** выделения памяти: одно под сам `Widget`, второе — под control block (см. Item 19), который `shared_ptr` создаёт в своём конструкторе.

`make_shared`:

```cpp
auto spw = std::make_shared<Widget>();
```

Здесь **одно** выделение — `make_shared` кладёт объект и control block в один непрерывный кусок памяти. Итог:

- меньше кода — меньше размер программы;
- одно выделение вместо двух — быстрее исполнение;
- часть служебной информации control block'а становится не нужна — меньше memory footprint.

`std::allocate_shared` даёт те же преимущества, что и `make_shared`.

## Когда make-функции НЕЛЬЗЯ или НЕ СТОИТ использовать

### 1. Кастомный deleter

Ни одна make-функция не принимает кастомный deleter. Через `new` — пожалуйста:

```cpp
auto widgetDeleter = [](Widget* pw) { /* ... */ };

std::unique_ptr<Widget, decltype(widgetDeleter)> upw(new Widget, widgetDeleter);
std::shared_ptr<Widget> spw(new Widget, widgetDeleter);
```

С make-функцией так не получится.

### 2. Braced-инициализация (`std::initializer_list`)

Make-функции форвардят параметры в конструктор объекта через **круглые скобки**, а не фигурные. Если у типа есть конструктор с `std::initializer_list`, вызвать его через make-функцию напрямую нельзя.

```cpp
auto upv = std::make_unique<std::vector<int>>(10, 20); // вектор из 10 элементов, все = 20
auto spv = std::make_shared<std::vector<int>>(10, 20); // тоже самое — НЕ {10, 20}
```

Обходной путь — сначала создать `initializer_list` через `auto`, потом передать его в make-функцию:

```cpp
auto initList = { 10, 20 };
auto spv = std::make_shared<std::vector<int>>(initList); // вектор {10, 20}
```

Для `unique_ptr` на этом ограничения заканчиваются. Для `shared_ptr` есть ещё два edge-case'а:

### 3. Классы с кастомными `operator new` / `operator delete`

Такие операторы обычно рассчитаны ровно на `sizeof(class)`. А `allocate_shared` запрашивает память под объект **плюс** control block — размер другой, класс-специфичный аллокатор для этого не подходит. Использовать make-функции для таких типов — плохая идея.

### 4. Память не освобождается сразу вместе с объектом (`shared_ptr` + `weak_ptr`)

Control block и объект лежат в одном куске памяти (это и даёт выигрыш в эффективности). Но пока жив хоть один `weak_ptr`, control block должен существовать — а значит, вся память (включая память под сам объект) не может быть освобождена, даже если объект уже разрушен.

```cpp
class ReallyBigType { /* ... */ };

auto pBigObj = std::make_shared<ReallyBigType>();
// ... создаём shared_ptr и weak_ptr на объект, работаем с ними ...
// последний shared_ptr уничтожен здесь, но weak_ptr ещё живы
// >>> память под объект И под control block всё ещё занята <<<
// последний weak_ptr уничтожен здесь — вот теперь память освобождается
```

С прямым `new` память под сам объект освобождается сразу после последнего `shared_ptr`, а под control block — отдельно, позже, после последнего `weak_ptr`:

```cpp
std::shared_ptr<ReallyBigType> pBigObj(new ReallyBigType);
// ...
// последний shared_ptr уничтожен — память под объект освобождена СРАЗУ
// (в памяти остаётся только control block, пока живы weak_ptr)
```

Актуально для больших объектов, где `weak_ptr` может жить заметно дольше последнего `shared_ptr`.

## Если make-функция не подходит — как остаться exception-safe

Правило: сразу после `new` результат должен попадать в конструктор smart pointer'а **в отдельном выражении, которое больше ничего не делает**. Так компилятор не сможет вставить между ними код, способный бросить исключение.

Небезопасно (кастомный deleter не даёт использовать `make_shared`):

```cpp
processWidget(
    std::shared_ptr<Widget>(new Widget, cusDel),
    computePriority()
); // потенциальная утечка
```

Безопасно:

```cpp
std::shared_ptr<Widget> spw(new Widget, cusDel);
processWidget(spw, computePriority()); // корректно, но не оптимально
```

`shared_ptr` берёт на себя владение сырым указателем уже в конструкторе — даже если сам конструктор `spw` бросит исключение (например, не удалось выделить память под control block), `cusDel` всё равно будет вызван.

### Небольшая просадка производительности — и как её убрать

В небезопасном варианте в `processWidget` передаётся rvalue → move в параметр (дёшево). В безопасном варианте `spw` — lvalue → копирование в параметр (для `shared_ptr` это атомарный инкремент счётчика ссылок — не бесплатно).

Лечится через `std::move`:

```cpp
processWidget(std::move(spw), computePriority()); // и безопасно, и эффективно
```

## Вывод

- По сравнению с прямым `new`, make-функции устраняют дублирование типа в коде, улучшают exception safety, а для `make_shared`/`allocate_shared` ещё и дают меньший и более быстрый код (одно выделение памяти вместо двух).
- Make-функции не годятся, если нужен **кастомный deleter** или **braced-инициализация**.
- Для `shared_ptr` есть ещё два случая, где make-функции нежелательны: (1) классы с собственными `operator new`/`operator delete`, (2) системы с очень большими объектами и `weak_ptr`, переживающими соответствующие `shared_ptr`.
- Если make-функцию использовать нельзя — выделяй объект и сразу создавай смарт-поинтер **в отдельном выражении**, ничего больше в этом выражении не делая, иначе рискуешь утечкой при исключении.


# Item 22: При использовании идиомы Pimpl определяй спец. функции-члены в файле реализации

## Основная идея

Pimpl («pointer to implementation») — техника борьбы с долгой компиляцией: данные класса выносятся в отдельный implementation-класс/struct, а в самом классе остаётся только указатель на него.

когда нужно использовать

1. класс Widget инклюдиться в многих файлов
2.  меняеться внутриния реализация методов данных приватныех полей интерфейса .h файла
3. тяжелый зависимости тянет другие классы структуры 
4. **Хочешь скрыть детали от клиентов** по архитектурным причинам (ABI-стабильность, приватность реализации) — не только ради скорости сборки.

```cpp
class Widget { // widget.h
public:
    Widget();
    
private:
    std::string name;
    std::vector<double> data;
    Gadget g1, g2, g3; // Gadget — некий пользовательский тип
};
```

Проблема: типы `std::string`, `std::vector`, `Gadget` требуют `#include` в заголовке → все клиенты `Widget` тянут эти заголовки и пересобираются при их изменении (особенно больно, если `gadget.h` часто меняется).

```cpp
#include <iostream>
#include <memory>
#include <vector>
#include<string>

class Gadget {
public:
	// ничего не объявляем — пусть компилятор сам сгенерирует
	// ctor/dtor, раз реализация не нужна
	// Gadget();
	// ~Gadget();
};

class Widget {
public:
    Widget();
    ~Widget();
    
    void doSomething(); // метод обердка
    void setName(const std::string& name); // пример работы с полем Impl
    std::string getName() const;
    
private:
    struct Impl;
    std::unique_ptr<Impl> pImpl;

};

struct Widget::Impl {
    std::string name;
    std::vector<double> data;
    Gadget g;
    
    void someMethod() {
        std::cout << "some method \n";
    }
};

// определения спец. функций — НА УРОВНЕ ФАЙЛА, не внутри main
Widget::Widget() : pImpl(std::make_unique<Impl>()) {}
Widget::~Widget() = default;

void Widget::doSomething() {
	pImpl->someMethod();
}

void Widget::setName(const std::string& n) {
    pImpl->name = n;  
}

  

std::string Widget::getName() const {
    return pImpl->name;
}

int main() {
    Widget w;
  
    w.doSomething();
    
    w.setName("MyWidget");
    
    std::cout << w.getName();
  
    return 0;
}
```
``
## C++98-вариант: сырой указатель

```cpp
class Widget { // widget.h
public:
    Widget();
    ~Widget(); // нужен деструктор — см. ниже
    …
private:
    struct Impl;   // объявлен, но не определён
    Impl *pImpl;   // указатель на неполный тип
};
```

`Widget::Impl` — **неполный тип** (incomplete type): объявлен, но не определён. С неполным типом мало что можно сделать, но указатель на него объявить — можно, на этом и строится идиома.

Реализация — в `widget.cpp`:

```cpp
#include "widget.h"
#include "gadget.h"
#include <string>
#include <vector>

struct Widget::Impl {         // определение Impl
    std::string name;
    std::vector<double> data;
    Gadget g1, g2, g3;
};

Widget::Widget() : pImpl(new Impl) {}
Widget::~Widget() { delete pImpl; }
```

Зависимости от `<string>`, `<vector>`, `gadget.h` переехали из `widget.h` (видит каждый клиент) в `widget.cpp` (видит только реализатор). Деструктор нужен именно для `delete pImpl`.

## Современный вариант: `std::unique_ptr`

Логично заменить сырой указатель на `std::unique_ptr` (Item 18):

```cpp
class Widget { // widget.h
public:
    Widget();
    
private:
    struct Impl;
    std::unique_ptr<Impl> pImpl; // умный указатель вместо сырого
};
```

```cpp
#include "widget.h"
#include "gadget.h"
#include <string>
#include <vector>

struct Widget::Impl {
    std::string name;
    std::vector<double> data;
    Gadget g1, g2, g3;
};

Widget::Widget() : pImpl(std::make_unique<Impl>()) {} // Item 21: make_unique
```

Деструктор больше не нужен — `unique_ptr` сам удалит объект. Код компилируется, **но клиентский код — нет**:

```cpp
#include "widget.h"
Widget w; // ошибка!
```

Ошибка компилятора обычно про `sizeof` или `delete` применительно к неполному типу.

## Почему ломается и как чинить

Причина — в **компилятором сгенерированном деструкторе** `Widget`. Мы его не объявили → компилятор создаёт его сам, и внутри он вызывает деструктор `pImpl` (т.е. `std::unique_ptr<Widget::Impl>`).

`unique_ptr` по умолчанию использует deleter, который перед вызовом `delete` на сыром указателе делает `static_assert`, что тип **полный** (не incomplete). А в `widget.h`, где неявно генерируется деструктор `Widget`, `Widget::Impl` ещё не определён → `static_assert` падает.

**Ключ к исправлению**: код, уничтожающий `unique_ptr<Impl>` (т.е. тело деструктора `Widget`), должен генерироваться только там, где `Widget::Impl` уже полностью определён — то есть в `widget.cpp`, после определения `Impl`.

Решение — объявить деструктор в заголовке, но **определить его в .cpp**:

```cpp
// widget.h
class Widget {
public:
    Widget();
    ~Widget(); // только объявление
    …
private:
    struct Impl;
    std::unique_ptr<Impl> pImpl;
};
```

```cpp
// widget.cpp
#include "widget.h"
#include "gadget.h"
#include <string>
#include <vector>

struct Widget::Impl { … }; // Impl определён

Widget::Widget() : pImpl(std::make_unique<Impl>()) {}
Widget::~Widget() {} // тут компилятор уже видит полный Impl
```

Можно и через `= default`, чтобы подчеркнуть: логика деструктора не нужна, важно лишь место генерации:

```cpp
Widget::~Widget() = default; // тот же эффект
```

## Move-операции — та же проблема

Классы с Pimpl — естественные кандидаты на move: компилятор-генерируемые move-операции просто двигают `unique_ptr`, и это ровно то, что нужно. НО (Item 17): раз мы объявили деструктор — move-операции сами по себе больше не генерируются, их надо объявлять руками.

Соблазн написать так — **неправильно**:

```cpp
class Widget { // widget.h
public:
    Widget();
    ~Widget();
    Widget(Widget&& rhs) = default;            // правильная идея,
    Widget& operator=(Widget&& rhs) = default;  // неправильный код!
    …
private:
    struct Impl;
    std::unique_ptr<Impl> pImpl;
};
```

Проблема та же: move-присваивание должно сначала уничтожить существующий объект под `pImpl`, а в заголовке `Impl` — неполный тип. У move-конструктора похожая беда: компилятор генерирует код уничтожения `pImpl` на случай исключения в теле конструктора.

Исправление — вынести определения move-операций в `.cpp`:

```cpp
// widget.h
class Widget {
public:
    Widget();
    ~Widget();
    Widget(Widget&& rhs);            // только объявления
    Widget& operator=(Widget&& rhs);
    …
private:
    struct Impl;
    std::unique_ptr<Impl> pImpl;
};
```

```cpp
// widget.cpp
struct Widget::Impl { … };

Widget::Widget() : pImpl(std::make_unique<Impl>()) {}
Widget::~Widget() = default;
Widget::Widget(Widget&& rhs) = default;
Widget& Widget::operator=(Widget&& rhs) = default;
```

## Copy-операции — нужно писать руками

Pimpl не меняет **смысл** класса — если исходный `Widget` можно было копировать (все поля копируемые), логично, что и Pimpl-версия должна поддерживать копирование. Но:

1. компилятор не генерирует copy-операции для классов с move-only членами (`unique_ptr`);
2. даже если бы генерировал — скопировал бы сам `unique_ptr` (shallow copy), а нужна **глубокая копия** того, на что он указывает.

Пишем сами — объявление в заголовке, реализация в `.cpp`:

```cpp
// widget.h
class Widget {
public:
    … // прочее как раньше
    Widget(const Widget& rhs);            // только объявления
    Widget& operator=(const Widget& rhs);
private:
    struct Impl;
    std::unique_ptr<Impl> pImpl;
};
```

```cpp
// widget.cpp
struct Widget::Impl { … };
Widget::~Widget() = default;

Widget::Widget(const Widget& rhs)                       // copy-ctor
    : pImpl(std::make_unique<Impl>(*rhs.pImpl)) {}

Widget& Widget::operator=(const Widget& rhs) {          // copy-assign
    *pImpl = *rhs.pImpl;
    return *this;
}
```

Копирование полей `Impl` делает компилятор-сгенерированный copy-конструктор/оператор самого `Impl` (Item 21: снова используем `make_unique`, а не голый `new`).

## unique_ptr vs shared_ptr для pImpl

Если заменить `unique_ptr` на `shared_ptr`:

```cpp
class Widget { // widget.h
public:
    Widget();
    … // деструктор и move-операции объявлять не нужно!
private:
    struct Impl;
    std::shared_ptr<Impl> pImpl; // shared_ptr вместо unique_ptr
};
```

...то **вся эта морока с деструктором и move-операциями исчезает** — компилятор спокойно сгенерирует их сам, и они будут работать корректно даже с неполным типом в заголовке:

```cpp
Widget w1;
auto w2(std::move(w1)); // move-конструирование w2
w1 = std::move(w2);     // move-присваивание w1
```

**Почему разница?** Тип deleter'а у `unique_ptr` — часть типа самого смарт-поинтера (даёт компактность и скорость, но требует, чтобы тип был полным в момент генерации спец. функций). У `shared_ptr` тип deleter'а — **не часть типа** смарт-поинтера (структуры тяжелее, код чуть медленнее, зато полнота типа в момент компилятор-генерации не нужна).

Для Pimpl это не значит «используй `shared_ptr`, чтобы было проще»: отношение между `Widget` и `Widget::Impl` — это **эксклюзивное владение**, так что `unique_ptr` концептуально правильный инструмент. Просто полезно понимать, откуда растёт разница в поведении.

## Вывод

- Pimpl уменьшает время сборки за счёт разрыва зависимостей между клиентами класса и его реализацией.
- Для `unique_ptr`-варианта pImpl объявляй спец. функции-члены (деструктор, move-операции) в заголовке, а определяй — в файле реализации. Делай так, даже если тебя устроила бы дефолтная реализация.
- Это правило актуально для `unique_ptr`, но **не** для `shared_ptr`.

# Chapter 5 Rvalue References, Move Semantics, and Perfect Forwarding
# Item 23: std::move и std::forward

```cpp
	// ГЛАВНАЯ ИДЕЯ: обе функции - это просто static_cast, ничего больше.
// Ни байта исполняемого кода при рантайме.
```

---

## 1. Реализация std::move

move делает каст из lvalue к rvalue ?

```cpp
#include <iostream>
#include <type_traits>

// C++11 - собственная реализация std::move
// remove_reference убирает `&` или `&&` из типа 
// (title matches: "remove reference"). 
// Это template metaprogramming, работает только с типами на этапе компиляции 
// никакого рантайм-каста тут нет.
template<typename T>
typename std::remove_reference<T>::type&& my_move(T&& param) {
    using ReturnType = typename std::remove_reference<T>::type&&;
    return static_cast<ReturnType>(param);
}

int main() {
    int x = 5;
    int&& r = my_move(x);   // x кастуется в rvalue
    std::cout << "r = " << r << "\n";
    
     // remove_reference просто снимает & или && с ТИПА
    std::cout << std::is_same<std::remove_reference<int&>::type,  int>::value << "\n"; // true
    std::cout << std::is_same<std::remove_reference<int&&>::type, int>::value << "\n"; // true
    std::cout << std::is_same<std::remove_reference<int>::type,   int>::value << "\n"; // true
}
```

```cpp
#include <iostream>
#include <type_traits>

// C++14 - короче за счёт decltype(auto)
template<typename T>
decltype(auto) my_move(T&& param) {
    using ReturnType = std::remove_reference_t<T>&&;
    return static_cast<ReturnType>(param);
}

int main() {
    int x = 5;
    int&& r = my_move(x);
    std::cout << "r = " << r << "\n";
}
```

```cpp
#include <iostream>
#include <type_traits>

// Зачем нужен remove_reference: без него ссылки "схлопываются"
template<typename T>
T&& broken_move(T&& param) {          // БЕЗ remove_reference
    return static_cast<T&&>(param);
}

int main() {
    int x = 5;

    // T выводится как int&  (param - lvalue)
    // T&&  =>  int& && => int&   (reference collapsing, Item 28)
    auto&& r = broken_move(x);

    std::cout << std::boolalpha;
    std::cout << "is r an lvalue-ref type? "
              << std::is_lvalue_reference<decltype(r)>::value << "\n";
    // выведет true - broken_move вернул lvalue-ссылку, а не rvalue!
}
```

## 2. std::move НЕ гарантирует перемещение — ловушка с const

Главный урок этого примера: **`std::move` не гарантирует перемещение — если объект `const`, `std::move` молча превращается в копирование**, и компилятор об этом даже не предупреждает.

```cpp
// text объявлен как: const std::string  (параметр по значению, но с const)

std::move(text);
// std::move кастует text к rvalue
// НО text - const, поэтому результат каста: const std::string&&
//                                             ^^^^^ const никуда не делся!
```

```cpp
// У std::string (как и у любого класса с move-семантикой) есть 2 конструктора:
string(const string& rhs);   // copy ctor - принимает lvalue-ref-to-CONST
string(string&& rhs);        // move ctor - принимает rvalue-ref БЕЗ const

// Наш результат: const std::string&&
//
// Можно ли передать const std::string&& в move ctor (string&&)?
//   НЕТ - move ctor требует НЕconst rvalue-ссылку, а у нас const
//
// Можно ли передать const std::string&& в copy ctor (const string&)?
//   ДА - lvalue-ссылка-на-const может привязаться к чему угодно "constному"
//
// => компилятор выбирает COPY CTOR, хотя ты явно написал std::move!
```

```cpp
#include <iostream>
#include <string>
#include <utility>

class Annotation {
public:
    explicit Annotation(const std::string text)
        : value(std::move(text))   // ВЫГЛЯДИТ как move... но это copy
    {
        std::cout << "Annotation ctor called\n";
    }

    const std::string& get() const { return value; }

private:
    std::string value;
};

int main() {
    std::string s = "hello world";
    Annotation a(s);
    std::cout << "s after Annotation ctor = \"" << s << "\"\n";
    // s НЕ опустошилась - потому что value скопирован, а не перемещён
}
```

```cpp
#include <iostream>
#include <string>

// Доказательство того, что вызывается ИМЕННО copy ctor,
// путём подсчёта вызовов move/copy ctor у обёртки над std::string
struct TrackedString {
    std::string data;

    TrackedString(const std::string& s) : data(s) {
        std::cout << "COPY ctor called\n";
    }
    TrackedString(std::string&& s) : data(std::move(s)) {
        std::cout << "MOVE ctor called\n";
    }
};

class Annotation {
public:
    explicit Annotation(const std::string text)
        : value(std::move(text))   // const rvalue -> не бьётся с move ctor
    { }
private:
    TrackedString value;
};

int main() {
    std::string s = "hello world";
    Annotation a(s);
    // Вывод: "COPY ctor called"
    // Потому что std::move(text) даёт const std::string&&,
    // а TrackedString(std::string&&) требует НЕconst rvalue-ref -
    // не подходит, поэтому выбирается TrackedString(const std::string&)
}
```

```cpp
#include <iostream>
#include <string>

// ПРАВИЛЬНАЯ версия - без const, реальный move
struct TrackedString {
    std::string data;

    TrackedString(const std::string& s) : data(s) {
        std::cout << "COPY ctor called\n";
    }
    TrackedString(std::string&& s) : data(std::move(s)) {
        std::cout << "MOVE ctor called\n";
    }
};

class Annotation {
public:
    explicit Annotation(std::string text)   // БЕЗ const!
        : value(std::move(text))
    { }
private:
    TrackedString value;
};

int main() {
    std::string s = "hello world";
    Annotation a(s);
    // Вывод: "MOVE ctor called"
}
```

---

## 3. std::forward — условный каст

```cpp
#include <iostream>
#include <utility>

void process(const int& lvalArg) {
    std::cout << "process(lvalue): " << lvalArg << "\n";
}
void process(int&& rvalArg) {
    std::cout << "process(rvalue): " << rvalArg << "\n";
}

// БЕЗ forward - всегда вызовется lvalue-перегрузка
template<typename T>
void logAndProcess_broken(T&& param) {
    process(param);   // param - всегда lvalue, даже если T&& выведен из rvalue
}

int main() {
    int x = 10;
    logAndProcess_broken(x);            // ожидаем lvalue -> OK
    logAndProcess_broken(std::move(x)); // ожидаем rvalue -> но выведет lvalue!
}
```

```cpp
#include <iostream>
#include <utility>

void process(const int& lvalArg) {
    std::cout << "process(lvalue): " << lvalArg << "\n";
}
void process(int&& rvalArg) {
    std::cout << "process(rvalue): " << rvalArg << "\n";
}

// С forward - сохраняется исходная lvalue/rvalue природа
template<typename T>
void logAndProcess(T&& param) {
    process(std::forward<T>(param));
}

int main() {
    int x = 10;
    logAndProcess(x);            // T = int&  -> forward отдаёт lvalue
    logAndProcess(std::move(x)); // T = int   -> forward отдаёт rvalue
}
```

```cpp
#include <iostream>
#include <utility>

void process(const int& lvalArg) {
    std::cout << "process(const lvalue): " << lvalArg << "\n";
}

void process(int& lvalArg) {
    std::cout << "process(lvalue): " << lvalArg << "\n";
}

// without std::forward process will not call this
void process(int&& rvalArg) {
    std::cout << "process(rvalue): " << rvalArg << "\n";
}

template<typename T>
void logAndProcess_broken(T&& param) {
    process(std::forward<T>(param));   // param - всегда lvalue, даже если T&& выведен из rvalue
}

// БЕЗ forward - всегда вызовется lvalue-перегрузка
// template<typename T>
// void logAndProcess_broken(T&& param) {
//     process(param);
// }

int main() {
    int x = 10;
    // logAndProcess_broken(10);
    logAndProcess_broken(x);            // ожидаем lvalue -> OK
    logAndProcess_broken(std::move(x)); // x = rvalue

    //std::cout << x << " x\n";
}
```

---

## 4. move vs forward на move-конструкторе

```cpp
#include <iostream>
#include <string>
#include <utility>

class Widget {
public:
    Widget() = default;

    // Через std::move - СТАНДАРТНЫЙ способ
    // тут Widget&& rhs это lvalue даже если пришол rvalue
    Widget(Widget&& rhs) : s(std::move(rhs.s)) {
        ++moveCtorCalls;
    }

    static std::size_t moveCtorCalls;
    std::string s = "data";
};
std::size_t Widget::moveCtorCalls = 0;

int main() {
    Widget w1;
    Widget w2(std::move(w1));
    std::cout << "moveCtorCalls = " << Widget::moveCtorCalls << "\n";
    std::cout << "w1.s = \"" << w1.s << "\"\n";  // опустошена (обычно "")
}
```

```cpp
#include <iostream>
#include <string>
#include <utility>

class Widget {
public:
    Widget() = default;

    // Через std::forward - работает так же, но НЕЖЕЛАТЕЛЬНО
    // (нужно явно указывать тип, легко ошибиться)
    Widget(Widget&& rhs) : s(std::forward<std::string>(rhs.s)) {
        ++moveCtorCalls;
    }

    static std::size_t moveCtorCalls;
    std::string s = "data";
};
std::size_t Widget::moveCtorCalls = 0;

int main() {
    Widget w1;
    Widget w2(std::move(w1));
    std::cout << "moveCtorCalls = " << Widget::moveCtorCalls << "\n";
    std::cout << "w1.s = \"" << w1.s << "\"\n";
}
```

```cpp
#include <iostream>
#include <string>
#include <utility>

// Опасность forward: ошибка в шаблонном типе не ловится компилятором,
// просто молча вызывается copy вместо move
class Widget {
public:
    Widget() = default;

    Widget(Widget&& rhs)
        : s(std::forward<std::string&>(rhs.s))  // ОШИБКА: string& вместо string
    {
        ++moveCtorCalls;
    }

    static std::size_t moveCtorCalls;
    std::string s = "data";
};
std::size_t Widget::moveCtorCalls = 0;

int main() {
    Widget w1;
    Widget w2(std::move(w1));
    std::cout << "w1.s = \"" << w1.s << "\"\n";
    // w1.s НЕ опустошена - произошло копирование, а не перемещение,
    // хотя код выглядит так, будто это move-конструктор
}
```

---

## Итог

```cpp
// std::move:    безусловный каст к rvalue.    Ничего не перемещает.
// std::forward: условный каст к rvalue        (только если аргумент был rvalue).
// Оба:          0 инструкций во время выполнения программы.
```

# Item 24: Distinguish universal references from rvalue references

## Основная идея

Чтобы объявить rvalue reference на тип `T`, пишут `T&&`. Кажется логичным, что раз в коде видно `T&&` — значит это rvalue reference. **На самом деле нет**, всё немного сложнее:

```cpp
void f(Widget&& param);              // rvalue reference
Widget&& var1 = Widget();            // rvalue reference
auto&& var2 = var1;                  // НЕ rvalue reference

template<typename T>
void f(std::vector<T>&& param);      // rvalue reference

template<typename T>
void f(T&& param);                   // НЕ rvalue reference
```

У записи `T&&` на самом деле **два разных значения**:

1. **Rvalue reference** — ведёт себя предсказуемо: связывается только с rvalue, основная задача — идентифицировать объекты, которые можно "мувать".
2. **Universal reference** — выглядит как `T&&`, но по факту может быть _как_ rvalue reference, _так и_ lvalue reference. Связывается вообще с чем угодно: rvalue и lvalue, const и non-const, volatile и non-volatile.

> [!tip] Термин Скотт Мейерс называет такие "гибкие" ссылки **universal references** (в C++17 стандарте их официально назвали **forwarding references**).

## Где возникают universal references

Всего два контекста:

**1. Параметры шаблонных функций:**

```cpp
template<typename T>
void f(T&& param);   // param — universal reference
```

**2. Объявления через `auto&&`:**

```cpp
auto&& var2 = var1;  // var2 — universal reference
```

Что общего у этих двух случаев — в обоих происходит **вывод типа (type deduction)**. У `f` выводится тип `T`, у `var2` выводится тип через `auto`.

Если вывода типа **нет** — перед нами обычный rvalue reference:

```cpp
void f(Widget&& param);           // нет вывода типа → rvalue reference
Widget&& var1 = Widget();         // нет вывода типа → rvalue reference
```

## Как определяется, чем станет universal reference

Поскольку universal reference — это ссылка, её обязательно нужно инициализировать. Именно **инициализатор** решает, во что превратится ссылка:

- инициализатор — rvalue → universal reference ведёт себя как rvalue reference;
- инициализатор — lvalue → universal reference ведёт себя как lvalue reference.

```cpp
template<typename T>
void f(T&& param);        // param — universal reference

Widget w;
f(w);                      // передали lvalue → param имеет тип Widget& (lvalue reference)
f(std::move(w));           // передали rvalue → param имеет тип Widget&& (rvalue reference)
```

## Вывод типа — обязателен, но не достаточен

Чтобы ссылка была universal, вывод типа **должен присутствовать**, но этого недостаточно — форма объявления должна быть **строго** `T&&`. Ничего лишнего.

Например, вот это — **НЕ** universal reference, хотя вывод типа есть:

```cpp
template<typename T>
void f(std::vector<T>&& param);   // param — rvalue reference, НЕ universal!

std::vector<int> v;
f(v);   // ОШИБКА! lvalue нельзя привязать к rvalue reference
```

Форма объявления здесь — `std::vector<T>&&`, а не `T&&`. Этого достаточно, чтобы исключить возможность universal reference.

Даже простое добавление `const` уже лишает ссылку статуса universal:

```cpp
template<typename T>
void f(const T&& param);   // param — rvalue reference (не universal)
```

> [!warning] Шаблон ≠ universal reference автоматически Если ты видишь `T&&` внутри шаблона — не спеши считать это universal reference. Наличие шаблона **не гарантирует** вывод типа.

### Пример: `push_back` vs `emplace_back`

```cpp
template<class T, class Allocator = allocator<T>>
class vector {
public:
    void push_back(T&& x);   // выглядит как universal reference, но это НЕ так
    ...
};
```

`push_back` не может существовать без конкретной инстанциации `vector`, а значит тип `T` уже полностью определён до вызова функции — вывода типа тут нет:

```cpp
std::vector<Widget> v;
// компилятор инстанциирует:
class vector<Widget, allocator<Widget>> {
public:
    void push_back(Widget&& x);   // обычный rvalue reference
    ...
};
```

А вот `emplace_back` — совсем другое дело, там вывод типа реально происходит:

```cpp
template<class T, class Allocator = allocator<T>>
class vector {
public:
    template<class... Args>
    void emplace_back(Args&&... args);   // universal reference (parameter pack)
    ...
};
```

Тип-параметр здесь называется `Args`, а не `T` — и это нормально: важна не буква, а **форма** (`type&&`) и наличие вывода типа при каждом вызове.

```cpp
template<typename MyTemplateType>
void someFunc(MyTemplateType&& param);   // universal reference, хоть имя типа и другое
```

## `auto&&` universal references

Переменные, объявленные через `auto&&`, тоже universal references — форма правильная (`T&&`), и вывод типа присутствует. В C++11 это редкость, а вот в C++14 они встречаются часто — например, в лямбдах с параметрами `auto&&`:

```cpp
auto timeFuncInvocation =
    [](auto&& func, auto&&... params)   // C++14
{
    // засекли время
    std::forward<decltype(func)>(func)(
        std::forward<decltype(params)>(params)...
    );
    // остановили время, записали результат
};
```

`func` — universal reference, которая привязывается к любому вызываемому объекту (lvalue или rvalue). `params` — parameter pack из universal references, привязывающийся к произвольному числу аргументов произвольных типов. За счёт этого `timeFuncInvocation` умеет замерять время выполнения почти любой функции.

## Итоговая таблица: как отличить

|Что видишь в коде|Вывод типа есть?|Форма строго `T&&`?|Что это на самом деле|
|---|---|---|---|
|`void f(Widget&& p)`|нет|—|rvalue reference|
|`template<T> void f(T&& p)`|да|да|**universal reference**|
|`template<T> void f(std::vector<T>&& p)`|да|нет (`vector<T>&&`)|rvalue reference|
|`template<T> void f(const T&& p)`|да|нет (есть `const`)|rvalue reference|
|`auto&& var = x;`|да|да|**universal reference**|
|`Widget&& var = Widget();`|нет|—|rvalue reference|

## Вещи, которые нужно помнить

- Если параметр шаблонной функции имеет тип `T&&` для выводимого типа `T`, либо объект объявлен через `auto&&` — перед тобой universal reference.
- Если форма объявления не строго `type&&`, либо вывод типа отсутствует — `type&&` означает rvalue reference.
- Universal reference ведёт себя как rvalue reference, если инициализирована rvalue-объектом, и как lvalue reference, если инициализирована lvalue-объектом.

# Item 25: Use std::move on rvalue references, std::forward on universal references

## Основная идея

Правило простое:

- **rvalue reference** → `std::move`
- **universal reference** → `std::forward`

Почему так: rvalue reference _всегда_ привязана к rvalue (объекту, который можно мувать), поэтому её можно кастовать в rvalue **безусловно**. Universal reference _иногда_ привязана к lvalue, поэтому кастовать в rvalue нужно **условно** — только если она была инициализирована rvalue.

```cpp
#include <iostream>
#include <utility>

// --------------------------------------------------
// Функции, которые различают lvalue и rvalue
// --------------------------------------------------
void process(int& x)
{
    std::cout << "process(int&)  -> LVALUE, value = " << x << '\n';
}

void process(int&& x)
{
    std::cout << "process(int&&) -> RVALUE, value = " << x << '\n';
}

// --------------------------------------------------
// Universal Reference
// --------------------------------------------------
template<typename T>
void wrapper(T&& x)
{
    std::cout << "wrapper(): ";

    // ВАЖНО:
    // x внутри функции всегда является LVALUE,
    // даже если в wrapper() передали RVALUE.
    //
    // Поэтому здесь std::forward<T>(x)
    // восстанавливает исходную категорию:
    //
    // lvalue -> lvalue
    // rvalue -> rvalue

    //если коротчо то forward кастует в ориганальный тип который был передан
    process(std::forward<T>(x));
}

// --------------------------------------------------
// main
// --------------------------------------------------

int main()
{
    // ==============================================
    // 1. LVALUE
    // ==============================================
    int a = 10;

    std::cout << "1. Calling wrapper(a):\n";

    wrapper(a);

    // ==============================================
    // 2. RVALUE
    // ==============================================
    std::cout << "\n2. Calling wrapper(20):\n";

    wrapper(20);

    // ==============================================
    // 3. Явно превращаем LVALUE в RVALUE
    // ==============================================
    std::cout << "\n4. Calling wrapper(std::move(a)):\n";
    
    wrapper(std::move(a));

    return 0;
}
```

```cpp
class Widget {
public:
    // rhs — rvalue reference → std::move
    Widget(Widget&& rhs)
        : name(std::move(rhs.name)),
          p(std::move(rhs.p))
    { }

    // newName — universal reference → std::forward
    template<typename T>
    void setName(T&& newName)
    { name = std::forward<T>(newName); }

private:
    std::string name;
    std::shared_ptr<SomeDataStructure> p;
};
```

## Нельзя путать

| Ошибка                             | Последствие                                                 |
| ---------------------------------- | ----------------------------------------------------------- |
| `std::forward` на rvalue reference | Работает, но многословно, подвержено ошибкам, неидиоматично |
| `std::move` на universal reference | **Опасно**: может молча «украсть» значение у lvalue         |

Пример плохого кода:

```cpp
template<typename T>
void setName(T&& newName)
{ name = std::move(newName); }   // компилируется, но это bad, bad, bad!

Widget w;
auto n = getWidgetName();        // n — локальная переменная
w.setName(n);                    // n перемещён в w!
// значение n теперь неопределено
```

Вызывающий уверен, что `setName` только читает `n`, а на деле `n` вернулся пустым.

## «А может, просто сделать две перегрузки?»

```cpp
class Widget {
public:
    void setName(const std::string& newName)   // для const lvalue
    { name = newName; }

    void setName(std::string&& newName)        // для rvalue
    { name = std::move(newName); }
};
```

Работает, но у такого подхода три минуса:

1. **Больше кода** — две функции вместо одного шаблона.
2. **Менее эффективно.** Для `w.setName("Adela Novak")`:
    - universal reference: строковый литерал сразу идёт в `operator=` у `std::string`, временных объектов нет;
    - перегрузки: создаётся временный `std::string` (конструктор) → move-присваивание → деструктор временного.
3. **Не масштабируется** (самая серьёзная проблема): для `n` параметров нужно `2^n` перегрузок.

Для функций с произвольным числом параметров перегрузки вообще невозможны — только universal references:

```cpp
template<class T, class... Args>
shared_ptr<T> make_shared(Args&&... args);   // C++11

template<class T, class... Args>
unique_ptr<T> make_unique(Args&&... args);   // C++14
```

Внутри таких функций `std::forward` применяется к каждому параметру при передаче дальше.

## Применяй move/forward только к последнему использованию

Если объект нужен в функции несколько раз, нельзя двигать его раньше времени:

```cpp
template<typename T>
void setSignText(T&& text)               // text — universal reference
{
    sign.setText(text);                  // используем, но НЕ меняем

    auto now = std::chrono::system_clock::now();

    signHistory.add(now, std::forward<T>(text));   // последнее использование → forward
}
```

Для `std::move` то же самое. В редких случаях вместо него нужен `std::move_if_noexcept` (см. Item 14).

## Возврат по значению

Если функция возвращает по значению объект, привязанный к rvalue reference или universal reference — применяй `std::move` / `std::forward` в `return`.

**rvalue reference + `std::move`:**

```cpp
Matrix operator+(Matrix&& lhs, const Matrix& rhs)
{
    lhs += rhs;
    return std::move(lhs);   // lhs переместится в возвращаемое значение
}
// без std::move → lhs это lvalue → произойдёт КОПИРОВАНИЕ
```

Если у `Matrix` нет move-конструктора — ничего страшного, будет копирование. Если его добавят позже — код автоматически выиграет. Терять нечего.

**universal reference + `std::forward`:**

```cpp
template<typename T>
Fraction reduceAndCopy(T&& frac)
{
    frac.reduce();
    return std::forward<T>(frac);   // rvalue → move, lvalue → copy
}
// без std::forward → frac всегда копируется
```

## Ловушка: не применяй std::move к локальным объектам при возврате

Типичная «оптимизация», которая на деле вредит:

```cpp
Widget makeWidget()
{
    Widget w;
    // ...
    return std::move(w);   // НЕ ДЕЛАЙ ТАК!
}
```

### Почему это плохо — RVO

**RVO (Return Value Optimization)** — компилятор может сконструировать локальный объект сразу в памяти возвращаемого значения и вообще не копировать/не мувать. Условия:

1. Тип локального объекта совпадает с типом возвращаемого значения.
2. Возвращается именно сам локальный объект.

```cpp
Widget makeWidget()
{
    Widget w;
    // ...
    return w;   // оба условия выполнены → RVO, ничего не копируется
}
```

В версии с `std::move(w)` возвращается уже **не объект, а ссылка на него** → условие 2 нарушено → RVO невозможна → компилятор обязан делать move.

### А если компилятор не сделает RVO?

Стандарт гарантирует: если условия RVO выполнены, но компилятор не стал делать elision, то возвращаемый объект **обязан трактоваться как rvalue**. То есть:

```cpp
return w;   // эквивалентно return std::move(w), если нет elision
```

То же самое для параметров, переданных по значению:

```cpp
Widget makeWidget(Widget w)   // параметр по значению
{
    // ...
    return w;                 // компилятор обязан трактовать как rvalue
}
```

**Итог:** `std::move` на возвращаемом локальном объекте ничем не помогает (компилятор и так обязан его мувать), но может помешать (блокирует RVO).

`std::move` на локальной переменной бывает уместен, когда ты передаёшь её в функцию и больше не используешь — но не в `return`, который и так подходит под RVO.

## Итоговая таблица

|Ситуация|Что применять|
|---|---|
|Передаём rvalue reference дальше|`std::move`|
|Передаём universal reference дальше|`std::forward<T>`|
|Объект используется несколько раз|move/forward только на **последнем** использовании|
|Возвращаем по значению rvalue reference|`return std::move(x);`|
|Возвращаем по значению universal reference|`return std::forward<T>(x);`|
|Возвращаем по значению локальный объект / by-value параметр|`return x;` (**без** move)|
|`std::move` на universal reference|Никогда|
|`std::forward` на rvalue reference|Избегать|

## Вещи, которые нужно помнить

- Применяй `std::move` к rvalue references и `std::forward` к universal references при **последнем** использовании каждой.
- Делай то же самое для rvalue references и universal references, которые возвращаются из функций по значению.
- **Никогда** не применяй `std::move` или `std::forward` к локальным объектам, если они иначе подходят под RVO.

#  Item 26: Avoid overloading on universal references. (Избегайте перегрузки функций с универсальными ссылками)

### 1. Исходная задача: `logAndAdd`

Версия с `const std::string&` неэффективна: `name` всегда копируется в `names`.

- lvalue: копия неизбежна.
- rvalue `std::string`: можно было бы переместить, но происходит копирование.
- строковый литерал: можно было бы создать строку прямо внутри контейнера, но создаётся временный `std::string`, а потом он копируется.

```cpp
// g++ -std=c++14 main.cpp -o main && ./main
#include <iostream>
#include <set>
#include <string>
#include <chrono>
#include <utility>

// Простой класс, который печатает, что с ним делают (создание / копия / перемещение).
// Нужен только чтобы увидеть разницу между вариантами.
struct Tracker {
    std::string s;
    Tracker(const char* c) : s(c) { std::cout << "    создан из литерала: " << s << "\n"; }
    Tracker(const Tracker& o) : s(o.s) { std::cout << "    КОПИЯ: " << s << "\n"; }
    Tracker(Tracker&& o) noexcept : s(std::move(o.s)) { std::cout << "    ПЕРЕМЕЩЕНИЕ: " << s << "\n"; }
    bool operator<(const Tracker& o) const { return s < o.s; }
};

std::multiset<Tracker> names; // global data structure

void log(std::chrono::system_clock::time_point, const char* what) {
    std::cout << "  log: " << what << "\n";
}

// Версия 1: const& (как в начале Item 26)
void logAndAdd_old(const Tracker& name)
{
    auto now = std::chrono::system_clock::now(); // get current time
    log(now, "logAndAdd_old");                   // make log entry
    
    names.emplace(name);                         // всегда копия
                                                 // создает элемент в нутри памяти контейнера
                                                 // вызывает ctor copy или move Tracker в нутри контейрера
}

// Версия 2: универсальная ссылка + std::forward
template<typename T>
void logAndAdd(T&& name)
{
    auto now = std::chrono::system_clock::now();
    log(now, "logAndAdd");
    names.emplace(std::forward<T>(name));        // копия / move / создание на месте
}

// Перегрузка по индексу (из книги)
Tracker nameFromIdx(int idx) { return Tracker("FromIdx"); }

void logAndAdd(int idx)
{
    auto now = std::chrono::system_clock::now();
    log(now, "logAndAdd(int)");
    names.emplace(nameFromIdx(idx));
}

int main()
{
    // std::cout << "=== Версия 1: const& ===\n";
    Tracker petName("Darla");
    
    std::cout << "lvalue:\n";   logAndAdd_old(petName);
    std::cout << "rvalue:\n";   logAndAdd_old(Tracker("Persephone"));
    std::cout << "литерал:\n";  logAndAdd_old("Patty Dog"); // const char [10]
                                                            // компилятор создает сам временный обьект
                                                            // потому что есть ctor Tracker(const Tracker& o)
                                                            // implicit conversion

    std::cout << "\n=== Версия 2: T&& ===\n";
    std::cout << "lvalue:\n";   logAndAdd(petName);                   // копия
    std::cout << "rvalue:\n";   logAndAdd(Tracker("Persephone"));     // перемещение
    std::cout << "литерал:\n";  logAndAdd("Patty Dog");               // без копий и move

    std::cout << "\n=== int-перегрузка ===\n";
    logAndAdd(22);                                                    // вызовется int-версия

    //Проблема из книги: раскомментируй - будет ошибка компиляции.
    //short попадает в шаблон T&& (точное совпадение), а не в int (нужна промоция).
    //short nameIdx = 5;
    //logAndAdd(nameIdx);
}
```

**Почему ошибка:**

- Шаблон выводит `T = short`, это точное совпадение.
- Для `int`-перегрузки нужно integral promotion.
- Точное совпадение побеждает, поэтому вызывается шаблон.
- Шаблон передаёт `short` в конструктор `std::string`, а такого конструктора нет, и получается ошибка компиляции.

**Вывод:** функции с универсальными ссылками самые «жадные» в C++. Они дают точное совпадение почти для любого типа аргумента и перехватывают вызовы, рассчитанные на другие перегрузки.

### 4. Особенно опасно: perfect-forwarding конструктор

cpp

```cpp
class Person {
public:
template<typename T>
explicit Person(T&& n) // perfect forwarding ctor;
: name(std::forward<T>(n)) {} // initializes data member
explicit Person(int idx) // int ctor
: name(nameFromIdx(idx)) {}
…
private:
std::string name;
};
```

- Типы `short`, `long`, `std::size_t` и т.п. уходят в шаблонный конструктор, как и в `logAndAdd`.
- Кроме того, компилятор сам генерирует copy и move конструкторы (Item 17), и они тоже участвуют в перегрузке:

cpp

```cpp
class Person {
public:
template<typename T> // perfect forwarding ctor
explicit Person(T&& n)
: name(std::forward<T>(n)) {}
explicit Person(int idx); // int ctor
Person(const Person& rhs); // copy ctor
// (compiler-generated)
Person(Person&& rhs); // move ctor
… // (compiler-generated)
};
```

#### Копирование неконстантного lvalue

cpp

```cpp
Person p("Nancy");
auto cloneOfP(p); // create new Person from p;
// this won't compile!
```

**Почему:**

- `p` это неконстантный lvalue.
- Шаблон инстанцируется как `Person(Person&)`, точное совпадение.
- Copy-конструктор требует `const Person&`, то есть добавления `const`.
- Точное совпадение лучше, поэтому вызывается шаблон. Он пытается инициализировать `std::string` объектом `Person`, и получается ошибка.

cpp

```cpp
class Person {
public:
explicit Person(Person& n) // instantiated from
: name(std::forward<Person&>(n)) {} // perfect-forwarding
// template
explicit Person(int idx); // as before
Person(const Person& rhs); // copy ctor
… // (compiler-generated)
};
```

#### Копирование константного объекта

cpp

```cpp
const Person cp("Nancy"); // object is now const
auto cloneOfP(cp); // calls copy constructor!
```

Теперь у обоих кандидатов одинаковая сигнатура. По правилу C++ при равенстве побеждает обычная (нешаблонная) функция, то есть copy-конструктор.

cpp

```cpp
class Person {
public:
explicit Person(const Person& n); // instantiated from
// template
Person(const Person& rhs); // copy ctor
// (compiler-generated)
…
};
```

### 5. Наследование усугубляет проблему

cpp

```cpp
class SpecialPerson: public Person {
public:
SpecialPerson(const SpecialPerson& rhs) // copy ctor; calls
: Person(rhs) // base class
{ … } // forwarding ctor!
SpecialPerson(SpecialPerson&& rhs) // move ctor; calls
: Person(std::move(rhs)) // base class
{ … } // forwarding ctor!
};
```

Здесь в базовый класс передаётся аргумент типа `SpecialPerson`. Для шаблона это точное совпадение лучше, чем преобразование к `Person`, поэтому копирующий и перемещающий конструкторы производного класса вызывают не copy/move базового класса, а его perfect-forwarding конструктор. Код не компилируется, так как у `std::string` нет конструктора от `SpecialPerson`.

### 6. Что делать, если нужна и пересылка, и особая обработка некоторых типов

Есть несколько способов, им посвящён **Item 27** (следующий).

### Things to Remember (итог)

- Перегрузка по универсальной ссылке почти всегда приводит к тому, что шаблонная перегрузка вызывается чаще, чем ожидается.
- Perfect-forwarding конструкторы особенно проблемны:
    - для неконстантных lvalue они лучше подходят, чем copy-конструктор;
    - они перехватывают вызовы copy/move конструкторов базового класса из производного.

# **Item 27. Familiarize yourself with alternatives to overloading on universal references (Альтернативы перегрузке универсальных ссылок Universal References)**

**Главная идея:** универсальные ссылки (`T&&`) в шаблонных функциях могут перехватывать вызовы, предназначенные для других перегрузок. Это особенно опасно для конструкторов.

Автор рассматривает пять способов решения этой проблемы.

## **1. Отказ от перегрузки (Abandon overloading)**

Вместо перегрузки использовать разные имена функций.

Например:

```cpp
logAndAddName(name);
logAndAddNameIdx(index);
```

**Суть:**

- Не возникает конфликта между перегрузками.
- Компилятору не приходится выбирать между универсальной ссылкой и другими вариантами.
- Не подходит для конструкторов, поскольку их имена определяются языком (`Person`).

## **2. Передача через const T& (Pass by const T&)**

Вместо универсальной ссылки использовать обычную константную ссылку.

Пример:

```cpp
#include <iostream>
#include <string>

class Person
{
public:
    explicit Person(const std::string& n)
        : name(n)
    {
    }

    explicit Person(int idx)
        : name(nameFromIdx(idx))
    {
    }

private:
    std::string name;

    static std::string nameFromIdx(int idx)
    {
        return "Person_" + std::to_string(idx);
    }
};

int main()
{
    Person p1("John");
    Person p2(10);

    return 0;
}
```

**Суть:**

- Тип аргумента известен заранее.
- Нет универсального перехвата аргументов.
- Может потребоваться создание временного объекта `std::string`.
- Проще понимать и отлаживать.

## **3. Передача по значению (Pass by value)**

Иногда передача по значению оказывается эффективнее, чем ожидается.

Оригинальный код автора:

```cpp
class Person {
public:
    explicit Person(std::string n) // replaces T&& ctor; see
        : name(std::move(n)) {} // Item 41 for use of std::move

    explicit Person(int idx) // as before
        : name(nameFromIdx(idx)) {}

private:
    std::string name;
};
```

Полный пример для компиляции (C++11):

```cpp
#include <iostream>
#include <string>
#include <utility>

class Person
{
public:
    explicit Person(std::string n)
        : name(std::move(n))
    {
    }

    explicit Person(int idx)
        : name(nameFromIdx(idx))
    {
    }

    void print() const
    {
        std::cout << name << '\n';
    }

private:
    std::string name;

    static std::string nameFromIdx(int idx)
    {
        return "Person_" + std::to_string(idx);
    }
};

int main()
{
    Person p1("John");
    Person p2(10);

    p1.print();
    p2.print();

    return 0;
}
```

**Что происходит:**

1. Аргумент копируется или перемещается в параметр `n`.
2. `std::move(n)` позволяет переместить строку в `name`.
3. Для строковых аргументов используется конструктор со `std::string`.
4. Для целочисленных аргументов используется конструктор с `int`.

## **4. Tag Dispatch**

Важная техника C++ Templates

Tag Dispatch позволяет использовать перегрузку вместе с универсальными ссылками, не создавая проблем выбора перегрузки.

Автор использует пример `logAndAdd`.

### **4.1. Исходная функция**

Оригинальный код:

```cpp
#include <set>
#include <string>
#include <utility>
#include <chrono>

std::multiset<std::string> names;

template<typename T>
void logAndAdd(T&& name)
{
    auto now = std::chrono::system_clock::now();
    log(now, "logAndAdd");
    names.emplace(std::forward<T>(name));
}
```

Здесь `log()` — вспомогательная функция автора, реализация которой в исходном фрагменте не приводится.

### **4.2. Проблема с std::is_integral**

Автор сначала предлагает:

```cpp
template<typename T>
void logAndAdd(T&& name)
{
    logAndAddImpl(std::forward<T>(name), std::is_integral<T>());
}
```

Проблема: если передать `int` как lvalue, тип `T` будет выведен как `int&`.

`std::is_integral<int&>` возвращает `false`.

Поэтому необходимо убрать ссылку.

### **4.3. Исправленный вариант**

Оригинальный код автора:

```cpp
template<typename T>
void logAndAdd(T&& name)
{
    logAndAddImpl(std::forward<T>(name), std::is_integral<typename std::remove_reference<T>::type>());
}
```

В C++14 можно короче:

```cpp
std::remove_reference_t<T>
```

### **4.4. Первая перегрузка logAndAddImpl**

Оригинальный код:

```cpp
template<typename T>
void logAndAddImpl(T&& name, std::false_type)
{
    auto now = std::chrono::system_clock::now();
    log(now, "logAndAdd");
    names.emplace(std::forward<T>(name));
}
```

Она обрабатывает нецелочисленные типы.

### **4.5. Вторая перегрузка**

Оригинальный код:

```cpp
std::string nameFromIdx(int idx);

void logAndAddImpl(int idx, std::true_type)
{
    logAndAdd(nameFromIdx(idx));
}
```

Она обрабатывает целочисленные типы.

### **4.6. Полный пример Tag Dispatch**

C++11:

```cpp
#include <iostream>
#include <set>
#include <string>
#include <utility>
#include <chrono>
#include <type_traits>

std::multiset<std::string> names;

void log(std::chrono::system_clock::time_point, const char*)
{
}

std::string nameFromIdx(int idx)
{
    return "Person_" + std::to_string(idx);
}

template<typename T>
void logAndAdd(T&& name);

template<typename T>
void logAndAddImpl(T&& name, std::false_type)
{
    auto now = std::chrono::system_clock::now();
    log(now, "logAndAdd");
    names.emplace(std::forward<T>(name));
}

void logAndAddImpl(int idx, std::true_type)
{
    logAndAdd(nameFromIdx(idx));
}

template<typename T>
void logAndAdd(T&& name)
{
    logAndAddImpl(
        std::forward<T>(name),
        std::is_integral<typename std::remove_reference<T>::type>()
    );
}

int main()
{
    std::string name = "John";
    int index = 10;

    logAndAdd(name);
    logAndAdd(index);
    logAndAdd("Alice");

    for (const auto& item : names)
    {
        std::cout << item << '\n';
    }

    return 0;
}
```

**Как это работает:**

- `std::true_type` — маркер для целочисленного типа.
- `std::false_type` — маркер для остальных типов.
- Компилятор выбирает нужную перегрузку по типу второго аргумента.
- `std::forward<T>` сохраняет категорию значения аргумента.

Именно это называется Tag Dispatch.

## **5. Ограничение шаблонов через std::enable_if**

Tag Dispatch не решает все проблемы.

Особенно это касается конструкторов `Person`, где компилятор может самостоятельно создавать copy и move constructors.

Нужно сделать так, чтобы шаблонный конструктор вообще не участвовал в выборе, если переданный тип не подходит.

Для этого используется `std::enable_if`.

### **5.1. Базовая форма**

Оригинальный код автора:

```cpp
class Person {
public:
    template<typename T,
        typename = typename std::enable_if<condition>::type>
    explicit Person(T&& n);

private:
    std::string name;
};
```

`std::enable_if` разрешает существование шаблона только при выполнении условия.

Если условие `false`, шаблон исключается из рассмотрения при выборе перегрузки.

### **5.2. Проверка типа через std::is_same**

Нужно запретить универсальному конструктору принимать сам `Person`.

Автор предлагает:

```cpp
!std::is_same<Person, T>::value
```

Но этого недостаточно.

Например:

```cpp
Person p("Nancy");
auto cloneOfP(p);
```

При передаче lvalue тип `T` становится `Person&`.

Поэтому `std::is_same<Person, Person&>` возвращает `false`.

### **5.3. Использование std::decay**

`std::decay` убирает:

- Ссылки.
    
- `const`.
    
- `volatile`.
    

Оригинальное условие:

```cpp
!std::is_same<Person, typename std::decay<T>::type>::value
```

### **5.4. Конструктор C++11**

Оригинальный код автора:

```cpp
class Person {
public:
    template<
        typename T,
        typename = typename std::enable_if<
            !std::is_same<Person,
                typename std::decay<T>::type
            >::value
        >::type
    >
    explicit Person(T&& n);

private:
    std::string name;
};
```

### **5.5. Проблема наследования**

Рассмотрим:

```cpp
class SpecialPerson : public Person {
public:
    SpecialPerson(const SpecialPerson& rhs)
        : Person(rhs)
    {
    }

    SpecialPerson(SpecialPerson&& rhs)
        : Person(std::move(rhs))
    {
    }
};
```

Проблема: `SpecialPerson` не является `Person` в смысле `std::is_same`.

Универсальный конструктор `Person` снова перехватывает вызов.

### **5.6. Использование std::is_base_of**

Нужно исключить не только `Person`, но и все классы, унаследованные от `Person`.

Оригинальный код автора:

```cpp
class Person {
public:
    template<
        typename T,
        typename = typename std::enable_if<
            !std::is_base_of<Person,
                typename std::decay<T>::type
            >::value
        >::type
    >
    explicit Person(T&& n);

private:
    std::string name;
};
```

`std::is_base_of<Base, Derived>` проверяет, является ли один класс базовым для другого.

### **5.7. Вариант C++14**

Благодаря `std::enable_if_t` и `std::decay_t` код становится короче.

Оригинальный код автора:

```cpp
class Person { // C++14
public:
    template<
        typename T,
        typename = std::enable_if_t<
            !std::is_base_of<Person,
                std::decay_t<T>
            >::value
        >
    >
    explicit Person(T&& n);

private:
    std::string name;
};
```

## **6. Финальное решение автора**

Теперь нужно решить обе проблемы:

1. Не позволять универсальному конструктору перехватывать `Person` и его наследников.
    
2. Не позволять ему перехватывать целочисленные аргументы.
    

Для этого объединяются `std::is_base_of` и `std::is_integral`.

Финальный вариант автора — C++14

Оригинальный код:

```cpp
class Person {
public:
    template<
        typename T,
        typename = std::enable_if_t<
            !std::is_base_of<Person, std::decay_t<T>>::value
            &&
            !std::is_integral<std::remove_reference_t<T>>::value
        >
    >
    explicit Person(T&& n)
        : name(std::forward<T>(n))
    { … }

    explicit Person(int idx)
        : name(nameFromIdx(idx))
    { … }

    … // copy and move ctors, etc.

private:
    std::string name;
};
```

`…` — пропуски в оригинальной книге, а не код C++.

### **Полный пример для компиляции (C++14)**

Ниже та же логика, но с реализацией вспомогательных частей:

```cpp
#include <iostream>
#include <string>
#include <utility>
#include <type_traits>

class Person
{
public:
    template<
        typename T,
        typename = std::enable_if_t<
            !std::is_base_of<Person, std::decay_t<T>>::value
            &&
            !std::is_integral<std::remove_reference_t<T>>::value
        >
    >
    explicit Person(T&& n)
        : name(std::forward<T>(n))
    {
        static_assert(
            std::is_constructible<std::string, T>::value,
            "Parameter n can't be used to construct a std::string"
        );
    }

    explicit Person(int idx)
        : name(nameFromIdx(idx))
    {
    }

    Person(const Person&) = default;
    Person(Person&&) = default;

    void print() const
    {
        std::cout << name << '\n';
    }

private:
    std::string name;

    static std::string nameFromIdx(int idx)
    {
        return "Person_" + std::to_string(idx);
    }
};

class SpecialPerson : public Person
{
public:
    SpecialPerson(const SpecialPerson& rhs)
        : Person(rhs)
    {
    }

    SpecialPerson(SpecialPerson&& rhs)
        : Person(std::move(rhs))
    {
    }
};

int main()
{
    Person p1("Nancy");
    Person p2(10);

    Person p3(p1);
    Person p4(std::move(p2));

    SpecialPerson sp1("Alice");
    SpecialPerson sp2(sp1);
    SpecialPerson sp3(std::move(sp1));

    p1.print();
    p3.print();
    p4.print();
    sp2.print();
    sp3.print();

    return 0;
}
```

## **7. static_assert и std::is_constructible**

У универсальных ссылок есть ещё один недостаток: сообщения об ошибках могут быть очень длинными и непонятными.

Автор приводит пример:

```
Person p(u"Konrad Zuse");
```

Здесь передаётся строка `char16_t`, а `std::string` ожидает другой тип символов.

Для проверки совместимости типов используется `std::is_constructible`.

Оригинальный код автора:

```
static_assert(
    std::is_constructible<std::string, T>::value,
    "Parameter n can't be used to construct a std::string"
);
```

**Суть:**

- `std::is_constructible` проверяет возможность создания объекта заданного типа.
    
- `static_assert` проверяет условие во время компиляции.
    
- При нарушении условия появляется собственное сообщение об ошибке.
    

Однако автор предупреждает: поскольку `static_assert` находится в теле конструктора, а инициализация `name` происходит раньше, компилятор всё равно может сначала вывести длинные сообщения об ошибках.

## **8. Сравнение всех подходов**

|Подход|Perfect Forwarding|Сложность|
|---|---|---|
|Разные имена функций|Нет|Низкая|
|`const T&`|Нет|Низкая|
|Передача по значению|Нет|Низкая|
|Tag Dispatch|Да|Средняя|
|`std::enable_if`|Да|Высокая|

## **9. Что нужно запомнить**

1. Универсальные ссылки `T&&` могут перехватывать аргументы, предназначенные другим перегрузкам.
2. Иногда проще отказаться от перегрузки и использовать разные имена функций.
3. Передача по значению может быть эффективной, если объект всё равно нужно копировать.
4. Tag Dispatch использует `std::true_type` и `std::false_type` для выбора реализации на этапе компиляции.
5. `std::remove_reference` убирает ссылку из типа.
    
6. `std::decay` убирает ссылки и cv-квалификаторы.
    
7. `std::is_base_of` проверяет наследование.
    
8. `std::is_integral` проверяет, является ли тип целочисленным.
    
9. `std::enable_if` позволяет исключать шаблоны из рассмотрения при выборе перегрузки.
    
10. Perfect Forwarding повышает эффективность, но усложняет использование и сообщения об ошибках.