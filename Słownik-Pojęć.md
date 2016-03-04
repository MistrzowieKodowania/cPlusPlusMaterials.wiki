### słowo kluczowe w c++
są to słowa zarezerwowane dla języka C++, których nie można używać w celach do jakich nie są przeznaczone np. nazwy zmiennych. Słowa te w DevC++ są pogrubione, są to: int, new, delete itp. 

### inkrementacja
jest to zwiększenie zmiennej o 1. W C++ występuje operator inkrementacji:
int a = 0;
a = a + 1; // inkrementacja
a++; // inkrementacja z użycie operatora inkrementacji (równoważne a = a +1) - postinkrementacja
a+=1; // równoważne a = a + 1;
++a; // równoważne a++, ale nie zawsze tak samo działa np. w tablicach - preinkrementacja

### dekrementacja
jest to zmniejszenie zmiennej o 1. W C++ występuje operator dekrementacji:
int a = 3;
a = a - 1;
a--;
a-=1;
--a;
// wszystkie są równoważne

### operatory matematyczne
Podstawowe:
- + // dodawanie np. a + 1
- - // odejmowanie np. a - 1
- * // mnożenie np. a * 2
- / // dzielenie np. a / 2
- % // reszta z dzielenia np. a % 2

Z biblioteki cmath:
- pow // potęgowanie pow(2,3) - 2 do potęgi 3
- sqrt // pierwiastkowanie sqrt(3) - pierwiastek kwadratowy z 3
- abs // wartość bezwględna np. abs(-2)
- cos // cosinus z kąta w radianach np. #define PI 3.14
    //                                cos(60 * PI / 180);
- sin // sinus z kąta w radianach jak wyżej
- log // logarytm naturalny
i wiele innych, które opisane są w http://www.cplusplus.com/reference/cmath/

Kolejność wykonywania działań jest taka sama jak w uczyłeś się w szkole ;)

### operatory porównania
- < // mniejsze
- > // większe
- == // równe
- != // różne
- <= // mniejsze lub równe
- >= // większe lub równe

### operatory logiczne
- ! // negacja
- || // alternatywa - lub
- && // koniunkcja - i

### void

typ, który mówi, że funkcja nam nic nie zwraca np. void print_menu();

### deklaracja funkcji

posiada postać: 
typ nazwa funkcji(argumenty funkcji);
gdzie typ jest dowolnym typem lub void
nazwa funkcji to dowolna nazwa
argumenty funkcji to lista argumentów postaci: typ nazwa zmiennej
funkcja nie musi posiadać argumentów.

Funkcje deklarujemy aby były widoczne w funkcjach, które zakodowaliśmy przed np.

int print(); // bez deklaracji nie byłaby widoczna - tą deklarację możemy przenieść do pliku nagłówkowego

int main()
{
   print(); // jest widoczna mimo, że zaimplementowana niżej
}

int print()
{
// jakiś kod
}

### plik nagłówkowy

plik z rozszerzeniem *.h, w którym umieszczamy np. deklaracje funkcji ale również #define #include
using namespace std;
oraz klasy

### wskaźnik / adres

jest to "identyfikator" zmiennej - adres zmiennej w pamięci
zapisujemy go jako * np. int* a = NULL; // NULL to wskaźnik pusty
możemy pobrać adres zmiennej i przypisać go do wskaźnika np.:
int b = 0;
int* c = &b; // & - dzięki temu pobieramy adres
możemy odczytać wartość zmiennej spod wskaźnika (adresu)
int d = 10;
int* e = &d;
int f = *(e); // f będzie równe 10
możemy inkrementować, dekrementować wskaźniki np. jeśli są to wskaźniki na tablicę, jeśli nie to zwykle
będziemy mieli access violation lub segmentation fault

### referencja

oznaczana jako &. słusznie możecie przypuszczać, że ma coś wspólnego z adresem, który oznaczamy podobnie!
wykorzystujemy zwykle w funkcjach/metodach jeśli chcemy przekazać jakąś zmienną do funkcji w taki sposób aby
NIE kopiować tej zmiennej!
Domyślnie przekazując zmienną do funkcji czyli np.
int print(int number)
....
int a = 3;
print(a)
program kopiuje pamięć potrzebną do przechowywania zmiennej "a". dzięki temu nawet jeśli wewnątrz funkcji
print napiszemy
int print(int number)
{
number++;
}
a potem wywołamy
a = 0;
cout << a << endl;
print(a);
cout << a << endl;

to otrzymamy na ekranie
0
0

natomiast gdyby użyć REFERENCJI wtedy pozbywamy się kopiowania!
a więc:
int print(int & number)
{
number++;
}
a = 0;
cout << a << endl;
print(a);
cout << a << endl;

da w rezultacie na ekranie:
0
1