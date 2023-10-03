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

TBD