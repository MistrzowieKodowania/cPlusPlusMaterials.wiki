## return 0 vs return 1

Uruchamiając kod przy pomocy IDE albo klikając na plik exe nie zobaczycie żadnej różnicy!
Lecz jak zwykle w takich sytuacjach diabeł tkwi w szczegółach...

Spróbujcie uruchomić program w konsoli (a więc w Windowsie: cmd) w pewien specjalny sposób:
Program to zwykły Hello World, raz na końcu dopisałem "return 0", drugi raz "return 1".
Specjalny sposób polega na tym, że uruchamiam go dwa razy, dodając symbol '&&' pomiędzy wywołaniami.
Symbol ten oznacza, że komenda będąca po jego prawej stronie uruchomi się tylko wtedy kiedy ta po lewej zakończy się bezbłędnie. Kiedy wykorzystujemy taką konstrukcję? Np. jeśli program po prawej stronie korzysta z wyników tego znajdującego się po lewej stronie. Bez wyników pierwszego programu nie ma sensu uruchamiać drugiego - i taki właśnie efekt uzyskamy stosując &&.

Teraz spójrzcie:
Działanie przy "return 0"
----- Terminal -----
C:\WINDOWS\system32>C:\Users\Kamil\Desktop\test.exe && C:\Users\Kamil\Desktop\test.exe
Hello World
Hello World
----- Terminal -----

Działanie przy "return 1"
----- Terminal -----
C:\WINDOWS\system32>C:\Users\Kamil\Desktop\test.exe && C:\Users\Kamil\Desktop\test.exe
Hello World
----- Terminal -----

Jak widzicie w pierwszym przypadku uruchomiły się dwa programy. W drugim już tylko jeden, drugi się nie uruchomił ponieważ pierwszy zwrócił "błąd" czyli "1". Na tym polega różnica :)

Dodatkowo powiem, że wartość zwracana przez program to kod błędu. Aby wyświetlić kod błędu danego programu (w Linuxie), to zaraz po jego zakończeniu (w terminalu) możemy użyć komendy:
echo $?
Kod błędu równy 0 oznacza, że poprzedni program zakończył się powodzeniem. Inny kod błędu oznacza błąd. Programiści wykorzystują to tworząc skrypty, które automatyzują pewne czynności - uruchomiają wiele różnych programów po kolei albo równolegle. Więc w skrócie:
wartość zwracana przez program (czyli ostatnia linijka funkcji main) to informacja dla systemu operacyjnego od naszego programu tzw. kod błędu.
