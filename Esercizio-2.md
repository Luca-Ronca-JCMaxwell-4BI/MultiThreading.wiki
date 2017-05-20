# MultiThreading 
## Esercizio 2:
Grazie a questo esercizio ho imparato:
- cos'è e come funziona un **Moitor**;
- la differenza tra metodi **synchronized** e non **synchronyzed**;

### Cos'è un Monitor
Un **Monitor** è un oggetto capace di controllare l'interazione tra vari Thread ed è anche in grado di condividere risorse con essi.

### Metodi synchronized
I metodi **synchronized** sono metodi, appartenenti alla classe del Monitor, che gestiscono l'interazione tra i Thread mettendo a disposizione le risorse del Monitor senza che si verifichino conflitti.

## Risultato dell'esercizio 2
E' possibile notare che questa variante può stampare 2 diversi Punteggi, **PunteggioSync** (calcolato con un metodo synchronized) e **PunteggioNoSync** (calcolato con un metodo non synchronized).

![Esecuzione del programma con metodo synchronized](https://github.com/Luca-Ronca-JCMaxwell-4BI/MultiThreading/blob/master/Run-2%20Sync.JPG)


I risultati sono diversi in quanto nel **metodo synchronized** non si sono verificati conflitti tra i Thread, riuscendo  a calcolare il esattamente il numero di volte in cui il Thread "TAC" è stato stampato prima di "TOE"; 

![Esecuzione del programma con metodo non synchronized](https://github.com/Luca-Ronca-JCMaxwell-4BI/MultiThreading/blob/master/Run-2%20NoSync.JPG)

Mentre nel caso del **metodo non Synchronized** il risultato è errato, perché mentre i Thread cercavano di accedere al metodo sono entrati in conflitto, provocando errori.