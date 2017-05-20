# MultiThreading 
## Esercizio 1:
Grazie a questo esercizio ho imparato:
- cos'è un **Thread**;
- come **dichiarare** e **creare** un Thread;
- a eseguire **operazioni** su un Thread;
- come creare dei **numeri casuali** compresi tra 2 estremi in java;

### Cos'è un thread
Un thread è una divisione di un programma in sottoprogrammi che possono essere eseguiti contemporaneamente al programma principale.

### Dichiarare e creare un thread
Per dichiarare e creare un thread è necessaria una classe implementata runnable e il frammento di codice che permette di fare ciò è:
<i>Thread nomeThread = new Thread (new Classe(parametri));</i>

### Eseguire operazioni su un thread
Si possono eseguire diverse operazioni con un thread:
- Avviare un thread:
per avviare un thread è necessario scrivere <i>nomeThread.start()</i>, eseguita questa istruzione il thread eseguirà le istruzioni presenti nel run();
- Aspettare che un thread finisca la sua esecuzione:
per mettere in attesa il programma principale è necessaria l'istruzione <i>nomeThread.join()</i>, questa fa in modo che il programma attenda finché il thread non conclude tutte le sue istruzioni, prima di procedere con l'esecuzione del programma;
- Bloccare l'esecuzione di un thread:
per interrompere un thread prematuramente è necessaria l'istruzione <i>nomeThread.interrupt()</i>, questa istruzione ferma l'esecuzione del thread istantaneamente;
- Interrompere temporaneamente un thread:
per mettere in pausa un thread si usa l'istruzione <i>TimeUnit.MILLISECONDS.sleep(tempo);</i> essa infatti blocca l'esecuzione del thread per il tempo tra le parentesi, il tempo deve essere espresso in millisecondi;

### Creare dei numeri casuali compresi tra 2 estremi in java
Per generare numeri casuali è necessario importare la classe Random.
Per creare numeri casuali servono le istruzioni:
<p><i>Random rand = new Random();
<p>int j = nMin;
<p>int n = nMax-j;
<p>int v = rand.nextInt(n)+j;</i>
grazie a queste istruzioni il programma creerà un numero casuale in <i>v</i> compreso tra <i>j</i> e <i>n</i>.

## Risultato dell'esercizio 1
![Esecuzione del programma](https://github.com/Luca-Ronca-JCMaxwell-4BI/MultiThreading/blob/master/Run.JPG)