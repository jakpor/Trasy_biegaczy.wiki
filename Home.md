Welcome to the Trasy_biegaczy wiki!

Projekt programu w pseudokodzie:

class trasa{
// Pola:
lista wynik;  // zbior krawędzi dołączonych do rozwiązania
int dlugosc; // ocena trasy wg poszczególnych kryteriów 
int atrakcyjnosc;
int profil;
...
int funkcja_celu; // ocena wg kryteriów zbiorowych
vector<??> wykluczenia // krótko, średnio i długoterminowe

// Metody
trasa(); // tworzenie pustego rozwiązania 
trasa(wierzcholek); // tworzenie rozwiązania przechodzącego przez dany wierzchołek
trasa(trasa); // nie wiem czy będzie potrzebna, można stworzyć coś o podobnej konstrukcji do wykorzystania 
              // przy implementacji wykluczeń
lista/trasa rozwizanie_poczatkowe(){ //generowanie rozwiązania począktkowego przy założeniu losowego rozwiązania

wierzcholek= rand();
trasa::trasa(wiercholek)
};