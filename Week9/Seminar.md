# Семинар 9: Указатели и масиви. Указатели и символни низове. Работа с текст

## Кратко припомняне

```cpp
int a = 5;
int* ptr = &a;   // ptr пази адреса на a
*ptr = 7;        // дерефериране (dereference) – променяме a през указателя
ptr = nullptr;   // „не сочи никъде“ – НЕ се дереферира!
```

- `&x` – взима адреса на `x` (от `T` получаваме `T*`).
- `*p` – достъпва стойността на адреса, пазен в `p` (от `T*` получаваме `T`).
- `p + k` премества указателя с `k` **елемента** напред, т.е. с `k * sizeof(T)` байта.

---

## Връзка масив – указател

### Масивът се „разпада“ до указател (array decay)

Елементите на масив стоят **последователно** в паметта. Когато използваме името на масива в израз, то почти винаги се превръща (decay) в **указател към първия му елемент**.

```cpp
#include <iostream>

int main() {
    int arr[] = {1, 2, 3};
    int* ptr = arr;          // същото като: int* ptr = &arr[0];

    std::cout << *ptr << std::endl;   // 1
    std::cout << ptr[1] << std::endl; // 2

    ptr++;                   // вече сочи към arr[1]
    std::cout << ptr[0] << std::endl; // 2
    std::cout << ptr[1] << std::endl; // 3
    return 0;
}
```

```text
             arr[0]  arr[1]  arr[2]
           +-------+-------+-------+
 arr:      |   1   |   2   |   3   |
           +-------+-------+-------+
 адрес:     0x100   0x104   0x108      (sizeof(int) == 4)
              ^       ^
              |       |
          ptr (преди) ptr (след ptr++)
```

### `arr[i]` е същото като `*(arr + i)`

Операторът `[]` всъщност е адресна аритметика + дерефериране:

```cpp
arr[i]  ==  *(arr + i)
&arr[i] ==  arr + i
```

Затова `[]` работи и върху указатели: `ptr[i] == *(ptr + i)`.

> [!TIP]
> Любопитен (но **не** препоръчителен) страничен ефект: понеже `*(arr + i) == *(i + arr)`, изразът `i[arr]` също се компилира и е равен на `arr[i]`.

### Масивът НЕ е указател

Въпреки decay-а, масивът и указателят са различни типове:

| | `int arr[5];` | `int* ptr = arr;` |
| --- | --- | --- |
| `sizeof` | `5 * sizeof(int)` = 20 | размер на адрес (8 на 64-битова система) |
| Може ли да се пренасочи? | **Не** – `arr = ...;` и `arr++` са грешки | **Да** – `ptr++`, `ptr = other;` |
| Какво пази? | самите елементи | само един адрес |

```cpp
#include <iostream>

int main() {
    int arr[5] = {1, 2, 3, 4, 5};
    int* ptr = arr;

    std::cout << sizeof(arr) << std::endl;                 // 20
    std::cout << sizeof(ptr) << std::endl;                 // 8 (на 64-битова система)
    std::cout << sizeof(arr) / sizeof(arr[0]) << std::endl; // 5 – брой елементи
    // arr++;  // ГРЕШКА: масивът не може да се пренасочва
    return 0;
}
```

### Разлика и сравнение на указатели

Два указателя **в един и същ масив** могат да се изваждат – резултатът е **броят елементи** между тях (тип `std::ptrdiff_t`), а не байтове. Могат и да се сравняват с `<`, `>`, `==`, `!=`.

```cpp
#include <iostream>

int main() {
    int arr[] = {10, 20, 30, 40};
    int* first = arr;
    int* last = arr + 3;

    std::cout << last - first << std::endl;     // 3
    std::cout << (first < last) << std::endl;   // 1
    return 0;
}
```

> [!WARNING]
> Можем да **образуваме** указател към позицията точно след последния елемент (`arr + size`, т.нар. past-the-end), но **не** можем да го дереферираме. Всичко отвъд това (`arr + size + 1`, `arr - 1`) е недефинирано поведение (undefined behavior).

---

## Обхождане на масив с указател

Три еквивалентни начина за отпечатване на масив:

```cpp
#include <iostream>

int main() {
    const int SIZE = 5;
    int arr[SIZE] = {3, 1, 4, 1, 5};

    // 1) с индекс
    for (int i = 0; i < SIZE; i++)
        std::cout << arr[i] << " ";
    std::cout << std::endl;

    // 2) с индекс и адресна аритметика
    for (int i = 0; i < SIZE; i++)
        std::cout << *(arr + i) << " ";
    std::cout << std::endl;

    // 3) с „движещ се“ указател от началото до past-the-end
    for (const int* p = arr; p != arr + SIZE; p++)
        std::cout << *p << " ";
    std::cout << std::endl;

    return 0;
}
```

Обхождане отзад напред:

```cpp
for (const int* p = arr + SIZE - 1; p >= arr; p--)  // внимание: p >= arr
    std::cout << *p << " ";
```

> [!NOTE]
> Строго погледнато, при последната итерация `p--` образува `arr - 1`, което стандартът не позволява. На практика работи, но по-чистият вариант е `for (const int* p = arr + SIZE; p != arr; ) { --p; ... }` или просто цикъл с индекс.

---

## Подаване на масив на функция

Масив **никога не се копира** при подаване на функция – подава се указател към първия елемент. Затова следните три декларации са **напълно еквивалентни**:

```cpp
void printArray(int arr[5], int size);  // числото 5 се игнорира!
void printArray(int arr[], int size);
void printArray(int* arr, int size);
```

Следствия:

1. Функцията **не знае размера** – винаги подаваме `size` като отделен параметър.
2. `sizeof(arr)` вътре във функцията дава размера на **указател**, не на масива.
3. Функцията **може да промени** оригиналния масив. Ако не трябва – ползваме `const int*`.

```cpp
#include <iostream>

// const int* – „указател към константа“: можем да четем, но не и да пишем
void printArray(const int* arr, int size) {
    for (int i = 0; i < size; i++)
        std::cout << arr[i] << " ";   // arr[i] == *(arr + i)
    std::cout << std::endl;
}

// без const – функцията променя оригинала
void doubleAll(int* arr, int size) {
    for (int* p = arr; p != arr + size; p++)
        *p *= 2;
}

int sum(const int* begin, const int* end) {   // стил „интервал [begin, end)“
    int result = 0;
    while (begin != end) {
        result += *begin;
        begin++;
    }
    return result;
}

int main() {
    int arr[] = {1, 2, 3, 4};
    doubleAll(arr, 4);
    printArray(arr, 4);                     // 2 4 6 8
    std::cout << sum(arr, arr + 4) << std::endl;  // 20
    std::cout << sum(arr + 1, arr + 3) << std::endl; // 10 (само 4 и 6)

    int num = 5;
    printArray(&num, 1);   // една променлива = „масив“ от 1 елемент
    return 0;
}
```

> [!WARNING]
> ```cpp
> void f(int arr[5]) {
>     std::cout << sizeof(arr);   // 8, а НЕ 20!
> }
> ```
> Трикът `sizeof(arr) / sizeof(arr[0])` работи **само** в областта, където масивът е деклариран. Съвременните компилатори дори предупреждават за това (`-Wsizeof-array-argument`).

> [!TIP]
> Удобство на указателите: можем да подадем **част от масив**. `printArray(arr + 2, 3)` отпечатва елементите от индекс 2 до 4.

### Кратко за матриците

Двумерен масив `int m[2][3]` се разпада до **указател към масив от 3 int-а**: `int (*)[3]`. Затова при матрици броят на колоните е задължителен:

```cpp
void printMatrix(int matrix[][3], int rows);   // същото като: int (*matrix)[3]
// matrix[i][j] == *(*(matrix + i) + j)
```

---

## Символни низове в стил C

**Символен низ** (string) е последователност от символи. Последователност от 0 символа е **празен низ**. В C++ (без `std::string`) низът се представя като **масив от `char`, завършващ със символа `'\0'`**.

### Терминиращата нула `'\0'`

- Това е първият символ в ASCII таблицата, с код 0: `'\0' == char(0)`. **Не** е същото като символа `'0'` (код 48)!
- Заема място в масива – масивът трябва да е поне с 1 по-голям от броя „видими“ символи.
- Всички функции за низове (`std::cout <<`, `strlen`, `strcpy`, ...) спират, когато я срещнат – по нея „разбират“ къде свършва низът.

### Инициализация

```cpp
char word1[] = {'H', 'e', 'l', 'l', 'o', '\0'}; // низ "Hello", размер 6
char word2[] = "Hello";        // същото – литералът включва '\0' автоматично, размер 6
char word3[6] = "Hello";       // точно колкото трябва
char word4[100] = "Hello";     // останалите 94 елемента са '\0'
char word5[6] = {'H', 'e', 'l', 'l', 'o'}; // ОК: липсващият елемент става '\0'
char word6[5] = {'H', 'e', 'l', 'l', 'o'}; // масив от символи, но НЕ е низ – няма '\0'!
// char word7[5] = "Hello";    // ГРЕШКА при компилация: "Hello" е 6 символа с '\0'
```

> [!NOTE]
> **Литерал** (literal) е стойност, записана директно в сорс кода: `5`, `'a'`, `"Hello"`. Низовият литерал `"Hello"` е от тип `const char[6]`.

Ако поставим `'\0'` по средата, за функциите низът свършва там:

```cpp
char a[] = {'H', 'e', 'l', 'l', '\0', 'o', '\0'};
std::cout << a;   // Hell
```

### Как изглежда в паметта

```cpp
char str[]   = {'t', 'e', 's', 't', '\0'};
char str2[]  = "test";   // еквивалентно на str
char str3[7] = "test";
```

```text
            [0]   [1]   [2]   [3]   [4]   [5]   [6]
          +-----+-----+-----+-----+-----+
 str2:    | 't' | 'e' | 's' | 't' | \0  |                 sizeof = 5, strlen = 4
          +-----+-----+-----+-----+-----+
          +-----+-----+-----+-----+-----+-----+-----+
 str3:    | 't' | 'e' | 's' | 't' | \0  | \0  | \0  |     sizeof = 7, strlen = 4
          +-----+-----+-----+-----+-----+-----+-----+
 ASCII:     116   101   115   116    0
```

> [!NOTE]
> `sizeof(str)` е размерът на **масива** (капацитет), а `strlen(str)` е броят символи **до първата `'\0'`** (дължина на низа). Това са различни неща!

### Низове и указатели: `const char*`

Тъй като масивът от `char` се разпада до `char*`, всички функции за низове приемат указател. Ако функцията само чете низа – параметърът е `const char*`.

```cpp
#include <iostream>

int main() {
    char text[] = "Hello";     // масив – копие на литерала, можем да го променяме
    text[0] = 'J';             // OK -> "Jello"

    const char* lit = "World"; // указател към литерал – само за четене
    // lit[0] = 'w';           // ГРЕШКА при компилация (const)
    std::cout << lit << std::endl;    // World

    const char* p = text;
    std::cout << p << std::endl;      // Jello  – cout печата низа до '\0'
    std::cout << p + 2 << std::endl;  // llo    – „низът“ от позиция 2 нататък
    std::cout << *(p + 1) << std::endl; // e   – един символ
    return 0;
}
```

> [!WARNING]
> - Низовите литерали се пазят в памет **само за четене**. `char* p = "abc";` не е валидно в съвременния C++ (C++11+) – пишем `const char* p = "abc";`. Опит за промяна на литерал е недефинирано поведение.
> - `std::cout << ptr` за `char*` / `const char*` печата **низа**, а не адреса (за `int*` печата адрес). Ако искаме адреса: `std::cout << (const void*)ptr;`.
> - Ако масивът **няма** `'\0'`, `std::cout` продължава да печата „боклук“ от паметта, докато случайно не срещне нула.

---

## Четене на низове от конзолата

### `std::cin >>` – чете една „дума“

Пропуска водещите празни символи (интервал, табулация, нов ред) и чете до **следващия** празен символ. Добавя `'\0'` автоматично.

```cpp
#include <iostream>

int main() {
    char buffer[24];
    std::cin >> buffer;                     // вход: Hello, world!
    std::cout << buffer << std::endl;       // Hello,
    return 0;
}
```

> [!WARNING]
> `cin >>` **не проверява** размера на буфера. Ако думата е по-дълга от `buffer`, пише извън масива (buffer overflow). За четене на цели редове използваме `getline`.

### `std::cin.getline` – чете цял ред

```cpp
std::cin.getline(char* buffer, std::streamsize count, char delim = '\n');
```

- `buffer` – масивът, в който се записва;
- `count` – **размерът на буфера**: чете най-много `count - 1` символа и добавя `'\0'`;
- `delim` – до кой символ да чете (по подразбиране `'\n'`). Разделителят се **изважда** от потока, но не се записва в буфера.

```cpp
#include <iostream>

const int MAX_SIZE = 1024;

int main() {
    char line[MAX_SIZE];
    std::cin.getline(line, MAX_SIZE);   // вход: Hello, world!
    std::cout << line << std::endl;     // Hello, world!
    return 0;
}
```

> [!WARNING]
> Ако редът е по-дълъг от `count - 1` символа, `getline` записва първите `count - 1`, но поставя потока в **състояние на грешка** (failbit) – всички следващи четения „тихо“ не правят нищо, докато не извикаме `std::cin.clear()`.

### Смесване на `cin >>` и `cin.getline`

`cin >> x` спира **преди** символа за нов ред и го оставя в потока. Следващият `getline` веднага среща `'\n'` и прочита **празен ред**.

```cpp
#include <iostream>

const int MAX_SIZE = 1024;

int main() {
    int age;
    char name[MAX_SIZE];

    std::cin >> age;          // вход: 20⏎
    std::cin.ignore();        // изхвърля оставения '\n'
    std::cin.getline(name, MAX_SIZE);  // вход: Ivan Petrov⏎

    std::cout << age << " " << name << std::endl;  // 20 Ivan Petrov
    return 0;
}
```

Варианти за „почистване“:

| Код | Какво прави |
| --- | --- |
| `std::cin.ignore();` | изхвърля **един** символ |
| `std::cin.ignore(1000, '\n');` | изхвърля до 1000 символа или до (и включително) `'\n'` – по-надеждно, ако след числото има интервали |
| `std::cin >> std::ws;` | изхвърля **всички** празни символи до първия непразен (внимание: изяжда и водещите интервали на следващия ред) |

---

## ASCII таблица и работа със символи

`char` е **малко цяло число** (1 байт). Всеки символ има код в ASCII таблицата (American Standard Code for Information Interchange), и можем да правим аритметика със символи.

| Символи | Кодове | Бележка |
| --- | --- | --- |
| `'\0'` | 0 | терминираща нула |
| `'\n'`, `'\t'`, `' '` | 10, 9, 32 | нов ред, табулация, интервал |
| `'0'` … `'9'` | 48 … 57 | цифрите са последователни |
| `'A'` … `'Z'` | 65 … 90 | главните букви са последователни |
| `'a'` … `'z'` | 97 … 122 | малките букви са последователни |

Няма нужда да помним числата – използваме самите символни литерали:

```cpp
#include <iostream>

bool isDigit(char c) { return c >= '0' && c <= '9'; }
bool isLower(char c) { return c >= 'a' && c <= 'z'; }
bool isUpper(char c) { return c >= 'A' && c <= 'Z'; }
bool isLetter(char c) { return isLower(c) || isUpper(c); }

char toUpper(char c) { return isLower(c) ? c - 'a' + 'A' : c; } // 'a' - 'A' == 32
char toLower(char c) { return isUpper(c) ? c - 'A' + 'a' : c; }

int toDigit(char c) { return c - '0'; }    // '7' -> 7
char toChar(int d)  { return d + '0'; }    // 7 -> '7'

int main() {
    std::cout << (int)'A' << std::endl;     // 65
    std::cout << 'a' + 1 << std::endl;      // 98 (char + int -> int)
    std::cout << char('a' + 1) << std::endl; // b
    std::cout << toUpper('q') << toLower('Q') << std::endl; // Qq
    std::cout << toDigit('7') * 2 << std::endl; // 14
    std::cout << toChar(3) << std::endl;    // 3 (символът '3')
    return 0;
}
```

Примерна функция, която обработва **целия низ** чрез указател:

```cpp
void toUpperStr(char* str) {
    if (!str) return;
    while (*str) {               // *str != '\0'
        if (*str >= 'a' && *str <= 'z')
            *str = *str - 'a' + 'A';
        str++;                   // местим локалното копие на указателя
    }
}
```

> [!TIP]
> Стандартната библиотека `<cctype>` има готови `isdigit`, `isalpha`, `isspace`, `isupper`, `islower`, `toupper`, `tolower`. На семинара ги пишем сами, за да разберем механиката.

> [!WARNING]
> Чест бъг: бъркане на `'0'` (код 48) с `0` / `'\0'` (код 0). `if (str[i] == 0)` проверява за край на низа, а `if (str[i] == '0')` – за цифрата нула.

---

## Собствени реализации на функциите за низове

Пишем всяка функция в два стила: с индекс и с указател. И двата са коректни – идеята е да свикнем с `*p` и `p++`.

### `strlen` – дължина на низ (без `'\0'`)

```cpp
size_t myStrlen(const char* str) {
    if (!str) return 0;

    const char* p = str;
    while (*p)          // докато не срещнем '\0'
        p++;
    return p - str;     // разлика на указатели = брой символи
}
```

Вариант с индекс:

```cpp
size_t myStrlenIdx(const char* str) {
    if (!str) return 0;
    size_t len = 0;
    while (str[len] != '\0')
        len++;
    return len;
}
```

### `strcpy` – копиране на `src` в `dest`

```cpp
void myStrcpy(char* dest, const char* src) {
    if (!dest || !src) return;

    while (*src) {
        *dest = *src;
        dest++;
        src++;
    }
    *dest = '\0';       // не забравяме терминиращата нула!
}
```

> [!NOTE]
> Класическият „съкратен“ запис е `while ((*dest++ = *src++) != '\0');` – копира и `'\0'`, и спира след нея. Хубаво е да го разпознавате, но на изпит пишете по-четимия вариант.

### `strcat` – долепяне на `src` в края на `dest`

```cpp
void myStrcat(char* dest, const char* src) {
    if (!dest || !src) return;

    while (*dest)           // 1) отиваме до '\0' на dest
        dest++;
    myStrcpy(dest, src);    // 2) копираме src от там нататък
}
```

> [!WARNING]
> `strcpy` и `strcat` **не знаят** колко място има в `dest`. Отговорността е наша: `dest` трябва да побира резултата **+ 1** за `'\0'`.

### `strcmp` – лексикографско сравнение

Връща **отрицателно** число, ако `first < second`, **0** при равенство и **положително**, ако `first > second`.

```cpp
int myStrcmp(const char* first, const char* second) {
    // предполагаме, че и двата указателя са валидни
    while (*first && *first == *second) {
        first++;
        second++;
    }
    return *first - *second;   // разликата на първите различни символи
}
```

Как работи: сравняваме символ по символ, докато са равни и не сме стигнали края. Ако единият низ е префикс на другия, сравняваме `'\0'` (код 0) с истински символ, така че по-краткият е „по-малък“: `"abc" < "abcd"`.

> [!WARNING]
> Сравнението е по **ASCII кодове**: `"Zebra" < "apple"`, защото `'Z'` (90) < `'a'` (97). И **никога** не сравнявайте низове с `==` – `str1 == str2` сравнява **адресите**, не съдържанието.

### Пълен пример

```cpp
#include <iostream>

size_t myStrlen(const char* str) {
    if (!str) return 0;
    const char* p = str;
    while (*p) p++;
    return p - str;
}

void myStrcpy(char* dest, const char* src) {
    if (!dest || !src) return;
    while (*src) *dest++ = *src++;
    *dest = '\0';
}

void myStrcat(char* dest, const char* src) {
    if (!dest || !src) return;
    while (*dest) dest++;
    myStrcpy(dest, src);
}

int myStrcmp(const char* a, const char* b) {
    while (*a && *a == *b) { a++; b++; }
    return *a - *b;
}

int main() {
    char buffer[64];
    myStrcpy(buffer, "Hello");
    myStrcat(buffer, ", ");
    myStrcat(buffer, "world!");

    std::cout << buffer << std::endl;              // Hello, world!
    std::cout << myStrlen(buffer) << std::endl;    // 13
    std::cout << (myStrcmp("abc", "abd") < 0) << std::endl;  // 1
    std::cout << (myStrcmp("abc", "abc") == 0) << std::endl; // 1
    std::cout << (myStrcmp("abcd", "abc") > 0) << std::endl; // 1
    return 0;
}
```

---

## Функции от `<cstring>`

| Функция | Какво прави |
| --- | --- |
| `strlen(s)` | дължина без `'\0'` |
| `strcpy(dest, src)` | копира `src` в `dest` (**първо е целта!**) |
| `strncpy(dest, src, n)` | копира най-много `n` символа (внимание: може да не сложи `'\0'`) |
| `strcat(dest, src)` | долепя `src` в края на `dest` |
| `strncat(dest, src, n)` | долепя най-много `n` символа и винаги слага `'\0'` |
| `strcmp(a, b)` | `< 0`, `0`, `> 0` |
| `strncmp(a, b, n)` | сравнява само първите `n` символа |
| `strchr(s, c)` | указател към първото срещане на символа `c` или `nullptr` |
| `strstr(s, sub)` | указател към първото срещане на подниза `sub` или `nullptr` (ще го пишем сами в Семинар 10) |

```cpp
#include <iostream>
#include <cstring>

int main() {
    char str1[50] = "Hello";
    char str2[50] = "World";

    std::cout << strlen(str1) << std::endl;  // 5

    strcat(str1, " ");     // "Hello "
    strcat(str1, str2);    // "Hello World"
    std::cout << str1 << std::endl;

    std::cout << (strcmp(str1, str2) == 0 ? "equal" : "not equal") << std::endl; // not equal

    char str3[50];
    strcpy(str3, str2);    // копира str2 в str3 (dest, src)
    std::cout << str3 << std::endl;  // World

    const char* found = strchr(str1, 'W');
    if (found)
        std::cout << found << " at index " << found - str1 << std::endl; // World at index 6
    return 0;
}
```

> [!NOTE]
> Visual Studio маркира `strcpy`, `strcat` и др. като „unsafe“ и предлага `strcpy_s`. За упражненията можете да сложите `#define _CRT_SECURE_NO_WARNINGS` най-отгоре във файла (преди `#include`-ите).

### Чести грешки

- Липсваща терминираща нула след ръчно копиране/конструиране на низ.
- Препълване на буфера: забравено място за `'\0'` (`char s[5] = "Hello";`).
- „Прескочен“ `getline` след `cin >>` – забравен `cin.ignore()`.
- Неинициализиран масив от символи, подаден на `cout` или `strlen`.
- Сравнение на низове с `==` вместо със `strcmp`.
- Объркан ред на аргументите: `strcpy(src, dest)` вместо `strcpy(dest, src)`.

---

## Какво ще отпечата?

**1.**
```cpp
int a[3] = {4, 11, 13};
int* pt = &a[1];
pt += 1;
std::cout << *pt << std::endl;
```
<details><summary>Отговор</summary>

`13` – `pt` първо сочи към `a[1]`, след `+= 1` сочи към `a[2]`.
</details>

**2.**
```cpp
void f(int arr[5]) {
    std::cout << sizeof(arr) << std::endl;
}
int main() {
    int a[5];
    std::cout << sizeof(a) << std::endl;
    f(a);
}
```
<details><summary>Отговор</summary>

`20` и `8` (на 64-битова система). В `main` `a` е масив от 5 `int`-а; във `f` параметърът `arr` всъщност е `int*`.
</details>

**3.**
```cpp
int arr[3] = {4, 7, 9};
int* p = arr;
p++;
*p = 100;
std::cout << arr[0] << " " << arr[1] << " " << arr[2] << std::endl;
```
<details><summary>Отговор</summary>

`4 100 9` – променяме оригиналния масив през указателя.
</details>

**4.**
```cpp
int arr[] = {10, 20, 30, 40};
int* q = arr;
int* p = arr + 3;
std::cout << p - q << " " << *(q + 2) << " " << q[3] - *p << std::endl;
```
<details><summary>Отговор</summary>

`3 30 0` – разликата е в **елементи**; `q[3]` и `*p` са един и същ елемент.
</details>

**5.**
```cpp
char s[] = "Hello";
std::cout << sizeof(s) << " " << strlen(s) << std::endl;
```
<details><summary>Отговор</summary>

`6 5` – `sizeof` брои и `'\0'`, `strlen` – не.
</details>

**6.**
```cpp
char s[10] = "abc";
s[1] = '\0';
std::cout << s << " " << strlen(s) << " " << sizeof(s) << std::endl;
```
<details><summary>Отговор</summary>

`a 1 10` – низът вече свършва след `'a'`; размерът на масива не се променя.
</details>

**7.**
```cpp
const char* p = "programming";
std::cout << p + 3 << std::endl;
std::cout << *(p + 3) << std::endl;
std::cout << p[0] << std::endl;
```
<details><summary>Отговор</summary>

```text
gramming
g
p
```
`p + 3` е `const char*` – `cout` печата низа от там нататък; `*(p + 3)` е един `char`.
</details>

**8.**
```cpp
std::cout << 'a' + 1 << " " << char('a' + 1) << " " << '7' - '0' << std::endl;
```
<details><summary>Отговор</summary>

`98 b 7` – `char + int` дава `int`; с `char(...)` го връщаме в символ.
</details>

**9.** Въвеждаме `42⏎hello⏎`. Какво ще отпечата?
```cpp
int x;
char buf[20];
std::cin >> x;
std::cin.getline(buf, 20);
std::cout << "[" << buf << "]" << std::endl;
```
<details><summary>Отговор</summary>

`[]` – `getline` прочита остатъка от първия ред (само `'\n'`) и връща празен низ. Нужен е `std::cin.ignore()` преди `getline`.
</details>

**10.**
```cpp
char s[] = "abc";
char* p = s;
while (*p) ++p;
std::cout << p - s << std::endl;
```
<details><summary>Отговор</summary>

`3` – това е `strlen`, реализиран с указатели.
</details>

**11.**
```cpp
std::cout << (strcmp("Zebra", "apple") < 0) << std::endl;
```
<details><summary>Отговор</summary>

`1` – сравнението е по ASCII: `'Z'` (90) < `'a'` (97).
</details>

**12.** Компилира ли се?
```cpp
char str[] = "cat";
const char* p = str;
p[0] = 'b';
```
<details><summary>Отговор</summary>

**Не.** `p` е указател към `const char` – през него не можем да променяме символите (макар самият масив `str` да не е константен). `str[0] = 'b';` би било валидно.
</details>

---

## Ресурси

- [learncpp – Pointer arithmetic and subscripting](https://www.learncpp.com/cpp-tutorial/pointer-arithmetic-and-subscripting/)
- [learncpp – C-style array decay](https://www.learncpp.com/cpp-tutorial/c-style-array-decay/)
- [learncpp – C-style strings](https://www.learncpp.com/cpp-tutorial/c-style-strings/)
- [cppreference – Null-terminated byte strings (`<cstring>`)](https://en.cppreference.com/w/cpp/string/byte)
- [cppreference – `std::basic_istream::getline`](https://en.cppreference.com/w/cpp/io/basic_istream/getline)
- [cppreference – ASCII таблица](https://en.cppreference.com/w/cpp/language/ascii)
- [cplusplus.com – `<cstring>`](https://cplusplus.com/reference/cstring/)
