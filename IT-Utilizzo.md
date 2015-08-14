# Introduzione

Il programma ha la funzione di leggere una tabella html posta nel file input.txt (posizionato nella stessa cartella dell'eseguibile), analizzarla e recuperare tutti i dati presenti in essa. I dati recuperati vengono poi scritti in un file (CleanData.txt) che da la possibilità di osservare e controllare i dati recuperati. Infine dopo aver fatto definire un nuovo layout per la tabella, il programma genera la nuova tabella ("pulita") con il nuovo layout. La tabella generata viene salvata sul file output.html (così da poter subito vedere il risultato ottenuto).

---

# L'inizio dell'analisi

Il programma prima di iniziare l'analisi del file input.txt chiede un punto di inizio da cui partire.  Trattandosi di tabelle probabilmente il punto di inizio sarà il tag `<table>` tuttavia se all'interno della tabella è presente un tag `<tbody>` è consigliabile utilizzare quest'ultimo come inizio (**Nota:** questo potrebbe causare la mancata lettura del vecchio layout di tabella). 
Qualora mancasse uno di questi tag, il programma accetta anche tag non predefiniti, tuttavia questi hanno una limitazione, ovvero devono essere generici. Mentre `<table>` e `<tbody>` possono essere seguiti da delle proprietà come per esempio una classe come per esempio: `<table class="test">...</table>`, il tag personalizzato non deve avere alcuna specifica altrimenti il programma non riuscirà a trovare il corrispondente tag di chiusura.   
**Nota:** il programma accetta solo i tag senza `< >`.

---

# Diversi tipi di lettura/analisi

Il programma prevede due tipi di lettura dei dati della tabella: la lettura **classica** che preserva l'intero contenuto delle caselle della tabella (mantiene link, immagini...), mentre la lettura **pulita** legge unicamente il testo all'interno della tabella perdendo così ogni tipo di tag html (**Nota:** link, immagini... vengono eliminati!).
Il programma prima di procedere alla lettura dei dati chiederà sempre come procedere: alla risposta "yes" il programma utilizzerà la lettura **pulita**, alla risposta "no" utilizzerà la lettura **classica**.     
Durante la lettura possono verificarsi degli errori ed è quindi consigliato dare una veloce lettura ai log di lettura (struttura esempio: `123- **DATA** Elements: 4`).     
Se si verificano errori, il programma vicino al numero della riga che non è riuscito a leggere specificherà l'errore verificatosi.   

---

# Definire un nuovo layout di tabella

La parte più delicata dell'esecuzione del programma è la definizione di un nuovo layout che contenga i vecchi dati.  
Il programma prima di chiedere il nuovo layout informa l'utente del vecchio layout della tabella. Tutti i nomi delle colonne della tabella saranno scritti su una riga come la seguente: `Current Layout: -Nome- -Corso- -Data- -Relatori- -Tesi- `.   
I trattini che precedono o seguo i nomi non fanno parte di essi ma hanno la unica funzione di indicare l'inizio e la fine dei vari elementi.    
    
La definizione del nuovo layout si compone di un unica riga scritta dall'utente che viene analizzata e poi usata per creare la nuova tabella.   
La definizione di ogni singola colonna è altamente personalizzabile.   

**Nota: la definizione del novo layout e' case sensitive**

### Definizione di una colonna:   

Ogni definizione si compone di un nome della colonna, seguito dal contenuto da inserire ed infine dal simbolo `|` (barra orizzontale) che indica il termine della definizione. La barra orizzontale non deve apparire da nessuna altra parte se non al termine della definizione di una colonna perche' questa indica al programma il termine di quest'ultima!

Un esempio di definizione potrebbe essere: `Persone=Nome|`.   
      
In questo esempio:   
 * `Persone` indica nome della colonna che si vuole creare   
 * `=` indica che è terminato il nome e che a seguire c'è una lista di contenuti da inserire   
 * `Nome` indica che si è intenzionati a legare il contenuto della vecchia colonna Nome alla nuova colonna chiamata Persone    
 * `|` indica che è terminata la definizione della colonna Persone    
    
Il risultato di questo esempio sarà un nuova tabella composta da un unica colonna (Persone) nella quale vi saranno presente tutte le caselle che facevano parte della colonna Nome.


### Tipi di contenuto:   
   
Il programma supporta tre tipi di contenuto:
 * Nomi di colonne della vecchia tabella, collega il contenuto di una vecchia colonna a una nuova
 * Testo, inserisce del testo in ciascuna casella di una colonna
 * `*none`, è un attributo che non può essere usato insieme ad altri; la sua funzione è quella di generare una colonna completamente vuota (eccetto per il nome)
    
Tutti i contenuti (escluso `*none`) possono essere utilizzati un numero indefinito di volte per ciascuna colonna, per poter utilizzare più contenuti in un unica colonna si devo usare dei `+` per poter legare il tutto.   
Ad esempio se con i dati in nostro possesso volessimo create una tabella con tre colonne in cui nella prima si trova `<Nome> ha frequentato il corso: <Corso>`, nella seconda la data ed infine un ultima colonna vuota dovremmo utilizzare una definizione del tipo:   
`Persona=Nome+" ha frequentato il corso: "+Corso|Data=Data|Vuota=*none|`  
   
In questo esempio: 
 * `Persona` indica il nome della prima colonna
 * `=` indica che è terminato il nome e che a seguire c'è una lista di contenuti da inserire
 * `Nome` indica che si è intenzionati a legare il contenuto della vecchia colonna Nome alla nuova colonna chiamata Persone  
 *  `"` indicano l'apertura e chiusura di un testo (contenuto al loro interno) che viene inserito così com'è nelle varie caselle della colonna Persona
 * `Corso` indica che si è intenzionati a legare il contenuto della vecchia colonna Corso alla nuova colonna chiamata Persone  
 * `|` indica che è terminata la definizione della colonna Persone   
 * `Data` indica nome della seconda colonna che si vuole creare   
 * `=` indica che è terminato il nome e che a seguire c'è una lista di contenuti da inserire   
 * `Data` indica che si è intenzionati a legare il contenuto della vecchia colonna Data alla nuova colonna chiamata Data    
 * `|` indica che è terminata la definizione della colonna Data
 * `Vuota` indica nome della terza colonna che si vuole creare   
 * `=` indica che è terminato il nome e che a seguire c'è una lista di contenuti da inserire   
 * `*none` indica che tutte le caselle di questa colonna saranno vuote
 * `|` indica che è terminata la definizione della colonna Vuota     
   
### Informazioni generali sul layout: 
  
 * **La definizione del layout e' case sensitive!** 
 * tutti gli elementi definiti come contenuto di un colonna vengono utilizzati nello stesso ordine in cui sono stati scritti
 * **non può** contenere spazi fatta esclusione per gli spazi contenuti nei nomi delle colonne del vecchio layout e in un testo 
 * **non può** non contenere `|` e `+` (il + è necessario se vi sono più elementi)
 * **non** vi è alcun limite al numero di elementi che compongono il contenuto di una colonna
 * **non** vi è alcun limite al numero di colonne che compongono la tabella
 * **i nomi o testi** non possono assolutamente contenere `|` e `+`
    
---
   
# Fasi finali
   
Una volta inserito il tuo layout il programma creerà un nuovo file denominato output.html che contiene la tua nuova tabella.   
    
**E' consigliato controllare sempre l'integrità dei dati controllando il file CleanData.txt così da essere sicuri che non vi sono sbagli**