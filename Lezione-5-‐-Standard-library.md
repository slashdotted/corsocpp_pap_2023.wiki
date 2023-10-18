## Containers

Nella libreria standard di C++ sono presenti numerose classi *container*. 

### vector
Tra le classi più utili troviamo **vector** (dichiarata nel file header **vector**). Come altre classi contenitore, **vector** è una classe *template* (generica), perciò va indicato il tipo di dato che vogliamo inserire, per esempio:

```cpp
    std::vector<int> contenitore;
```

Per aggiungere nuovi elementi in fondo al contenitore utilizziamo il metodo **push_back**:

```cpp
    // Aggiunta
    contenitore.push_back(1);
    contenitore.push_back(2);
    contenitore.push_back(3);
    contenitore.push_back(4);
    contenitore.push_back(5);
    contenitore.push_back(6);
```

Mentre per rimuovere degli elementi dobbiamo utilizzare un *iteratore*. Possiamo ottenere un iteratore per l'inizio del contenitore con il metodo **begin**. Questo iteratore può essere spostato grazie a un *overload* dell'operatore **+**. Esempio:

```cpp
    // Rimozione
    contenitore.erase(contenitore.begin());
    contenitore.erase(contenitore.begin() + 3);
```

Possiamo anche iterare sugli elementi, sia utilizzando la forma *semplice* (*for each*), sia accedendo esplicitamente agli elementi tramite un indice numerico e l'operatore **[]**:

```cpp
    // Iterare sugli elementi
    for(auto& e : contenitore) {
        e *= 2;
        std::cout << e << '\n';
    }
    // Dimensione
    std::cout << contenitore.size() << '\n';
    // Iterazione con indice
    for(auto i{0}; i < contenitore.size(); ++i) {
        std::cout << contenitore[i] << '\n';
    }
    contenitore.at(3); // accesso "sicuro"
```
Il metodo **size** ritorna la dimensione (numero di elementi). Possiamo anche utilizzare il metodo **at** per accedere ai singoli elementi: a differenza di **[]**, **at** lancia un'eccezione se l'indice non è valido.

Infine è possibile inizializzare il contenitore tramite una **initializer list** (da non confondere con la **init-list**):

```cpp
    std::vector<int> contenitore2 {1,2,3,4,5,6,7,8};
```

### list

La classe **list** implementa una lista concatenata. L'utilizzo è simile a **vector**. Esempio:

```cpp
    std::list<int> contenitore;
    // Aggiunta
    contenitore.push_back(1);
    contenitore.push_back(2);
    contenitore.push_back(3);
    contenitore.push_back(4);
    contenitore.push_back(5);
    contenitore.push_back(6);
```
L'uso degli iteratori è un po' diverso, perché dobbiamo usare la funzione **std::advance** per spostare la posizione all'interno del contenitore:

```cpp
    // Rimozione
    contenitore.erase(contenitore.begin());
    auto it{contenitore.begin()};
    std::advance(it, 3);
    contenitore.erase(it);
```

L'iterazione con *for each* è invece identica a quella di **vector**:

```cpp
    // Iterare sugli elementi
    for(auto& e : contenitore) {
        e *= 2;
        std::cout << e << '\n';
    }
```

Come per vector possiamo utilizzare **size** per conoscere il numero di elementi:
```cpp
    // Dimensione
    std::cout << contenitore.size() << '\n';
```

Infine, gli operatori supportano la dereferenziazione, che permette di accedere direttamente all'elemento:
```cpp
    auto e{*it}; // accesso agli elementi
    std::cout << e << '\n';
```

Anche **list** supporta l'inizializzazione tramite initializer list:

```cpp
    std::list<int> contenitore2 {1,2,3,4,5,6,7,8};
```

### map

La classe **map** implementa un array associativo (chiave-valore) basato su un albero (simile a **TreeMap** di Java):
```cpp
std::map<std::string,std::string> mappa;
```

L'aggiunta di un elemento viene fatta con l'operatore **[]**:

```cpp
    mappa["Corso"] = "Approfondimento Linguaggi";
```

Per verificare se un elemento (chiave) esiste nella map utilizzo il metodo **count**:

```cpp
    // Verifica se una chiave esiste:
    // SBAGLIATO:
    //if (mappa["Scuola"] != nullptr) {
    //    std::cout << "La chiave Scuola esiste\n";
    //}
    // GIUSTO:
    if (mappa.count("Scuola") == 1){
        std::cout << "La chiave Scuola esiste\n";
    }
```

Infine per rimuovere un elemento (chiave) utilizzo il metodo **erase**:

```cpp
    // Rimozione
    mappa.erase("Scuola");
```



```

## Puntatori intelligenti



## Eccezioni