Screen - класс, который даёт доступ к печатанию букв в ряд

Методы:
* next(string) - следующая строка в столбце (вертикально) 
* nextLetter() - следующая строка в ряду (горизонтально)
* print() - выводит всё, что было добавлено на экран
* clear() - забыть всё, что делали с экраном

```cpp
Screen screen;
screen.next("AaaA");
screen.next("aAAa");
screen.nextLetter();
screen.next("BbbB");
screen.next("bBBb");
screen.print();
screen.clear();
```
Вывод:
```
AaaA  BbbB
aAAa  bBBb
```

