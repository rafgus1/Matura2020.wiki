[Pliki do zadania szyfr](https://github.com/rafgus1/Matura2020/blob/master/Archiwum.zip)

Rozważamy szyfrowanie przestawieniowe, w którym kluczem jest n-elementowa tablica zawierająca różne liczby całkowite z przedziału [1, n]. Na przykład kluczem 5-elementowym może być tablica [3, 2, 5, 4, 1]. 

Szyfrowanie napisu A (o długości co najmniej n) kluczem n-elementowym P[1..n] odbywa się w następujący sposób:
pierwsza litera słowa A zamieniana jest miejscami z literą na pozycji P[1],
następnie druga litera słowa A zamieniana jest z literą na pozycji P[2],
itd. 

Uzyskane na końcu słowo jest szyfrem napisu A z kluczem P. 
Jeśli napis A ma więcej niż n liter, to po n-tym kroku powyższego algorytmu kolejną literę zamieniamy znów z literą na pozycji P[1] itd. Oznacza to, że w i-tym kroku zamieniamy litery na pozycjach i oraz P[1+(i-1) mod n]. 

**Przykład** 

Poniższa tabelka ilustruje szyfrowanie słowa „INFORMATYKA” kluczem P równym [3, 2, 5, 4, 1]: 
![Tabela do zadania szyfr](https://github.com/rafgus1/Matura2020/blob/master/tabela_szyfr.png)
Napis „KAAYTRNFOIM” jest zatem szyfrem napisu „informatyka” z kluczem [3, 2, 5, 4, 1]. Napisz program(-y), który da odpowiedzi do poniższych zadań. 

**Zadanie 1.**

W pliku szyfr1.txt dane są: • w wierszach o numerach od 1 do 6 — napisy złożone z 50 liter alfabetu łacińskiego; • w wierszu nr 7 — klucz 50-elementowy; liczby oddzielone są pojedynczym odstępem. Zaszyfruj wszystkie sześć napisów zgodnie z opisaną metodą. Wynik, czyli zaszyfrowane napisy, zapisz w osobnych wierszach w pliku wyniki_szyfr1.txt. 

**Zadanie 2.**

W pliku szyfr2.txt dane są:
w pierwszym wierszu — napis złożony z 50 liter alfabetu łacińskiego;
w drugim wierszu — klucz 15-elementowy; liczby oddzielone są pojedynczym odstępem.
Zaszyfruj dany napis zgodnie z opisaną metodą. Wynik, czyli zaszyfrowany napis, zapisz w pliku wyniki_szyfr2.txt. 

**Zadanie 3.**

W pliku szyfr3.txt dany jest napis złożony z 50 liter alfabetu łacińskiego. Napis ten powstał po zaszyfrowaniu pewnego napisu A kluczem [6, 2, 4, 1, 5, 3]. 
Podaj napis A. Wynik zapisz w pliku wyniki_szyfr3.txt.

Rozwiązania do poszczególnych zadań.

**Zadanie 1**
<pre>ramnfrayooyauymtkgsrrnyyzianmaooldlctatsocthurtzuk
slsWdrnazkryjiAeaseeznktiAnoejrdraikacFwNmKtkeeoyK
jltDereaaonaLaAiiknBimeurAalaAliKrzrasgDaaaicaoaot
zawSKndGoOLaozWrorlcaalnnwnpkorocaWcPzwdieazszaesk
btsdogdbeKoulrSanPotkMenmlaiwasjzMnyryLuywrtmirRBe
ktjwaoSkKoctcoSrasioarlrluewblTnfzoGetiaSkeruDKapi</pre>

**Zadanie 2**
<pre>cosnyzcahnzdoolynturmoifaraatmkaalgorytmystruktury</pre>

**Zadanie 3**
<pre>csonozolzhcynadyrutkurtsymtyroglaakytamrofniarutam</pre>

[Treść do zadania w formacie PDF](https://github.com/rafgus1/Matura2020/blob/master/Tresc_zadania_szyfr.pdf)
