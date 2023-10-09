## Composizione di oggetti

La composizione di oggetti può essere fatta in diversi modi. Consideriamo il seguente esempio di codice:

```cpp
#include <iostream>
using namespace std;
struct Label {
  Label(string t) : m_text{t} {
    cout << "Creating Label " << m_text << endl;
  }
private:
  string m_text;
};

class Box {
  public:
  Box(string e) : m_label{e} {
    cout << "Creating Box" << endl;
  }
};
private:
  Label m_label;
};
```
In questo esempio, un oggetto di tipo **Box** è composto da un oggetto di tipo **Label**, che a sua volta è composto da un oggetto di tipo **std::string**:

```
        +-------------------+                                        
        | Box               |                                        
        |                   |                                        
        |+-----------------+|                                        
        | Label            ||                                        
        ||+---------------+||                                        
        |||std::string    |||                                        
        |||               |||                                        
        ||+---------------+||                                        
        |+-----------------+|                                        
        +-------------------+ 
```

Possiamo osservare l'ordine di creazione degli oggetti grazie al messaggio che viene scritto a schermo dal costruttore di **Box** e **Label**.

Un altro modo per comporre questi oggetti è il seguente:

```cpp
#include <iostream>
using namespace std;
struct Label {
  Label(string t) : m_text{t} {
    cout << "Creating Label " << m_text << endl;
  }
private:
  string m_text;
};

class Box {
  public:
  Box(string e) : m_label{new Label{e}} {
    cout << "Creating Box" << endl;
  }
};
private:
  Label *m_label;
};
```
Nel costruttore di **Box** abbiamo un'allocazione esplicita di memoria, con **new**, perciò l'oggetto di tipo **Label** in questo caso viene allocato sullo *heap*:

```
        +------------------+                                         
        | Box              |                                         
        |+----------------+|                                         
        | Label*         --------------------+-----------------+     
        ||                ||                 | Label           |     
        |+----------------+|                 |+---------------+|     
        +------------------+                 ||std::string    ||     
                                             ||               ||     
                                             |+---------------+|     
                                             +-----------------+     
                                                                   
```
Come visto nelle precedenti lezioni, in C++ non c'è un garbage collector, quindi la domanda è: l'oggetto **Label** viene deallocato?
La risposta è, purtroppo, NO! 
Dobbiamo, da qualche parte, inserire un **delete** corrispondente per liberare esplicitamente la memoria. Ma dove va messo questo *delete*? A rigor di logica possiamo/dobbiamo deallocare l'oggetto **Label** quando smettiamo di utilizzare **Box** (se l'oggetto **Box** fosse sullo stack ci aspettiamo che questa distruzione avvenga quando usciamo dallo scope).

## Benvenuto al distruttore
In C++ possiamo definire un metodo chiamato **distruttore** che ha lo scopo di *spiegare* al compilatore cosa deve succedere alla distruzione di un oggetto (istanza della classe). In parole povere, il **distruttore** deve distruggere quello che il **costruttore** ha creato.

Il distruttore è un metodo con la seguente *signature*:
```cpp
~ClassName()
```
ovvero, ha lo stesso nome della classe, ma preceduto dal carattere *~* (tilde).
Nel nostro caso il **distruttore** di *Box* dovrà deallocare la memoria allocata per l'oggetto **Label**:
```cpp
~Box() {
  cout << "Destroying Box" << endl;
  delete m_label;
}
```
Il messaggio non è necessario, mentre il **delete** sì.

## Il pattern RAII

Per evitare di dimenticare la deallocazione delle risorse, in C++ vige la seguente *regola*: **Resource Acquisition Is
Initialization (RAII)**, che può essere tradotto come *l'acquisizione di risorse va fatta durante l'inizializzazione (nel costruttore)* mentre *il rilascio delle risorse va fatto nel distruttore*. 



