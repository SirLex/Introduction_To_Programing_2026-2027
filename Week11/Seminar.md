# Семинар 11: Динамична памет. Заделяне и освобождаване на памет (част 1)

## 1. Паметта на една програма

По време на изпълнение всяка C++ програма използва оперативна памет (RAM), разделена условно на няколко области:

![Memory](images/Memory.png)

- **Program Code** – машинният код на програмата.
- **Global (Static)** – глобални и `static` променливи; живеят през цялото изпълнение.
- **Stack** – локални променливи, параметри на функции (включително самите указатели).
- **Heap** – динамична (свободна) памет, която заделяме и освобождаваме ръчно.

Днес се интересуваме от последните две.

### Стекова памет (Stack)

- Има **ограничен, предварително определен размер** – обикновено около 1 MB под Windows и около 8 MB под Linux/macOS.
- Размерът на всяка локална променлива (и на всеки масив) трябва да е **известен по време на компилация** (compile time). Самото заделяне става при влизане във функцията/блока.
- Паметта се **освобождава автоматично** при излизане от scope-а, в който е дефинирана.
- Заделянето е много бързо (просто се „мести“ върхът на стека).

```cpp
void f() {
    int value = 5;     // в stack-а
    int arr[100];      // 100 int-а в stack-а – размерът е константа
}                      // тук value и arr изчезват автоматично
```

> [!WARNING]
> `int arr[n];` при `n`, въведено от потребителя, **не е стандартен C++** (variable-length array). GCC/Clang го позволяват като разширение, но MSVC – не. Освен това голям такъв масив лесно препълва стека (stack overflow). Когато размерът е известен едва по време на изпълнение – използваме heap.

Пример за препълване на стека (от практикума): масив от 100 000 `int`-а е ~400 KB, а при 1 000 000 – ~4 MB, което вече не се побира в стека под Windows:

```cpp
void tooBig() {
    int arr[1000000]; // вероятно stack overflow (особено под Windows)
}
```

### Динамична памет (Heap)

- Паметта се заделя **по време на изпълнение** (runtime) – размерът може да идва от входа.
- Много по-голяма от стека (ограничена основно от RAM-а на машината).
- **Няма автоматично освобождаване** – данните живеят, докато изрично не ги освободим (или до края на програмата).
- Заделянето е **по-бавна** операция от заделянето в стека.

Heap паметта се използва, когато:
- размерът на данните не е известен предварително;
- данните са твърде големи за стека;
- данните трябва да живеят по-дълго от scope-а, в който са създадени (напр. масив, създаден във функция и върнат навън).

```cpp
int value = 5;          // value е в stack-а
int* p = &value;        // указателят p е в stack-а, сочи към stack памет
int* hValue = new int;  // указателят hValue е в stack-а,
                        // а самият int е в heap-а
*hValue = 5;            // чрез дерефериране записваме в heap паметта
delete hValue;
```

```
STACK                    HEAP
+--------+               +---+
| hValue | ------------> | 5 |
+--------+               +---+
```

> [!NOTE]
> Heap обектите **нямат име** – достъпваме ги само чрез указател. Ако загубим указателя, губим и паметта.

---

## 2. Оператори `new` и `delete` за единичен обект

`new T` заделя памет за един обект от тип `T` в heap-а и **връща указател** към нея.

```cpp
#include <iostream>

int main() {
    int* a = new int;      // неинициализирана стойност (боклук)
    int* b = new int(5);   // инициализирана с 5
    int* c = new int{};    // инициализирана с 0

    *a = 123;
    std::cout << *a << ' ' << *b << ' ' << *c << '\n'; // 123 5 0

    delete a;
    delete b;
    delete c;
    return 0;
}
```

`delete p` освобождава паметта, към която сочи `p`. Това означава, че:
- паметта се отбелязва като свободна и може да бъде използвана отново за други данни;
- стойностите, които са били там, вече не са надеждни;
- **самият указател `p` не се променя** – той продължава да пази стария адрес!

> [!TIP]
> Добра практика е след `delete` да зададем `p = nullptr;`. Така по-късна проверка `if (p != nullptr)` ще е коректна, а `delete nullptr` е безопасна операция (не прави нищо).

```cpp
int* p = new int(5);
delete p;
p = nullptr;
delete p; // ОК – delete на nullptr не прави нищо
```

---

## 3. Динамични масиви: `new[]` и `delete[]`

```cpp
int* arr = new int[n];    // n последователни int-а в heap-а
```

- `n` **не е задължително да е константа** – може да е въведено от потребителя.
- `arr` сочи към първия елемент; работим с него точно като с обикновен масив: `arr[i]`, `*(arr + i)`.
- `new int[n]` – елементите са неинициализирани; `new int[n]{}` – всички са 0.
- Освобождаваме с **`delete[] arr;`** (със скоби!).

### Масив с размер от входа

```cpp
#include <iostream>

int main() {
    int n;
    std::cin >> n;

    int* arr = new int[n];

    for (int i = 0; i < n; i++) {
        std::cin >> arr[i];
    }

    for (int i = n - 1; i >= 0; i--) {
        std::cout << arr[i] << ' ';
    }
    std::cout << '\n';

    delete[] arr;
    arr = nullptr;
    return 0;
}
```

Какво става в паметта при функция с локални и динамични данни:

```cpp
void f() {
    int x = 40;                 // stack
    char ch[2] = {'a', 'b'};    // stack
    int* ptr = new int[3];      // ptr – в stack-а; 3-те int-а – в heap-а
}
```

![Memory-Leak-example](images/exampleMemoryLeak.png)

*(Схематично: вляво е stack-ът, вдясно – заделеният в heap-а масив; адресите са примерни.)*

След края на `f()` stack паметта (`x`, `ch`, `ptr`) се изчиства автоматично, но **масивът в heap-а остава заделен** – а указателят към него вече го няма. Това е **memory leak**. Правилно:

```cpp
void f() {
    int x = 40;
    char ch[2] = {'a', 'b'};
    int* ptr = new int[3];
    // ... работа с ptr ...
    delete[] ptr; // освобождаваме heap паметта
}
```

### Динамичен символен низ

Низовете в стил C също могат да бъдат динамични – не забравяйте място за `'\0'`:

```cpp
#include <iostream>
#include <cstring>

int main() {
    const char* word = "hello";
    char* copy = new char[std::strlen(word) + 1]; // +1 за '\0'
    std::strcpy(copy, word);

    std::cout << copy << '\n';

    delete[] copy;
    return 0;
}
```

> [!WARNING]
> **Задължително правило:**
> - за всяко `new` → точно едно `delete`;
> - за всяко `new[]` → точно едно `delete[]`.
>
> Смесването (`delete` за масив или `delete[]` за единичен обект) е **undefined behavior**.

### Какво ако няма памет?

Ако `new` не успее да задели памет, той хвърля изключение (`std::bad_alloc`) и програмата се прекратява (ако то не бъде обработено). Има и вариант, който вместо това връща `nullptr`:

```cpp
#include <iostream>
#include <new>

int main() {
    int* arr = new (std::nothrow) int[10];
    if (arr == nullptr) {
        std::cout << "Unsuccessful allocation.\n";
        return 1;
    }
    delete[] arr;
    return 0;
}
```

---

## 4. Връщане на динамичен масив от функция. Собственост

Локален масив **не може** да бъде върнат от функция – той живее в stack-а и изчезва при `return`:

```cpp
int* bad() {
    int arr[10];
    return arr; // грешка: връщаме адрес на stack памет, която ще бъде освободена
}

int* alsoBad() {
    int x = 10;
    return &x;  // грешка: същото – dangling pointer
}
```

Правилният подход – заделяме масива в heap-а:

```cpp
#include <iostream>

// Връща нов масив с елементите 1, 2, ..., n.
// Извикващият е отговорен да освободи паметта с delete[].
int* createRange(int n) {
    int* arr = new int[n];
    for (int i = 0; i < n; i++) {
        arr[i] = i + 1;
    }
    return arr;
}

int main() {
    int n;
    std::cin >> n;

    int* nums = createRange(n);
    for (int i = 0; i < n; i++) {
        std::cout << nums[i] << ' ';
    }
    std::cout << '\n';

    delete[] nums; // main е собственик на паметта → main я освобождава
    return 0;
}
```

Когато функцията сама определя размера на резултата, тя го връща през **изходен параметър** (по референция):

```cpp
// Връща нов масив само с четните числа от arr; размерът му се записва в resultSize.
int* evens(const int* arr, int size, int& resultSize) {
    resultSize = 0;
    for (int i = 0; i < size; i++) {        // 1-во минаване: броим
        if (arr[i] % 2 == 0) resultSize++;
    }

    int* result = new int[resultSize];       // заделяме ТОЧНО колкото трябва
    int idx = 0;
    for (int i = 0; i < size; i++) {        // 2-ро минаване: копираме
        if (arr[i] % 2 == 0) result[idx++] = arr[i];
    }
    return result;
}
```

> [!NOTE]
> **Кой е собственик (owner)?** Собственик на динамичната памет е кодът, който отговаря за нейното освобождаване. Конвенция, която ще следваме:
> - Функция, която **връща** указател към нова памет, **прехвърля собствеността** на извикващия – той трябва да извика `delete[]`. Пишете това в коментар над функцията!
> - Функция, която **получава** масив като параметър (напр. `const int* arr`), само го ползва и **не** го освобождава.
> - Всеки блок памет трябва да има **точно един** собственик.

---

## 5. Чести грешки

### Memory leak (теч на памет)

Memory leak възниква, когато динамично заделена памет **не бъде освободена**, а програмата **загуби достъп** до нея. В дълго работещи програми това води до постепенно изчерпване на паметта.

```cpp
void leak1() {
    int* p = new int(5);
}                           // p изчезва, int-ът в heap-а остава

void leak2() {
    int* p = new int(5);
    p = new int(10);        // старият адрес е загубен завинаги
    delete p;               // освобождава само второто
}

void leak3() {
    while (true) {
        int* p = new int[1000]; // всяка итерация "яде" още памет
    }
}
```

> [!TIP]
> Преди да пренасочите указател, който е собственик на памет, първо освободете старата памет.

### Dangling pointer и use-after-free

**Dangling pointer** („висящ“ указател) е указател, който сочи към памет, която вече **не е валидна** – освободена с `delete` или локална за функция, която е приключила. Достъпът до нея е **undefined behavior**: програмата може да изглежда, че работи, да отпечата боклук или да се срине.

```cpp
int* ptr = new int(5);
delete ptr;
std::cout << *ptr; // грешка: use-after-free – undefined behavior
```

Особено коварно е, когато два указателя сочат към една и съща памет:

```cpp
int* a = new int[5];
int* b = a;      // b НЕ е копие на масива, а само на адреса!
delete[] a;
a = nullptr;
b[0] = 1;        // грешка: b е dangling – nullptr-ът на a не помага на b
```

### Double delete (двойно освобождаване)

```cpp
int* p = new int(5);
delete p;
delete p;   // грешка: undefined behavior (често crash)
```

Решение: `p = nullptr;` веднага след `delete`, тогава второто `delete` е безопасно.

### Обобщение

| Грешка | Пример | Последица |
|--------|--------|-----------|
| Забравен `delete` | `new` без `delete` | memory leak |
| Загубен указател | `p = new int; p = new int;` | memory leak |
| Грешен вид `delete` | `int* a = new int[5]; delete a;` | undefined behavior |
| Use-after-free | `delete p; *p = 1;` | undefined behavior |
| Double delete | `delete p; delete p;` | undefined behavior |
| Връщане на адрес от stack-а | `return &local;` | dangling pointer |
| `delete` на stack памет | `int x; delete &x;` | undefined behavior |

---

## 6. Преоразмеряване на масив (resize)

Веднъж заделен, динамичният масив **не може да промени размера си**. Ако ни трябва по-голям масив:
1. заделяме нов масив с новия размер;
2. копираме старите елементи;
3. освобождаваме стария масив;
4. пренасочваме указателя към новия.

```cpp
#include <iostream>

// Връща нов масив с размер newSize, съдържащ първите min(oldSize, newSize)
// елемента на arr. Освобождава arr! Извикващият е собственик на резултата.
int* resize(int* arr, int oldSize, int newSize) {
    int* result = new int[newSize];
    int toCopy = oldSize < newSize ? oldSize : newSize;
    for (int i = 0; i < toCopy; i++) {
        result[i] = arr[i];
    }
    delete[] arr;
    return result;
}

int main() {
    // Четем числа до въвеждане на 0, без да знаем колко са предварително.
    int capacity = 2;
    int size = 0;
    int* nums = new int[capacity];

    int x;
    while (std::cin >> x && x != 0) {
        if (size == capacity) {
            nums = resize(nums, capacity, capacity * 2); // удвояваме
            capacity *= 2;
        }
        nums[size++] = x;
    }

    for (int i = 0; i < size; i++) {
        std::cout << nums[i] << ' ';
    }
    std::cout << '\n';

    delete[] nums;
    return 0;
}
```

> [!TIP]
> Защо удвояваме, а не увеличаваме с 1? Всяко преоразмеряване копира всички елементи. При увеличаване с 1 за `n` числа правим ~n²/2 копирания, а при удвояване – общо под 2n. Така работи и `std::vector`, който ще срещнете по-късно.

> [!WARNING]
> Забележете `nums = resize(nums, ...)`. Ако забравим присвояването, `nums` ще сочи към вече освободения стар масив (dangling pointer), а новият ще изтече.

---

## 7. Инструменти за откриване на грешки с паметта

Течовете и use-after-free често не се проявяват веднага. За щастие има инструменти, които ги хващат.

### AddressSanitizer (ASan)

Инструмент към компилатора, който добавя (инструментира) проверки за работата с паметта. Програмата става около 2 пъти по-бавна, затова се ползва при разработка.

Команден ред (Linux, WSL, macOS):

```bash
g++ -std=c++17 -g -fsanitize=address main.cpp -o main
./main
```

При грешка програмата спира и отпечатва доклад – напр. `heap-use-after-free`, `attempting double-free`, `alloc-dealloc-mismatch` (`new[]` + `delete`), както и реда в кода.

- **CLion под Linux/macOS** – в `CMakeLists.txt`: `set(CMAKE_CXX_FLAGS "-fsanitize=address")`.
- **CLion под Windows** – [Google sanitizers в CLion](https://www.jetbrains.com/help/clion/google-sanitizers.html#clang-cl-configure).
- **Visual Studio** – [AddressSanitizer в MSVC](https://learn.microsoft.com/en-us/cpp/sanitizers/asan?view=msvc-170#ide-msbuild).

**LeakSanitizer (LSan)** засича memory leaks. Под Linux е вграден в ASan (`-fsanitize=address`); може да се ползва и самостоятелно с `-fsanitize=leak`. Под Windows не се поддържа (ползвайте WSL). Под macOS с Apple Clang се пуска с `ASAN_OPTIONS=detect_leaks=1 ./main` (поддръжката зависи от версията), а алтернатива е вграденият инструмент `leaks --atExit -- ./main`.

**Valgrind** (само Linux/WSL): `valgrind --leak-check=full ./main` – хваща течове, use-after-free и използване на неинициализирани стойности, без прекомпилиране. Не се комбинира с ASan.

### Visual Studio: CRT debug heap

В **Debug** режим Visual Studio може сам да докладва течове при приключване на програмата:

```cpp
#include <crtdbg.h>   // само за MSVC

int main() {
    _CrtSetDbgFlag(_CRTDBG_ALLOC_MEM_DF | _CRTDBG_LEAK_CHECK_DF);

    char* buffer = new char[500];
    // забравено delete[] buffer;
    return 0;
}
```

Стартирайте в **Debug** и отворете прозореца **Output** (до **Error List**). При теч се появява `Detected memory leaks!` с размера на неосвободения блок:

![Memory Leak Detected](images/MemoryLeakDetect2.png)

След като добавим липсващото `delete[]`, съобщението изчезва:

![No Memory Leak](images/NoMemoryLeak2.png)

*(На снимките е по-голям пример с четене от файл, но идеята е същата – неосвободен буфер от 500 байта.)*

### Visual Studio: Diagnostic Tools

Втори начин: пуснете кода, който подозирате, в безкраен цикъл в **Debug** режим и наблюдавайте графиката **Process Memory (MB)** в панела **Diagnostic Tools** (ако не се вижда: **Debug → Windows → Show Diagnostic Tools**).

При теч паметта постоянно расте:

![Memory Leak Detected](images/MemoryLeakDetect.png)

След поправката остава стабилна:

![No Memory Leak](images/NomemoryLeak.png)

---

## Какво ще отпечата?

**1.** Къде се намират `p` и `*p`?

```cpp
void f() {
    int* p = new int(7);
    delete p;
}
```

<details><summary>Отговор</summary>

Указателят `p` е локална променлива → в **stack-а**. Числото `7` (т.е. `*p`) е в **heap-а**.
</details>

**2.** Какво ще отпечата?

```cpp
int* a = new int(3);
int* b = a;
*b += 4;
std::cout << *a << '\n';
delete a;
```

<details><summary>Отговор</summary>

`7` – `a` и `b` сочат към един и същ int в heap-а. Освобождаваме го **веднъж** (`delete a;`), `delete b;` би било double delete.
</details>

**3.** Има ли проблем?

```cpp
int* arr = new int[10];
// ...
delete arr;
```

<details><summary>Отговор</summary>

Да – масив, заделен с `new[]`, трябва да се освободи с `delete[] arr;`. Иначе е undefined behavior.
</details>

**4.** Колко байта изтичат (при `sizeof(int) == 4`)?

```cpp
int* p = new int[5];
p = new int[3];
delete[] p;
```

<details><summary>Отговор</summary>

`20` байта – първият масив от 5 int-а е загубен, освободен е само вторият.
</details>

**5.** Какво ще отпечата?

```cpp
int* p = new int[4]{1, 2, 3, 4};
int* q = p + 2;
std::cout << q[1] << ' ' << *(p + 1) << '\n';
delete[] p;
```

<details><summary>Отговор</summary>

`4 2`. Освобождаваме чрез `p` (адреса, върнат от `new[]`), а **не** чрез `q` – `delete[] q` би било грешка.
</details>

**6.** Какво не е наред?

```cpp
int* makeArray() {
    int arr[3] = {1, 2, 3};
    return arr;
}
```

<details><summary>Отговор</summary>

Връща адрес на локален (stack) масив, който изчезва при излизане от функцията → dangling pointer. Трябва `int* arr = new int[3]{1, 2, 3};` и извикващият да направи `delete[]`.
</details>

**7.** Какво ще стане?

```cpp
int* p = new int(1);
delete p;
p = nullptr;
delete p;
if (p) std::cout << "alive\n";
else   std::cout << "null\n";
```

<details><summary>Отговор</summary>

Отпечатва `null`. Второто `delete` е на `nullptr` – безопасно, не прави нищо.
</details>

**8.** Какво ще отпечата и какво не е наред?

```cpp
int* nums = new int[2]{10, 20};
int* bigger = new int[4];
for (int i = 0; i < 2; i++) bigger[i] = nums[i];
bigger[2] = 30;
std::cout << bigger[0] + bigger[2] << '\n';
delete[] bigger;
```

<details><summary>Отговор</summary>

Отпечатва `40`. Липсва `delete[] nums;` → memory leak (8 байта при 4-байтов int). Също `bigger[3]` е неинициализиран – не трябва да се чете.
</details>

---

## Ресурси

- [learncpp – Dynamic memory allocation with new and delete](https://www.learncpp.com/cpp-tutorial/dynamic-memory-allocation-with-new-and-delete/)
- [learncpp – Dynamically allocating arrays](https://www.learncpp.com/cpp-tutorial/dynamically-allocating-arrays/)
- [learncpp – The stack and the heap](https://www.learncpp.com/cpp-tutorial/the-stack-and-the-heap/)
- [cppreference – new expression](https://en.cppreference.com/w/cpp/language/new)
- [cppreference – delete expression](https://en.cppreference.com/w/cpp/language/delete)
- [Clang – AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html)
- [Microsoft – AddressSanitizer в Visual Studio](https://learn.microsoft.com/en-us/cpp/sanitizers/asan?view=msvc-170)
- [Microsoft – Find memory leaks with the CRT library](https://learn.microsoft.com/en-us/cpp/c-runtime-library/find-memory-leaks-using-the-crt-library)
- [JetBrains – Valgrind в CLion](https://www.jetbrains.com/help/clion/memory-profiling-with-valgrind.html)
