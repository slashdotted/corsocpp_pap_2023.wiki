## Tipi definiti dall'utente (enum)

A volte i tipi di dato messi a disposizione dal linguaggio ci vanno un po' stretti. Nei nostri programmi magari vogliamo indicare in modo più chiaro la tipologia di informazioni con cui stiamo lavorando, oppure vogliamo aggregare più dati dentro un'unica struttura. Vediamo quindi come l'utente (cioè noi) può definire dei tipi.

Come nel linguaggio C posso creare degli enumerativi con la parola chiave **enum**. A differennza di C++ non è necessario usare **typedef** per poter usare l'enumerativo senza ripetere ogni volta **enum**:

```cpp
enum Colore {
   Rosso, Giallo, Verde
};
```

Successivamente posso usare l'enumerativo *Colore* nel mio codice:

```cpp
void cambiaColore(Colore c) {
// ..
}

int main() {
  cambiaColore(Colore::Rosso); // opzionalmente posso indicare lo "scope" 
  Colore c2{Verde}; 
}
```
Come in C gli enum NON sono fortemente tipizzati, quindi è possibile che vengano convertiti in modo automatico a un tipo aritmetico (numero):

```cpp
int c1{Rosso}; // la conversione da Colore a int è possibile
Colore c2{Verde};
if (c2 == 3) { // la conversione da Colore a int è possibile
        // ..
}
```

## Enum... ma con classe

In C++ 11 sono stati introdotti degli enum fortemente tipizzati la cui conversione a un tipo aritmetico è possibile solo in modo esplicito (vedremo come si fa più avanti). 
Per dichiarare un enum di questo tipo si usa **enum class** (che a dispetto del nome NON c'entra con le classi):

```cpp
enum class Color {
    Red, Yellow, Green
};
```

L'utilizzo di un tipo **enum class** è simile a quello di **enum**, ma è sempre necessario indicare lo scope:

```cpp
void changeColor(Color c) {
}

int main() {
  changeColor(Color::Green); // Ok
  // changeColor(Green); // Errore

  // int c3{Red}; // la conversione da Color a int NON è possibile
  Color c4{Color::Green};
  /*if (c4 == 3) { // la conversione da Colore a int NON è possibile
      // ..
  }*/
}
```
## Struct

Arriviamo infine a **struct**, che come in C permette di definire delle strutture dati. Anche qui notiamo una differenza: in C++ non è necessario usare **typedef** per poter usare la struttura senza ripetere ogni volta la parola chiave **struct**:

```cpp
// typedef non necessario in C++
struct Persona {
   int eta;
   int altezza;
};


int main() {
    Persona p; // Posso usare direttamente il tipo Persona
    p.eta = 42;
    p.altezza = 175;
}
```

Nuovamente un promemoria per chi arriva da Java: la dichiarazione di **p** crea una *Persona* sullo stack, quindi posso già utilizzare questo "oggetto" e accedere ai suoi campi (in questo casto *eta* e *altezza*).

## Verso la programmazione a oggetti e oltre

Come in Java, anche con C++ possiamo programmare "a oggetti". Iniziamo con la dichiarazione di una **struct** (che già conosciamo dal linguaggio C e dalla sezione precedente)... per questo esempio vogliamo implementare il tipo **Frazione**. Dividiamo la dichiarazione (che andrà nel file *frazione.h*) e l'implementazione (che andrà nel file *frazione.cpp*):

```cpp
// frazione.h
#ifndef FRAZIONE_H
#define FRAZIONE_H

struct Frazione {
    int numeratore;
    int denominatore;
};

Frazione creaFrazione(int num, int den);
void stampa(const Frazione& f);

#endif // FRAZIONE_H
```

Oltre alla struttura, che contiene due campi d tipo **int** per numeratore e denominatore, dichiariamo due metodi: il primo (chiamato **creaFrazione** ci permette di *costruire* una nuova Frazione (verificando che il denominatore sia diverso da 0), mentre **stampa** permette di scrivere sul terminale il valore della frazione.
Passiamo all'implementazione:

```cpp
// frazione.cpp
#include "frazione.h"
#include <iostream>

Frazione creaFrazione(int num, int den) {
   Frazione f;
   f.numeratore = num;
   if (den == 0) {
     f.denominatore = 1;
   } else {
     f.denominatore = den;
   }
   return f;
}

void stampa(const Frazione& f) {
  std::cout << f.numeratore << "/" << f.denominatore << " = " << (double(f.numeratore) / f.denominatore) << '\n';
}
```
Possiamo poi utilizzare la nostra frazione come segue:

```cpp
int main() {
    Frazione f{creaFrazione(3,5)};
    stampa(f);
}
```
Abbiamo però un problema in questa soluzione: non vige nessun obbligo di costruire una frazione con **creaFrazione**, quindi il controllo che facciamo sul valore del denominatore può essere facilmente aggirato. Per esempio:

```cpp
int main() {
    Frazione f;
    f.denominatore = 0;
    stampa(f); // Divisione per 0!
}
```

Quello che ci manca (ma che adesso aggiungermo) è un meccanismo di *encapsulation / information hiding"...
Modifichiamo la nostra struttura dati come segue:

```cpp
// frazione.h
#ifndef FRAZIONE_H
#define FRAZIONE_H

// Dichiarazione di una "classe" con struct
struct Frazione {
    double valore; // Il livello di accesso predefinito è public!
private: // "Apre" una sezione private
    int numeratore;
    int denominatore;
public: // "Apre" una sezione public

    // Metodo
    void stampa();

    // Come in Java il costruttore è un metodo che ha
    // lo stesso nome della classe
    Frazione(int num, int den);

protected: // "Apre" una sezione protected
    // ..
};

#endif // FRAZIONE_H
```

Cosa abbiamo cambiato? Nella **struct** abbiamo introddotto delle sezioni con **public:**, **private:** e **protected:**. Queste sezioni permettono di definire il livello di accessibilità dei campi che seguono. Per *defaul* il livello di accessibilità di una **struct** è **public**. Un'altra importante modifica è stata quella di trasformare le funzioni *creaFrazione* e *stampa* in un *costruttore*, rispettivamente un *metodo* della classe **Frazione**. 

Il *costruttore*, come in Java, è un metodo che permette di inizializzare un oggetto (istanza), e ha lo stesso nome della classe. 

Vediamo adesso l'implementazione (nel file **frazione.cpp**):

```cpp
#include "frazione.h"
#include <iostream>

// con Frazione:: dichiaro che il metodo stampa
// che sto implementando è quello di Frazione
void Frazione::stampa() {
    // visto che sono nello scope di Frazione posso
    // accedere direttamente ai campi
    std::cout <<
        numeratore << "/" << denominatore << "\n";
    // this c'è anche in C++ ma è un puntatore
    // quindi va dereferenziato per accedere ai membri
    // o devo usare ->
    std::cout <<
        this->numeratore << "/" << this->denominatore << "\n";
}

// Come in Java il costruttore è un metodo che ha
// lo stesso nome della classe
Frazione::Frazione(int num, int den) {
    if (den == 0) {
        denominatore = 1;
    } else {
        denominatore = den;
    }
    numeratore = num;
}
```
Per "spiegare" al compilatore che la definizione del construttore e del metodo **stampa** appartengono al tipo **Frazione** aggiungiamo il "prefisso" **Frazione::** davanti al nome del metodo. Come in Java posso accedere direttamente ai campi della classe o posso usare **this**: ricordate però che in C++ **this** è un puntatore verso l'oggetto, quindi va dereferenziato!

