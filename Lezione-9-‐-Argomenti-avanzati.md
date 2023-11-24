# friend
La visibilità dei campi o dei metodi di una classe è dichiarata attraverso **public**, **protected** e **private**. Applicando le regole dell'*information hiding* è normalmente facile differenziare tra dati o metodi *privati* e *pubblici*, ma ci sono situazioni in cui si vorrebbe mantenere qualcosa *privato* aggiungendo però delle eccezioni specifiche.

Consideriamo questa situazione:
```cpp
#include <iostream>

class Machine;

void log(const Machine&);

class Inspector {
public:
    void inspect(const Machine&);
    void spy(const Machine&);
};

class Machine {
public:
    Machine(int serialnr);
private:
    void self_test() const;
protected:
    int m_serialnr;
};

Machine::Machine(int serialnr) : m_serialnr{serialnr} {}

void Machine::self_test() const {
    std::cout << "Machine: " << m_serialnr << "... self-test\n";
}

void Inspector::inspect(const Machine& m) {
    std::cout << "Inspect Serial nr:" << m.m_serialnr << '\n';
    m.self_test();
}

void Inspector::spy(const Machine& m) {
    std::cout << "Spy Serial nr:" << m.m_serialnr << '\n';
    m.self_test();
}

void log(const Machine& m) {
    std::cout << "Log Serial nr:" << m.m_serialnr << '\n';
    m.self_test();
}

int main() {
    Machine m{12345};
    Inspector i;
    i.inspect(m);
    log(m);
}
```

La classe **Machine** contiene un campo *protected* **m_serialnr** e un metodo *private* **self_test** che vorremmo poter utilizzare dall'esterno, in particolare dai metodi della class **Inspector** e dalla funzione **log**. È ovvio che rendere il campo e il metodo *public* risolverebbe il problema, ma non per forza è una soluzione attuabile (dipende dal contesto e dall'informazione).

In Java il livello predefinito di accessibilità è **package private**: un campo o un metodo sono accessibili a tutte le classi nello stesso package. In C++ non esiste il concetto di package, perciò dobbiamo affidarci a un'altra soluzione: **friend**.

Attraverso la parola chiave **friend** è possibile dichiara quali classi, metodi o funzioni avranno la possibilità di aggirare i vincoli di visibilità della classe (in particolare **private** e **protected**).

Vediamo come utilizzare **friend** modificando la classe **Machine**:

```cpp
class Machine {
    // Rendo la classe Machine accessibile da qualsiasi metodo di Inspector
    friend class Inspector;

    // Rendo la classe Machine accessibile a un metodo specifico di Inspector
    friend void Inspector::inspect(const Machine&);

    // Rendo la classe Machine accessibile a una funzione
    friend void log(const Machine&);
public:
    Machine(int serialnr);
private:
    void self_test() const;
protected:
    int m_serialnr;
};
```
Nella classe in cui voglio permettere l'accesso dichiaro le classi, i metodi o le funzioni che voglio abilitare (con la *signature* corrispondente).