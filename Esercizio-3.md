# MultiThreading 
## Esercizio 3:
Grazie a questo esercizio ho imparato:
- cos'è la funzione **wait()**;
- cos'è le funzioni **notify()** e **notifyAll()**;
- cos'è una variabile **enum**.

### La funzione wait()
La funzione **wait()** fa in modo che il thread corrente abbandoni il monitor mettendosi in attesa finché qualche altro thread non richiama la funzione **notify()** o **notifiAll()**. È un metodo bloccante quindi solleva l'eccezione InterruptedException.

### Le funzioni notify() e notifyAll()
La funzione **notify()** richiama dallo stato di pausa il primo thread che ha richiamato la funzione **wait()** nel monitor.

Invece la funzione **notifyAll()** richiama dalla pausa tutti i thread che hanno chiamato **wait()** nel monitor.

### Le variabili enum
Le variabili di tipo **enum** o **enumerative** sono variabili che possono assumere soltanto i valori compresi tra i valori elencati nella sua dichiarazione.

Questo tipo di variabile serve a rappresentare insiemi ristretti di di valori.

E' possibile usare delle stringhe per rappresentare i valori possibili, e ad ogni stringa sarà assegnato un numero che la identifica; come nel caso dei Filosofi a Cena, in cui ogni azione che può svolgere un filosofo è rappresentata da una stringa, identificata da un numero. 
Infatti la variabile assume il valore del numero a cui è assegnata la stringa e non quello della stringa stessa.
