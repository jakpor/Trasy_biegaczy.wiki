Welcome to the Trasy_biegaczy wiki!

## Projekt programu w pseudokodzie:

    /************ Clasa rozwiązania***********/
    class trasa{
    /************ Pola ************/

    lista wynik;
    // zbior krawędzi dołączonych do rozwiązania
    wierzchołek wierzcholek_poczatkowy; //czy będzie to zrobione w tej postaci??
    wierzchołek wierzcholek_koncowy;
    int dlugosc; 
    // ocena trasy wg poszczególnych kryteriów 
    int atrakcyjnosc;
    int profil;
	...
	int funkcja_celu; 
    // ocena wg kryteriów zbiorowych
	vector<??> wykluczenia // krótko, średnio i długoterminowe
	enum kryterium{odleglosc, atrakcyjnosc, profil, ...} 
    // enum umożliwiający słowne wybieranie ocenianego 
    // kryterium w metodach

    /************ Metody ************/
	trasa(); 
    // tworzenie pustego rozwiązania 
	trasa(wierzcholek); 
    // tworzenie rozwiązania przechodzącego przez dany wierzchołek
	trasa(trasa); 
    // nie wiem czy będzie potrzebna, można stworzyć coś o podobnej konstrukcji  
    // do wykorzystania przy implementacji wykluczeń
	lista/trasa rozwizanie_poczatkowe(){ 
    //generowanie rozwiązania począktkowego przy założeniu losowego rozwiązania
	wierzcholek= rand();
	trasa::trasa(wiercholek)

    // inna wersja rozważa wywołanie tej funkcji z argumentem mówiącym  
    //czy generujemy randomową trasę, czy trasę minimalną

	lista/trasa dijkstra(wierzchołek_poczatkowy); 
    // uzywana w kontruktorze

	/****** Metody algorytmu *******/
	lista/trasa skroc(kryterium, wykluczenie);
	lista/trasa wydluz(kryterium, wkluczenie);
	wykluczenie/ void ocena_trasy(kryterium); 
    // zmienia tablice wykluczeń lub zwraca wykluczenie, lub wywołuje 
    // bezposrednio metody skroc, wydluz
	vector<lista> otoczenie (wykluczenie, rozmiar); 
    // wyznacza otoczenie rozwiązania, w kierunku którego chcemy 
    //podążać i wybrać z niego rozwiązanie 
    bool kryterium_stopu( argumenty do kryt stopu); 
    // do ustalenia dzialanie tej metody
	wykluczenie wybor_wykluczenia(kryterium, ...); // ...
	};

	
	Inne struktury:
    /************ Klasa mapy grafu ************/
	class Mapa{
	// Pola
	matrix<vector<int>> graf;
	int ilosc_wierzcholkow;
	// do pol mozna równiez zaliczyc  liste krawedzi, macierz wspołrzednych  
	// Metody
	// byc moze niektore z metod wyzej będą lepiej pasować tutaj,
	// ...

	};
	
	struct wierzcholek{ 
    // wspolrzedne
    // numer
    // krawedzie\wierzcholki sasiednie
    // status jakis
	
	};
	
	struct krawedz{
    //podobnie jak w wierzchołku
    }; 
	struct wykluczenie{}; // ?? niekoneicznie musi być tej postaci

## Postać interfejsu:
### Wyjście:
* rozwiązanie 
* ilość iteracji
* rozwiązanie startowe/bieżące/ końcowe
* wartość funkcji celu w iteracjach, ogólnej i/lub składowych 
* wartość funkcji zadanej
* wystąpienie złośliwych przypadków ( np. f celu mniejsza od minimalnej ?)
* ilość popraw/pogorszeń

### Wejście:
* zadanie długości trasy
* zadanie wierzchołka poczatkowego/końcowego
* wybór trasa/cykl
* zadanie wymaganego profilu trasy
* zadanie preferecji (np slider do procenta typu nawierzchni)
* zadanie maks ilosci iteracji (???)


## Zagadnienia testowe

### Generacja tras 
* o rzeczywistym charakterze
* o charakterystycznych cechach
* alternatywnych: różniących się od siebie w charakterystyczny sposób
* posiadających rozwiązanie optmalne

### Badanie przebiegu algorytmu i skuteczności dla:
* różnych wersji algorytmu
* różnych charakterów wygenerowanych tras
* tras z brakiem dopuszczalnych rozwiązań (slepe uliczki/ za małe/ za duze)
* tras z istniejącym rozwiązaniem optymalnym
* tras dla algorytmów z różną trasą początkową
* algorytmów o różnych parametrach (rozmiar otoczenia, kryteria, zasady wykluczeń)
* różnych danych wejściowych



