# Ereditarietà multipla
Vogliamo estendere la nostra gerarchia di classi *Employee*, *Lecturer* e *Researcher*, aggiungendo una nuova classe **LecturerResearcher**.
```cpp
             +--------------+              
             |  Employee    |              
             +--------------+              
                /-     -\                  
              /-         -\                
            /-             -\              
          --                 -\            
+--------------+           +--------------+
|   Lecturer   |           |  Researcher  |
+--------------+           +--------------+
        \-                       -/        
          \-                   -/          
            \                -/            
             \-            -/              
               \-        -/                
                 \-    -/                  
          +--------\--/---------+          
          | LecturerResearcher  |          
          +---------------------+                                                
```
La classe **LecturerResearcher** rappresenta un dipendente che è attivo sia nella ricerca che nell'insegnamento. Per questo motivo specializza entrambe le classi *Lecturer* e *Researcher*, aggiungendo un campo specifico di tipo *double* per indicare la percentuale di ricerca.

Definiamo perciò la classe come segue:
```cpp
#pragma once
#include <string>
#include "lecturer.h"
#include "researcher.h"

class LecturerResearcher : public Lecturer, public Researcher
{
public:
    LecturerResearcher(
        std::string name, std::string institute, int nr,
        std::string studies, std::string course,
        std::string researcharea, double research_perc);
    ~LecturerResearcher();
    std::string classname() const override;
    double researchpercentage() const;

protected:
    double m_researchperc;
};
```
Possiamo notare che le due classi che deriviamo sono indicate, una dopo l'altra, nell'intestazione della classe. È necessario indicare in entrambe le derivazioni la parola chiave **public**. Vediamo anche il campo dedicato alla percentuale di ricerca e il relativo metodo *getter*.

Per quanto riguarda l'implementazione, nel file **lecturerresearcher.cpp** troviamo:

```cpp

using std::cout;
using std::endl;
using std::string;

LecturerResearcher::LecturerResearcher(
    std::string name, std::string institute, int nr,
    std::string studies, std::string course,
    std::string researcharea, double research_perc)
    : Lecturer{name, institute, nr, studies, course},
    Researcher{name, institute, nr, researcharea},
    m_researchperc{research_perc}
{
    cout << "Costructing LecturerResearcher" << endl;
}
LecturerResearcher::~LecturerResearcher()
{
    cout << "Destroying LecturerResearcher" << endl;
}

string LecturerResearcher::classname() const
{
    return "LecturerResearcher";
}

double LecturerResearcher::researchpercentage() const
{
    return m_researchperc;
}
```
Se tentiamo di compilare e utilizzare questo codice sembra che tutto funzioni correttamente. Purtroppo però quando cerchiamo di utilizzare uno dei metodi di **Employee** otteniamo un errore che ci indica un'ambiguità. Infatti, i metodi di **Employee** sono risolvibili in due modi: attraverso un percorso che passa da **Lecturer** e attraverso un percorso che passa da **Employee**.

Per risolvere la chiamata potremmo ridefinire questi metodi in **LecturerResearcher**, oppure *forzare* un percorso nel nostro codice, per esempio:

```cpp
LecturerResearcher lr{"Guglielmo", "ISIN", 1291, "CS", "OS", "Networks", 0.5};
std::cout << lr.Lecturer::institute() << std::endl;
```
Anche se il codice compila e sembra eseguirsi correttamente rimane un problema importante: in ogni istanza di **LecturerResearcher** abbiamo due **Employee** (uno dentro l'istanza di **Lecturer** e uno dentro **Researcher**). Schematicamente infatti abbiamo:

```
+---------------------+
| LecturerResearcher  |
|                     |
|+-------------------+|
|+Lecturer-----------+|
||      Employee     ||
|+-------------------+|
||                   ||
|+-------------------+|
|+-------------------+|
||Researcher--------+||
||       Employee   |||
||------------------+||
||                   ||
|+-------------------+|
|                     |
+---------------------+
```
Come risolvere il problema (detto del *dreaded diamond*)?

# Ereditarietà virtuale
Per evitare la duplicazione di *Employee* dobbiamo rendere la derivazione di tale classe fatta da *Lecturer* e *Researcher* di tipo **virtual**. In questo modo esisterà solo un'istanza di **Employee** in ogni **LecturerResearcher**:

La dichiarazione della classe **Lecturer** va modificata come segue:
```cpp
(...)
class Lecturer : public virtual Employee
{
(...)
};
```
mentre quella di **Reseracher** diventerà:

```cpp
(...)
class Researcher : public virtual Employee
{
(...)
};
```

Se proviamo a compilare nuovamente otteniamo nuovamente un errore, questa volta perché non esiste un costruttore di *default* di **Employee** (un costruttore che non richiede parametri). Il motivo è che il costruttore di **LecturerResearcher** vuole questo costruttore per poter inizializzare **Employee**... ma non ci sono già i costruttori di **Lecturer** e di **Researcher** che chiamano il costruttore di **Employee**?

Putroppo nella nuova situazione (in **LecturerResearcher**) no! Consideriamo innanzitutto la situazione che si è venuta a creare con la derivazione *virtual*. In memoria, per ogni istanza di **LecturerResearcher** abbiamo la seguente situazione:
```
+---------------------+                           
| LecturerResearcher  |                           
|                     |     -                     
|+-------------------+|                           
||Lecturer           ||                           
||                   ||                           
||                   ||                           
||                   ||                          -
|+-------------------+|                           
|+-------------------+|                           
||Researcher         ||                           
||                   ||                           
||                   ||                           
||                   ||                           
|+-------------------+|                           
|+-------------------+|                           
||     Employee      ||                           
|+-------------------+|                           
+---------------------+                           
```
Come vediamo esiste un solo *oggetto* di tipo **Employee**. La domanda è: quando inizializziamo questo oggetto? Quando istanziamo un **Lecturer** o un **Researcher** è ovvio che l'operazione avviene prima del costruttore di queste classi (e infatti abbiamo una chiamata esplicita al costruttore di **Employee** in entrambe le classi). Per **LecturerResearcher** il problema è che non possiamo chiedere sia a **Lecturer** che a **Researcher** di inizializzare lo stesso oggetto. In questo caso le due chiamate al costruttore di **Employee** vengono ignorate, e sta al costruttore di **LecturerResearcher** intervenire. Il compilatore cerca già di fare questa inizializzazione, ma attraverso il costruttore di *default* di **Employee**, che purtroppo non è più disponibile (visto che abbiamo definito un altro costruttore). Per risolvere il problema dobbiamo quindi richiamare esplicitamente il costruttore nella init-list di **LecturerResearcher**:

```cpp
LecturerResearcher::LecturerResearcher(
    std::string name, std::string institute, int nr,
    std::string studies, std::string course,
    std::string researcharea, double research_perc)
    : Employee{name, institute, nr},
    Lecturer{name, institute, nr, studies, course},
    Researcher{name, institute, nr, researcharea},
    m_researchperc{research_perc}
{
    cout << "Costructing LecturerResearcher" << endl;
}
```

# Cast

## static_cast

## dynamic_cast

## const_cast