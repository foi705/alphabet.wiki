Letter - класс, который даёт возможность запоминать данные о символе и использовать оператор <<

Методы:
* next(string) - следующая строка
* render(Screen) - вставить букву в экран (не выводит, без использования метода print())

Операторы:
* << - сокращение next

```cpp
Screen screen; // Экран нужен, чтобы вывести букву на экран
Letter firstLetter = letter << "AaaA" << "aAAa";
Letter secondLetter = letter << "BbbB" << "bBBb";
firstLetter.render(screen);
secondLetter.render(screen);
screen.print();
screen.clear();
```
Вывод:
```
AaaA  BbbB
aAAa  bBBb
```

