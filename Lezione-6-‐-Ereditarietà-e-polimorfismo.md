# Ereditarietà

Vogliamo riprodurre la seguente gerarchia di classi:

```
                                                                   
                     +-------------------------+                   
                     | Employee                |                   
                     |-------------------------|                   
                     | + name() : string       |                   
                     | + institute() : string  |                   
                     | + employeenr() int      |                   
                     | + classname() : string  |                   
                     +-------------------------+                   
                      / \                   / \                    
                     /---\                 /---\                   
                       |                     |                    
                       |                     |                     
                       |                     |                     
+-------------------------+           +------|--------------------+
| Lecturer                |           |  Researcher               |
|-------------------------|           -----------------------------
| + course() : string     |           |  + researcharea() : string|
| + studies() : string    |           +---------------------------+
+-------------------------+                                        
```
Partiamo da una classe **Employee**, che memorizza il nome, l'istituto e il numero di impiegato. Vogliamo specializzare questa classe in due classi derivate, **Lecturer** e **Researcher**. Un **Lecturer** memorizza anche il ciclo di studi e il corso insegnato, mentre un **Researcher** memorizza la sua area di ricerca.

Iniziamo con le definizioni di queste classi (ignorando per il momento l'ereditarietà):

```cpp
// employee.h
#pragma once
#include <string>

class Employee
{
public:
    Employee(std::string name, std::string institute, int nr);
    ~Employee();
    std::string name() const;
    std::string institute() const;
    int employeenr() const;
    std::string classname() const;

protected:
    std::string m_name;
    std::string m_institute;
    int m_employeenr;
};
```

```cpp
// employee.cpp

#include "lecturer.h"
#include <iostream>

using std::cout;
using std::endl;
using std::string;

Lecturer::Lecturer(string name, string institute, int nr, string studies, string course)
    : m_studies{studies}
    , m_course{course}
{
    cout << "Costructing Lecturer" << endl;
}
Lecturer::~Lecturer()
{
    cout << "Destroying Lecturer" << endl;
}
string Lecturer::studies() const
{
    return m_studies;
}
string Lecturer::course() const
{
    return m_course;
}
string Lecturer::classname() const
{
    return "Lecturer";
}
```

```cpp
// lecturer.h
#pragma once
#include <string>

class Lecturer
{
public:
    Lecturer(
        std::string name, std::string institute, int nr, std::string studies, std::string course);
    ~Lecturer();
    std::string studies() const;
    std::string course() const;
    std::string classname() const;

protected:
    std::string m_studies;
    std::string m_course;
};
```

```cpp
#include "lecturer.h"
#include <iostream>

using std::cout;
using std::endl;
using std::string;

Lecturer::Lecturer(string name, string institute, int nr, string studies, string course)
    : m_studies{studies}
    , m_course{course}
{
    cout << "Costructing Lecturer" << endl;
}
Lecturer::~Lecturer()
{
    cout << "Destroying Lecturer" << endl;
}
string Lecturer::studies() const
{
    return m_studies;
}
string Lecturer::course() const
{
    return m_course;
}
string Lecturer::classname() const
{
    return "Lecturer";
}
```

```cpp
// researcher.h
#pragma once
#include <string>

class Researcher
{
public:
    Researcher(std::string name, std::string institute, int nr, std::string researcharea);
    ~Researcher();
    const std::string &researcharea() const;
    std::string classname() const;

protected:
    std::string m_researcharea;
};
```
```cpp
// researcher.cpp

#include "researcher.h"
#include <iostream>

using std::cout;
using std::endl;
using std::string;

Researcher::Researcher(string name, string institute, int nr, string researcharea)
    : m_researcharea{researcharea}
{
    cout << "Costructing Researcher" << endl;
}
Researcher::~Researcher()
{
    cout << "Destroying Researcher" << endl;
}
const string &Researcher::researcharea() const
{
    return m_researcharea;
}
string Researcher::classname() const
{
    return "Researcher";
}
```
Ad ogni classe abbiamo aggiunto un metodo **classname** che ritorna una stringa con il nome della classe.

Per *collegare* le classi Lecturer e Researcher con Employee dobbiamo modificare la dichiarazione della classe come segue (l'esempio è per Lecturer, ma le stesse modifiche vanno effettuate anche per Researcher):

```cpp
// lecturer.h

(...)
#include "employee.h"

class Lecturer : public Employee
{
public:
 (...)
```

Dobbiamo includere **employee.h** per poter utilizzare il tipo **Employee**. Per la derivazione invece aggiungiamo, dopo il nome della classe, il carattere **:** (due punti) seguito da **public Employee**. La parola chiave **public** è utilizzata per indicare il tipo di derivazione: una derivazione **public** produce un risultato simile a quello di **Java**, ovvero **Lecturer** è anche un **Employee**. Se invece utilizziamo una derivazione **protected** o **private**, l'**Employee** che sta dentro un **Lecturer** non sarà accessibile da fuori.

Perché parliamo di un **Employee** che *sta dentro* a **Lecturer**? Perché è così che C++ gestisce l'ereditarietà: in ogni oggetto (istanza) di **Lecturer** è presente un'istanza di **Employee**. In memoria abbiamo perciò la seguente situazione:

```
            ++----------------------------++            
            ||Employee                    ||            
            ||std::string (name)          ||            
            ||std::string( nstitute)      ||            
            || int (employeenr)           ||            
            |+----------------------------+|            
            |std::string (course)          | Lecturer           
            |std::string (studies)         |            
            +------------------------------+ 
```

Se puntiamo all'inizio della struttura di un **Lecturer** abbiamo anche un puntatore valido a un **Employee**. 
Tornando alla derivazione: con **public** l'oggetto **Employee** è accessibile anche all'esterno, mentre con **private** o **protected** no. 
Se non mettiamo nulla il *default* quando utilizziamo la parola chiave **class** è **private**, mentre se utilizziamo la parola chiave **struct** è **public**.

Se proviamo a compilare il codice e instanziare **Lecturer** il compilatore produrrà un errore, perché non esiste un costruttore senza parametri per **Employee** (visto che è necessario istanziare l'oggetto **Employee**). Dobbiamo modificare anche il codice del costruttore, aggiungendo esplicitamente l'inizializzazione nella init-list:

```cpp
// lecturer.cpp
Lecturer::Lecturer(string name, string institute, int nr,
                   string studies, string course)
    : Employee{name, institute, nr},
    m_studies{studies}
    , m_course{course}
{
    cout << "Costructing Lecturer" << endl;
}
```
Durante la costruzione tutte vengono create delle istanze della classe base (**Employee**) e solo dopo viene eseguito il costruttore di **Lecturer**. Viceversa, in fase di distruzione, avviene prima di tutto l'esecuzione del distruttore di **Lecturer** e solo successivamente quella del distruttore di **Employee**.

## Esempi di utilizzo

Supponiamo di utilizzare le classi appena create come segue:

```cpp
    Researcher aldo{"Aldo", "ISIN", 123, "Programming Languages"};
    Lecturer giovanni{"Giovanni", "ISEA", 456, "Electronics", "Signal Processing"};
    Employee giacomo{"Giacomo", "DTI", 789};
```

Supponiamo inoltre di creare le seguenti funzioni

```cpp
void foo(const Employee& e) {
}

void foo(Employee* e) {
}

void bar(Employee e) {
}
```

Cosa succede se chiamo **foo** con un oggetto di tipo **Lecturer** o **Researcher** o con un puntatore a un **Lecturer** o un **Researcher**? Niente di speciale: nella funzione **foo** avremo accesso solo alla parte *iniziale* dell'oggetto, visto che si tratta di un **Employee** a tutti gli effetti. 
Diverso è invece il caso della funzione **bar**: se passiamo un oggetto di una classe derivata (**Lecturer** o **Researcher**) abbiamo un problema. Il passaggio per valore ci obbligherebbe a fare una copia, ma purtroppo non possiamo copiare l'intero oggetto, perché la *destinazione* è grande solo quanto **Employee**. Avviene perciò quello che è chiamato *slicing*: solo la parte **Employee** viene copiata per permettere il passaggio per valore.

Una situazione simile avviene se tentiamo di assegnare un oggetto di tipo **Lecturer** o **Researcher** ad un oggetto di tipo **Employee**:

```cpp
 giacomo = giovanni;
```

# Binding 