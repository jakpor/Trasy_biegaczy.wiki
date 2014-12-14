Welcome to the Trasy_biegaczy wiki!

# Projekt programu w pseudokodzie:

    /************ Clasa rozwiązania***********/
    class trasa{
    /************ Pola ************/

    lista wynik;
    // zbior krawędzi dołączonych do rozwiązania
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