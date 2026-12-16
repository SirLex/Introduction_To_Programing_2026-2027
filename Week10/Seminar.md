# Семинар 10: Работа с текст (без `std::string`)

## 1. Помощни функции за символи

Типът `char` е **цяло число** (обикновено 1 байт), а символът е просто неговият ASCII код. Затова можем да сравняваме и смятаме със символи:

| Символи | ASCII кодове |
| ------- | ------------ |
| `'0'` – `'9'` | 48 – 57 |
| `'A'` – `'Z'` | 65 – 90 |
| `'a'` – `'z'` | 97 – 122 |
| `' '` (интервал) | 32 |
| `'\0'` | 0 |

Няколко ключови наблюдения:

- `c - '0'` дава **стойността на цифрата** (`'7' - '0' == 7`).
- `c - 'a'` дава **поредния номер на буквата** в азбуката (`'c' - 'a' == 2`) – удобно за индекс в масив от 26 елемента.
- Разликата между малка и главна буква е постоянна: `'a' - 'A' == 32`.

```cpp
#include <iostream>

bool isLower(char c) { return c >= 'a' && c <= 'z'; }
bool isUpper(char c) { return c >= 'A' && c <= 'Z'; }
bool isLetter(char c) { return isLower(c) || isUpper(c); }
bool isDigit(char c) { return c >= '0' && c <= '9'; }
bool isSpace(char c) { return c == ' ' || c == '\t' || c == '\n' || c == '\r'; }

char toLower(char c) { return isUpper(c) ? c - 'A' + 'a' : c; }
char toUpper(char c) { return isLower(c) ? c - 'a' + 'A' : c; }

int main() {
    std::cout << toUpper('q') << toLower('Q') << std::endl; // Qq
    std::cout << '7' - '0' << std::endl;                    // 7
    std::cout << isLetter('_') << isDigit('5') << std::endl; // 01
}
```

> [!TIP]
> Стандартната библиотека `<cctype>` има готови `std::isalpha`, `std::isdigit`, `std::isspace`, `std::tolower`, `std::toupper`. На изпита често се изисква да **не** се ползват библиотечни функции за низове, затова е добре да умеете да ги напишете сами – те са по един ред.

> [!WARNING]
> `toUpper(c)` **връща** нов символ – не променя `c`. Ако искате да промените низа: `str[i] = toUpper(str[i]);`.

### Обхождане на низ

Не е нужно да знаем дължината предварително – въртим, докато не стигнем `'\0'`:

```cpp
#include <iostream>

void toUpperStr(char* str) {
    if (!str) {
        return;
    }
    for (int i = 0; str[i] != '\0'; i++) {
        if (str[i] >= 'a' && str[i] <= 'z') {
            str[i] = str[i] - 'a' + 'A';
        }
    }
}

int main() {
    char text[] = "Hello, World!";
    toUpperStr(text);
    std::cout << text << std::endl; // HELLO, WORLD!
}
```

> [!WARNING]
> Не пишете `for (int i = 0; i < strlen(str); i++)` – така `strlen` се извиква на **всяка** итерация и алгоритъмът става квадратичен. Или запазете дължината в променлива, или проверявайте `str[i] != '\0'`.

---

## 2. Думи в текст

**Дума** (word) обикновено се дефинира като максимална последователност от символи, които **не са разделители** (интервал, табулация, ...), ограничена от разделители или от началото/края на низа. Във всяка задача прочетете внимателно какво е „разделител“ – понякога са само интервали, понякога и препинателни знаци.

Ключовото наблюдение: **дума започва** на позиция `i`, ако `str[i]` не е разделител и (`i == 0` или `str[i - 1]` е разделител).

### 2.1. Броене на думи – флаг `inWord`

```cpp
#include <iostream>

bool isSeparator(char c) {
    return c == ' ' || c == '\t' || c == '\n' || c == '.' || c == ',' || c == '?' || c == '!';
}

int countWords(const char* str) {
    if (!str) {
        return 0;
    }

    int count = 0;
    bool inWord = false;

    for (int i = 0; str[i] != '\0'; i++) {
        if (isSeparator(str[i])) {
            inWord = false;
        } else if (!inWord) { // начало на нова дума
            inWord = true;
            count++;
        }
    }

    return count;
}

int main() {
    std::cout << countWords("Me? Why always me?") << std::endl;   // 4
    std::cout << countWords("   many    spaces   ") << std::endl; // 2
    std::cout << countWords("") << std::endl;                     // 0
}
```

### 2.2. Обработка на всяка дума – начало и дължина

Често не ни стига само броят – трябва да направим нещо с всяка дума (да я отпечатаме, да намерим най-дългата, да я сравним...). Тогава пазим **началото** и **дължината** на текущата дума.

```cpp
#include <iostream>

bool isWhitespace(char c) {
    return c == ' ' || c == '\t' || c == '\n' || c == '\r';
}

void processWord(const char* str, int start, int length) {
    std::cout << "word at " << start << ", length " << length << ": ";
    for (int i = start; i < start + length; i++) {
        std::cout << str[i];
    }
    std::cout << std::endl;
}

void processAllWords(const char* str) {
    if (!str) {
        return;
    }

    int start = -1; // -1 означава "в момента не сме в дума"
    int i = 0;

    for (; str[i] != '\0'; i++) {
        if (isWhitespace(str[i])) {
            if (start != -1) {
                processWord(str, start, i - start); // думата току-що свърши
                start = -1;
            }
        } else if (start == -1) {
            start = i; // думата току-що започна
        }
    }

    if (start != -1) { // последната дума завършва с '\0', а не с интервал!
        processWord(str, start, i - start);
    }
}

int main() {
    processAllWords(" use  \t some silly string");
}
```

Изход:

```text
word at 1, length 3: use
word at 8, length 4: some
word at 13, length 5: silly
word at 19, length 6: string
```

> [!WARNING]
> Най-честата грешка: **последната дума** не се обработва, защото след нея няма интервал, а директно `'\0'`. Или я обработете след цикъла (както по-горе), или въртете цикъла и за `'\0'` (вижте `split` по-долу).

### 2.3. Разделяне на думи в двумерен масив

Без динамична памет можем да запишем думите в матрица от символи `char words[MAX_WORDS][MAX_WORD_LEN]` – всеки ред е отделен низ.

```cpp
#include <iostream>

const int MAX_WORDS = 100;
const int MAX_WORD_LEN = 64;

bool isSeparator(char c) {
    return c == ' ' || c == '\t' || c == '.' || c == ',' || c == '?' || c == '!';
}

// Записва думите от str в words и връща броя им.
int split(const char* str, char words[MAX_WORDS][MAX_WORD_LEN]) {
    if (!str) {
        return 0;
    }

    int count = 0;
    int len = 0; // дължина на текущата дума

    for (int i = 0; ; i++) {
        if (str[i] == '\0' || isSeparator(str[i])) {
            if (len > 0) {
                words[count][len] = '\0'; // затваряме думата
                count++;
                len = 0;
            }
            if (str[i] == '\0' || count == MAX_WORDS) {
                break;
            }
        } else if (len < MAX_WORD_LEN - 1) { // оставяме място за '\0'
            words[count][len++] = str[i];
        }
    }

    return count;
}

int main() {
    char words[MAX_WORDS][MAX_WORD_LEN];
    int count = split("I am the best of the  ?   best....", words);

    for (int i = 0; i < count; i++) {
        std::cout << i << ": " << words[i] << std::endl;
    }
}
```

> [!NOTE]
> Разделянето на думи с **динамична памет** (`char**`, всяка дума с точно толкова памет, колкото ѝ трябва) ще направим в седмиците за динамична памет. Идеята е същата: първо преброяваме думите, после ги копираме една по една.

---

## 3. Обръщане и палиндроми

### 3.1. Обръщане на низ (на място)

Разменяме първия с последния, втория с предпоследния и т.н. – до средата.

```cpp
#include <iostream>

void swapChars(char& a, char& b) {
    char temp = a;
    a = b;
    b = temp;
}

// Обръща символите в интервала [from, to]
void reverseRange(char* str, int from, int to) {
    while (from < to) {
        swapChars(str[from], str[to]);
        from++;
        to--;
    }
}

int myStrLen(const char* str) {
    int len = 0;
    while (str[len] != '\0') {
        len++;
    }
    return len;
}

int main() {
    char text[] = "Hello";
    reverseRange(text, 0, myStrLen(text) - 1);
    std::cout << text << std::endl; // olleH
}
```

### 3.2. Обръщане на думите в изречение

Трик в две стъпки, без допълнителен буфер:

1. Обръщаме **целия** низ: `"I love C++"` → `"++C evol I"`.
2. Обръщаме **всяка дума** поотделно: `"++C evol I"` → `"C++ love I"`.

```cpp
#include <iostream>

void reverseRange(char* str, int from, int to) {
    while (from < to) {
        char temp = str[from];
        str[from++] = str[to];
        str[to--] = temp;
    }
}

void reverseWords(char* str) {
    if (!str) {
        return;
    }

    int len = 0;
    while (str[len] != '\0') {
        len++;
    }

    reverseRange(str, 0, len - 1); // стъпка 1

    int start = -1;
    for (int i = 0; i <= len; i++) { // i == len е '\0' – затваря последната дума
        if (str[i] == ' ' || str[i] == '\0') {
            if (start != -1) {
                reverseRange(str, start, i - 1); // стъпка 2
                start = -1;
            }
        } else if (start == -1) {
            start = i;
        }
    }
}

int main() {
    char text[] = "I love  C++";
    reverseWords(text);
    std::cout << text << std::endl; // C++  love I
}
```

### 3.3. Палиндром

**Палиндром** (palindrome) е низ, който се чете еднакво отляво надясно и отдясно наляво. Проверяваме с **два индекса** (two pointers) – единият тръгва от началото, другият от края.

```cpp
#include <iostream>

bool isLetter(char c) { return (c >= 'a' && c <= 'z') || (c >= 'A' && c <= 'Z'); }
char toLower(char c) { return (c >= 'A' && c <= 'Z') ? c - 'A' + 'a' : c; }

// Пренебрегва регистъра и всички символи, които не са букви.
bool isPalindrome(const char* str) {
    if (!str) {
        return false;
    }

    int left = 0;
    int right = 0;
    while (str[right] != '\0') {
        right++;
    }
    right--;

    while (left < right) {
        if (!isLetter(str[left])) {
            left++;
        } else if (!isLetter(str[right])) {
            right--;
        } else {
            if (toLower(str[left]) != toLower(str[right])) {
                return false;
            }
            left++;
            right--;
        }
    }
    return true;
}

int main() {
    std::cout << std::boolalpha;
    std::cout << isPalindrome("racecar") << std::endl;                        // true
    std::cout << isPalindrome("A man, a plan, a canal: Panama") << std::endl; // true
    std::cout << isPalindrome("hello") << std::endl;                          // false
}
```

---

## 4. Търсене и замяна на подниз

### 4.1. Собствен `strstr`

Идеята е като търсене на подмасив в масив: за всяка начална позиция `i` в текста проверяваме дали шаблонът (pattern) съвпада символ по символ.

```cpp
#include <iostream>

// Дали pattern започва на позиция pos в text?
bool isPrefixAt(const char* text, int pos, const char* pattern) {
    for (int j = 0; pattern[j] != '\0'; j++) {
        if (text[pos + j] != pattern[j]) { // ако text свърши, '\0' != pattern[j] -> false
            return false;
        }
    }
    return true;
}

// Връща индекса на първото срещане на pattern в text (търсейки от from нататък) или -1.
int findSubstr(const char* text, const char* pattern, int from = 0) {
    if (!text || !pattern) {
        return -1;
    }
    for (int i = from; text[i] != '\0'; i++) {
        if (isPrefixAt(text, i, pattern)) {
            return i;
        }
    }
    return -1;
}

int countOccurrences(const char* text, const char* pattern, bool overlapping) {
    int patternLen = 0;
    while (pattern[patternLen] != '\0') {
        patternLen++;
    }
    if (patternLen == 0) {
        return 0;
    }

    int count = 0;
    int pos = findSubstr(text, pattern);
    while (pos != -1) {
        count++;
        pos = findSubstr(text, pattern, overlapping ? pos + 1 : pos + patternLen);
    }
    return count;
}

int main() {
    std::cout << findSubstr("Hello my friend!", "my") << std::endl;       // 6
    std::cout << findSubstr("Hello", "xyz") << std::endl;                 // -1
    std::cout << countOccurrences("abcdabcabababc", "abc", false) << std::endl; // 3
    std::cout << countOccurrences("aaaa", "aa", true) << std::endl;       // 3
    std::cout << countOccurrences("aaaa", "aa", false) << std::endl;      // 2
}
```

> [!NOTE]
> Библиотечната `std::strstr` от `<cstring>` връща **указател** към началото на срещането (или `nullptr`). От индекса лесно получаваме указател: `text + index`.

> [!WARNING]
> Внимавайте дали срещанията могат да се **припокриват** (overlapping): в `"aaaa"` шаблонът `"aa"` се среща 3 пъти с припокриване и 2 пъти без. Прочетете условието!

### 4.2. Замяна на подниз

Най-лесно е резултатът да се пише в **отделен буфер** – тогава няма значение дали замяната е по-дълга или по-къса от търсения низ.

```cpp
#include <iostream>

const int MAX_SIZE = 1024;

bool isPrefixAt(const char* text, int pos, const char* pattern) {
    for (int j = 0; pattern[j] != '\0'; j++) {
        if (text[pos + j] != pattern[j]) {
            return false;
        }
    }
    return true;
}

// Записва в result текста text, в който всяко срещане на where е заменено с what.
void replaceAll(const char* text, const char* where, const char* what, char* result, int resultCapacity) {
    if (!text || !where || !what || !result || where[0] == '\0') {
        return;
    }

    int read = 0;
    int write = 0;

    while (text[read] != '\0' && write < resultCapacity - 1) {
        if (isPrefixAt(text, read, where)) {
            for (int j = 0; what[j] != '\0' && write < resultCapacity - 1; j++) {
                result[write++] = what[j];
            }
            int whereLen = 0;
            while (where[whereLen] != '\0') {
                whereLen++;
            }
            read += whereLen; // прескачаме заменения текст
        } else {
            result[write++] = text[read++];
        }
    }
    result[write] = '\0';
}

int main() {
    char result[MAX_SIZE];
    replaceAll("I am the best of the best", "best", "worst", result, MAX_SIZE);
    std::cout << result << std::endl; // I am the worst of the worst
}
```

> [!TIP]
> Замяна **на място** (in-place) е лесна, само ако новият низ не е по-дълъг от стария – пишем с индекс `write`, който никога не изпреварва `read`. Ако е по-дълъг, трябва първо да преброим срещанията, да изчислим новата дължина и да пишем **отзад напред**, за да не презапишем непрочетен текст.

### 4.3. Премахване на символи – техника с два индекса

Шаблонът „чети с `read`, пиши с `write`“ премахва символи на място с едно минаване (линейно време):

```cpp
#include <iostream>

void removeChar(char* str, char toRemove) {
    if (!str) {
        return;
    }
    int write = 0;
    for (int read = 0; str[read] != '\0'; read++) {
        if (str[read] != toRemove) {
            str[write++] = str[read];
        }
    }
    str[write] = '\0'; // не забравяйте новия край!
}

// Маха водещите и крайните интервали, а поредица от интервали заменя с един.
void normalizeSpaces(char* str) {
    if (!str) {
        return;
    }
    int write = 0;
    for (int read = 0; str[read] != '\0'; read++) {
        if (str[read] != ' ') {
            str[write++] = str[read];
        } else if (write > 0 && str[write - 1] != ' ') {
            str[write++] = ' ';
        }
    }
    if (write > 0 && str[write - 1] == ' ') {
        write--; // махаме евентуален интервал накрая
    }
    str[write] = '\0';
}

int main() {
    char a[] = "H_ll_ w_rld";
    removeChar(a, '_');
    std::cout << '[' << a << ']' << std::endl; // [Hll wrld]

    char b[] = "   too    many   spaces  ";
    normalizeSpaces(b);
    std::cout << '[' << b << ']' << std::endl; // [too many spaces]
}
```

> [!WARNING]
> Наивният подход „при всяко изтриване измествам целия остатък с една позиция наляво“ работи, но е квадратичен – и лесно се изпуска съседен символ за изтриване (след изместването `i` трябва да **не** се увеличава).

---

## 5. Честотен масив, компресия и шифриране

### 5.1. Честотен масив по ASCII

Тъй като символите са малки цели числа, можем да ги ползваме **директно като индекси**: `count[c]++`. Масив с 256 елемента покрива всички възможни стойности на `char`; за само малки латински букви стигат 26 (`count[c - 'a']++`).

**Анаграми** (anagrams) са два низа, съставени от едни и същи символи в различен ред (`"listen"` и `"silent"`).

```cpp
#include <iostream>

const int ALPHABET = 256;

bool areAnagrams(const char* a, const char* b) {
    if (!a || !b) {
        return false;
    }

    int count[ALPHABET] = {}; // всички броячи са 0

    for (int i = 0; a[i] != '\0'; i++) {
        count[(unsigned char)a[i]]++;
    }
    for (int i = 0; b[i] != '\0'; i++) {
        count[(unsigned char)b[i]]--;
    }

    for (int i = 0; i < ALPHABET; i++) {
        if (count[i] != 0) {
            return false;
        }
    }
    return true;
}

int main() {
    std::cout << std::boolalpha;
    std::cout << areAnagrams("listen", "silent") << std::endl; // true
    std::cout << areAnagrams("abc", "abd") << std::endl;       // false
}
```

> [!WARNING]
> На повечето компилатори `char` е **знаков** (signed) – символи извън ASCII (напр. кирилица в UTF-8) имат **отрицателни** кодове. `count[c]` с отрицателно `c` е излизане извън масива! Затова кастваме: `count[(unsigned char)c]`.

Със същия масив решаваме много задачи:

- брой **уникални** символи – колко елемента на `count` са > 0;
- **повтарящи се** символи – тези с `count > 1`;
- може ли низ да се **пренареди в палиндром** – най-много един символ трябва да има нечетен брой срещания;
- **сортиране на символите** на низ (counting sort) – обхождаме `count` от 0 до 255 и пишем всеки символ `count[c]` пъти.

```cpp
#include <iostream>

void sortChars(char* str) {
    int count[256] = {};
    for (int i = 0; str[i] != '\0'; i++) {
        count[(unsigned char)str[i]]++;
    }

    int write = 0;
    for (int c = 0; c < 256; c++) {
        for (int k = 0; k < count[c]; k++) {
            str[write++] = (char)c;
        }
    }
    str[write] = '\0';
}

int main() {
    char text[] = "programming";
    sortChars(text);
    std::cout << text << std::endl; // aggimmnoprr
}
```

### 5.2. Компресиране (Run-Length Encoding)

`"aaabbc"` → `"a3b2c1"`: за всяка поредица от еднакви **последователни** символи записваме символа и дължината на поредицата.

```cpp
#include <iostream>

// Записва n в dest от позиция pos (n >= 1) и премества pos след последната цифра.
void writeNumber(int n, char* dest, int& pos) {
    char digits[12];
    int count = 0;
    while (n > 0) {
        digits[count++] = '0' + n % 10; // цифрите излизат в обратен ред
        n /= 10;
    }
    while (count > 0) {
        dest[pos++] = digits[--count];
    }
}

void compress(const char* str, char* result) {
    int write = 0;
    int i = 0;
    while (str[i] != '\0') {
        char current = str[i];
        int runLength = 0;
        while (str[i] == current) { // спира и на '\0'
            runLength++;
            i++;
        }
        result[write++] = current;
        writeNumber(runLength, result, write);
    }
    result[write] = '\0';
}

int main() {
    char result[100];
    compress("aaabbc", result);
    std::cout << result << std::endl; // a3b2c1
    compress("zzzzzzzzzzzz", result);
    std::cout << result << std::endl; // z12
}
```

> [!NOTE]
> Компресирането **не е** честотен масив: `"abab"` → `"a1b1a1b1"`, а не `"a2b2"`. Броим само **съседни** еднакви символи.

### 5.3. Цезаров шифър

**Цезаровият шифър** (Caesar cipher) измества всяка буква с `k` позиции напред в азбуката, като след `'z'` се връщаме на `'a'` (превъртане, wrap-around). Формулата е `нов = (стар - 'a' + k) % 26 + 'a'`.

```cpp
#include <iostream>

char shiftLetter(char c, int k) {
    k = (k % 26 + 26) % 26; // нормализираме k в [0, 25], работи и за отрицателно k
    if (c >= 'a' && c <= 'z') {
        return (c - 'a' + k) % 26 + 'a';
    }
    if (c >= 'A' && c <= 'Z') {
        return (c - 'A' + k) % 26 + 'A';
    }
    return c; // не-буквите остават същите
}

void caesar(char* str, int k) {
    for (int i = 0; str[i] != '\0'; i++) {
        str[i] = shiftLetter(str[i], k);
    }
}

int main() {
    char text[] = "Hello, Zoe!";
    caesar(text, 3);
    std::cout << text << std::endl; // Khoor, Crh!
    caesar(text, -3);               // дешифриране = изместване с -k
    std::cout << text << std::endl; // Hello, Zoe!
}
```

> [!WARNING]
> В C++ `%` с отрицателен ляв операнд дава **отрицателен** резултат: `-3 % 26 == -3`. Затова нормализираме с `(k % 26 + 26) % 26`.

---

## 6. Числа в текст, валидация и сравнение

### 6.1. `atoi` – низ към число

Схемата на Хорнер: за всяка следваща цифра `result = result * 10 + (c - '0')`.

```cpp
#include <iostream>

// Опростен atoi: пропуска водещи интервали, чете знак и цифри до първия нецифров символ.
int myAtoi(const char* str) {
    if (!str) {
        return 0;
    }

    int i = 0;
    while (str[i] == ' ') {
        i++;
    }

    int sign = 1;
    if (str[i] == '-' || str[i] == '+') {
        sign = (str[i] == '-') ? -1 : 1;
        i++;
    }

    int result = 0;
    while (str[i] >= '0' && str[i] <= '9') {
        result = result * 10 + (str[i] - '0');
        i++;
    }
    return sign * result;
}

int main() {
    std::cout << myAtoi("  -123abc") << std::endl; // -123
    std::cout << myAtoi("42") << std::endl;        // 42
    std::cout << myAtoi("abc") << std::endl;       // 0
}
```

Проблемът на `atoi`: не можем да различим `"0"` от `"abc"` – и двете дават 0. Затова при **валидация** е по-добре функцията да връща `bool` (успех/неуспех), а числото – през референция:

```cpp
#include <iostream>
#include <climits>

// Успешно е само ако целият низ е цяло число без излишни символи и се побира в int.
bool parseInt(const char* str, int& result) {
    if (!str) {
        return false;
    }

    int i = 0;
    bool negative = false;
    if (str[i] == '-' || str[i] == '+') {
        negative = (str[i] == '-');
        i++;
    }

    if (str[i] == '\0') {
        return false; // празен низ или само знак
    }

    long long value = 0;
    for (; str[i] != '\0'; i++) {
        if (str[i] < '0' || str[i] > '9') {
            return false; // невалиден символ
        }
        value = value * 10 + (str[i] - '0');
        if (value > (long long)INT_MAX + 1) {
            return false; // препълване
        }
    }

    if (negative) {
        value = -value;
    }
    if (value > INT_MAX || value < INT_MIN) {
        return false;
    }

    result = (int)value;
    return true;
}

int main() {
    const char* tests[] = { "123", "-45", "12a", "", "-", "99999999999" };
    for (int t = 0; t < 6; t++) {
        int value = 0;
        if (parseInt(tests[t], value)) {
            std::cout << '"' << tests[t] << "\" -> " << value << std::endl;
        } else {
            std::cout << '"' << tests[t] << "\" -> invalid" << std::endl;
        }
    }
}
```

> [!TIP]
> Същата схема работи за **всяка бройна система** с основа `k` (2 ≤ `k` ≤ 36): `result = result * k + digitValue(c)`, където за `'0'`–`'9'` стойността е `c - '0'`, а за `'A'`–`'Z'` е `c - 'A' + 10`. Обратното – число към низ – правим, като вадим цифрите с `% 10` (излизат в обратен ред) и после обръщаме (вижте `writeNumber` в 5.2).

### 6.2. Валидация на формат

Задачите от изпити често искат проверка дали низ е във **фиксиран формат** (час, дата, идентификатор). Схемата е винаги една и съща:

1. Проверяваме **дължината**.
2. Проверяваме **всеки символ на неговата позиция** (цифра ли е, разделител ли е).
3. Парсваме числата и проверяваме **диапазоните** им.

Пример: валиден ли е низът като име на променлива в C++ (започва с буква или `_`, следват букви, цифри или `_`)?

```cpp
#include <iostream>

bool isLetter(char c) { return (c >= 'a' && c <= 'z') || (c >= 'A' && c <= 'Z'); }
bool isDigit(char c) { return c >= '0' && c <= '9'; }

bool isValidIdentifier(const char* str) {
    if (!str || str[0] == '\0') {
        return false;
    }
    if (!isLetter(str[0]) && str[0] != '_') {
        return false;
    }
    for (int i = 1; str[i] != '\0'; i++) {
        if (!isLetter(str[i]) && !isDigit(str[i]) && str[i] != '_') {
            return false;
        }
    }
    return true;
}

int main() {
    std::cout << isValidIdentifier("myVar_2")
              << isValidIdentifier("2fast")
              << isValidIdentifier("_tmp")
              << isValidIdentifier("a-b") << std::endl; // 1010
}
```

### 6.3. Лексикографско сравнение и сортиране на думи

**Лексикографско** (lexicographic) сравнение е „като в речник“: сравняваме символ по символ до първата разлика; ако единият низ свърши по-рано, той е по-малкият (`"abc" < "abcd"`). Тъй като сравняваме **ASCII кодове**, `'Z' < 'a'` – всички главни букви са „преди“ малките. Ако искаме сравнение без значение от регистъра, сравняваме `toLower` на символите.

```cpp
#include <iostream>

char toLower(char c) { return (c >= 'A' && c <= 'Z') ? c - 'A' + 'a' : c; }

// < 0, ако a < b; 0, ако са равни; > 0, ако a > b (без значение от регистъра)
int compareIgnoreCase(const char* a, const char* b) {
    int i = 0;
    while (a[i] != '\0' && toLower(a[i]) == toLower(b[i])) {
        i++;
    }
    return (unsigned char)toLower(a[i]) - (unsigned char)toLower(b[i]);
}

int main() {
    std::cout << (compareIgnoreCase("Apple", "apple") == 0) << std::endl; // 1
    std::cout << (compareIgnoreCase("abc", "abd") < 0) << std::endl;      // 1
    std::cout << (compareIgnoreCase("abcd", "abc") > 0) << std::endl;     // 1
}
```

Сортиране на думи: разделяме текста в `char words[][]` (раздел 2.3) и прилагаме познат алгоритъм за сортиране, като вместо `<` ползваме функция за сравнение, а вместо размяна на числа – размяна на редове от матрицата.

```cpp
#include <iostream>

const int MAX_WORDS = 50;
const int MAX_WORD_LEN = 32;

int myStrCmp(const char* a, const char* b) {
    int i = 0;
    while (a[i] != '\0' && a[i] == b[i]) {
        i++;
    }
    return (unsigned char)a[i] - (unsigned char)b[i];
}

void myStrCpy(char* dest, const char* src) {
    int i = 0;
    for (; src[i] != '\0'; i++) {
        dest[i] = src[i];
    }
    dest[i] = '\0';
}

void swapWords(char a[MAX_WORD_LEN], char b[MAX_WORD_LEN]) {
    char temp[MAX_WORD_LEN];
    myStrCpy(temp, a);
    myStrCpy(a, b);
    myStrCpy(b, temp);
}

// Selection sort върху думите
void sortWords(char words[MAX_WORDS][MAX_WORD_LEN], int count) {
    for (int i = 0; i < count - 1; i++) {
        int minIndex = i;
        for (int j = i + 1; j < count; j++) {
            if (myStrCmp(words[j], words[minIndex]) < 0) {
                minIndex = j;
            }
        }
        if (minIndex != i) {
            swapWords(words[i], words[minIndex]);
        }
    }
}

int main() {
    char words[MAX_WORDS][MAX_WORD_LEN] = { "pear", "apple", "fig", "Banana", "apricot" };
    int count = 5;

    sortWords(words, count);

    for (int i = 0; i < count; i++) {
        std::cout << words[i] << ' ';
    }
    std::cout << std::endl; // Banana apple apricot fig pear
}
```

> [!NOTE]
> `"Banana"` е първа, защото `'B'` (66) < `'a'` (97). Това не е грешка – така работи лексикографското сравнение по ASCII.

---

## Какво ще отпечата?

**1.** Каква е стойността на израза?

```cpp
#include <iostream>

int main() {
    char c = '5';
    std::cout << c + 1 << ' ' << (char)(c + 1) << ' ' << c - '0' + 1 << std::endl;
}
```

<details><summary>Отговор</summary>

`54 6 6` – `c + 1` е от тип `int` (ASCII кодът на `'5'` е 53, плюс 1), кастът към `char` дава символа `'6'`, а `c - '0' + 1` е числото 6.

</details>

**2.** Колко думи ще преброи тази (грешна) функция за `"hello world"`?

```cpp
#include <iostream>

int countWordsBuggy(const char* str) {
    int count = 0;
    for (int i = 0; str[i] != '\0'; i++) {
        if (str[i] == ' ') {
            count++;
        }
    }
    return count;
}

int main() {
    std::cout << countWordsBuggy("hello world") << ' '
              << countWordsBuggy("  hello   world ") << std::endl;
}
```

<details><summary>Отговор</summary>

`1 6` – функцията брои **интервалите**, а не думите. Не брои последната дума и брои всеки излишен интервал. Правилно е да броим **началата** на думите (флаг `inWord`).

</details>

**3.** Какво ще отпечата?

```cpp
#include <iostream>

int main() {
    char text[] = "abcdef";
    text[3] = '\0';
    std::cout << text << ' ' << sizeof(text) << std::endl;
}
```

<details><summary>Отговор</summary>

`abc 7` – `std::cout` печата до първия `'\0'`, но масивът си остава 7 байта (6 букви + `'\0'`).

</details>

**4.** Какво ще отпечата?

```cpp
#include <iostream>

int main() {
    char word[] = "Hello";
    int count[26] = {};
    for (int i = 0; word[i] != '\0'; i++) {
        if (word[i] >= 'a' && word[i] <= 'z') {
            count[word[i] - 'a']++;
        }
    }
    std::cout << count['l' - 'a'] << count['h' - 'a'] << count['o' - 'a'] << std::endl;
}
```

<details><summary>Отговор</summary>

`201` – `'l'` се среща 2 пъти, `'H'` е главна и не се брои (затова `count['h' - 'a'] == 0`), `'o'` – веднъж.

</details>

**5.** Какво ще отпечата?

```cpp
#include <iostream>

int main() {
    char s[] = "a1b2c3";
    int sum = 0;
    for (int i = 0; s[i]; i++) {
        if (s[i] >= '0' && s[i] <= '9') {
            sum = sum * 10 + (s[i] - '0');
        }
    }
    std::cout << sum << std::endl;
}
```

<details><summary>Отговор</summary>

`123` – това е `atoi`, който пропуска нецифровите символи. Условието `s[i]` е еквивалентно на `s[i] != '\0'`.

</details>

**6.** Какво ще отпечата? (`'z'` има код 122)

```cpp
#include <iostream>

int main() {
    char c = 'y';
    char wrong = c + 3;
    char right = (c - 'a' + 3) % 26 + 'a';
    std::cout << wrong << ' ' << right << std::endl;
}
```

<details><summary>Отговор</summary>

`| b` – `'y' + 3` е 124, т.е. символът `'|'`, излизаме от буквите. С превъртане по модул 26 получаваме `'b'`.

</details>

---

## Ресурси

- [learncpp – C-style strings](https://www.learncpp.com/cpp-tutorial/c-style-strings/)
- [learncpp – Chars](https://www.learncpp.com/cpp-tutorial/chars/)
- [cppreference – Null-terminated byte strings (`<cstring>`)](https://en.cppreference.com/w/cpp/string/byte)
- [cppreference – `<cctype>` (isalpha, isdigit, tolower, ...)](https://en.cppreference.com/w/cpp/header/cctype)
- [ASCII таблица](https://www.asciitable.com/)
- [cplusplus.com – `<cstring>`](https://cplusplus.com/reference/cstring/)
- [Архив със задачи от контролни и изпити](https://github.com/telinc1/Introduction-To-Programming-Problems/tree/master/resources/tasks/archives)
