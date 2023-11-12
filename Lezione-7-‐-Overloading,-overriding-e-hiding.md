# Overloading

Quando una funzione o un metodo viene ridefinito con lo stesso nome e parametri diversi abbiamo quello che è chiamato **overloading**. Per esempio:

```cpp
class Example {
public:
    void f(double x)
    {
        cout << "f(double x)" << endl;
    }
    void f(int x)
    {
        cout << "f(int x)" << endl;
    }
};
```
Il metodo **f** ha due varianti (*overload*): una che accetta un parametro di tipo **double** e una che accetta un parametro di tipo **int**. In base al valore utilizzato per la chiamata, il compilatore sceglierà l'implementazione più corretta.

# Overriding

L'overriding è la sovrascrittura di un metodo polimorfico (*virtual*) in una classe derivata. È possibile fare l'override solo dei metodi polimorfici. Per indicare un override è utile usare il suffisso **override**. Esempio:

```cpp
class Base {
public:
    virtual void f(double x)
    {
        cout << "Base::f(double x)" << endl;
    }
};

class Derived : public Base {
public:
    void f(double x) override
    {
        cout << "Derived::f(double x)" << endl;
    }
};
```

Grazie al polimorfismo, la risoluzione di **f** viene fatta a runtime (**binding dinamico**). Se togliessimo **virtual** dal metodo **f** nella classe **Base** il suffisso **override** nella classe **Derived** produrrebbe un errore.

# Hiding
A differenza di linguaggi come Java, non è possibile fare l'overloading di un metodo di una classe base all'interno di una classe derivata.
Esempio:

```cpp
#include <iostream>
using namespace std;
class Base {
public:
    virtual void f(double x)
    {
        cout << "Base::f(double x)" << endl;
    }
};

class Derived : public Base {
public:
    // Queste 2 versioni di f nascondono quelle di Base

    void f()
    {
        cout << "Derived::f()" << endl;
    }

    void f(int x)
    {
        cout << "Derived::f(int x)" << endl;
    }
};
```
In questo codice le due varianti di **f** (overload) della classe **Derived**, nascondono quella della classe **Base**. Questa situazione porta a usare **f(int)** anche quando il parametro è di tipo **double** (se stiamo utilizzando un'istanza di derived) e prende il nome di *hiding*.

Per risolvere questa situazione ho diverse possibilità. La prima è quella di ridefinire **f** in **Derived**, delegando l'implementazione a quella di **Base**:

```cpp
class Derived : public Base {
public:
    void f(double x) {
       Base::f(x);
    }

    void f()
    {
        cout << "Derived::f()" << endl;
    }

    void f(int x)
    {
        cout << "Derived::f(int x)" << endl;
    }
};
```
La seconda possibilità è *forzare* l'utilizzo dell'implementazione di **Base**, per esempio:
```cpp
  Derived d;
  d.Base::f(3.14); 
```

La terza possibilità è quella di *importare* il simbolo **f** da **Base** in **Derived**, attraverso l'uso di **using**:
```cpp
class Derived : public Base {
public:
    using Base::f;
    void f()
    {
        cout << "Derived::f()" << endl;
    }

    void f(int x)
    {
        cout << "Derived::f(int x)" << endl;
    }
};
``