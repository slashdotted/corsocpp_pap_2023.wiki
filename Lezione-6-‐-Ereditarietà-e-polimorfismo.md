# Ereditarietà

Vogliamo riprodurre la seguente gerarchia di classi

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


# Binding 