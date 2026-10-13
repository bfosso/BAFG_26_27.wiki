# Banche Dati

1. [Introduzione alla struttura delle entry GenBank e ENA](#introduzione-alla-struttura-delle-entry-genbank-e-ena)
2. [Sistema di retrieval](#sistemi-di-retrieval)

##  Introduzione alla struttura delle entry GenBank e ENA
Uno dei principali compiti affidati alla Bioinformatica è archiviare le informazioni, sotto forma di dati, in apposite 
*Banche Dati* o _Database_ in modo da potervi accedere con opportuni programmi d'interrogazione (retrieval).  

Definizione: **Un Database (Base di Dati) è un sistema di archiviazione di dati organizzati per consentirne una 
facile consultazione.**   
**Possiamo, inoltre, definirlo come un insieme di dati tra loro correlati, memorizzati su un supporto di memoria di massa
che possono essere manipolati da programmi chiamati _Database Management System (DBMS)_.**

Consideriamo ora le banche dati di *sequenze nucleotidiche*. La vita di una entry inizia non appena un ricercatore 
ottiene una sequenza e ne richiede l’archiviazione nella banca dati.  
Questo normalmente viene fatto con dei sistemi automatici di sottomissione che ne guidano le varie fasi 
(vedi ad esempio [*“How to: Submit sequence data to NCBI”*:](https://www.ncbi.nlm.nih.gov/guide/howto/submit-sequence-data/)).  

Ogni entry, prima di essere archiviata, riceve un codice d’identificazione univoco, detto **accession number**.  
Le tre banche dati di sequenze nucleotidiche originariamente create (la banca dati europea **EMBL** (1981), 
l’americana **GENBANK** (1982) e la giapponese **DDBJ** (1986)) contengono attualmente esattamente gli stessi dati, 
grazie all' **International Nucleotide Sequence Database Collaboration** (**INSDC 1992** [PMID: 29190397](https://pubmed.ncbi.nlm.nih.gov/29190397/)).  

Come si può osservare dal confronto di una stessa entry in formato 
*([GenBank](https://www.ncbi.nlm.nih.gov/nucleotide/4884045))* e in formato *([EMBL](https://www.ebi.ac.uk/ena/browser/view/AJ009673))*, la differenza di formato è costituita principalmente
dal nome degli identificativi dei diversi campi.  
La parte più importante della entry è la cosiddetta **Feature Table** che riporta le proprietà di specifiche regioni 
contenute all’interno della entry (ad es. la localizzazione di una sequenza codificante, ecc.).  
Da notare i riferimenti crociati con altre banche dati (bibliografiche come Medline, proteiche o nucleotidiche).  

### Esercizio 1: scaricare il file utilizzando il seguente [LINK](https://drive.google.com/open?id=1QHFJoZXIZp0OgWflGrcLEaKJIdXwTRmMK_tmW_YVihI)
Immagina di aver prodotto una sequenza di un mRNA umano di un gene di tuo interesse e di doverla sottomettere a GenBank.  
Avendo presente il formato di una entry GenBank completa i campi di questa ENTRY1 con “punto interrogativo” in modo che i dati siano coerenti e biologicamente corretti.
 
## Sistemi di retrieval
Utilizzeremo il sistema di retrieval **ENTREZ** per l’interrogazione delle Banche Dati ospitate presso l'**NCBI**.  

Il sistema permette di combinare i criteri di ricerca utilizzando gli operatori logici l’intersezione (**AND**), 
l’unione (**OR**) o l’esclusione (**NOT**).  

Riferiremo le nostre ricerche a un particolare esempio, la **Citocromo C ossidasi**, 
che come saprete, è un complesso multimerico localizzato nella membrana mitocondriale interna, 
partecipante al trasporto degli elettroni nella catena respiratoria mitocondriale.  
Essa è costituita da **13 peptidi** di cui **3** codificati dal **genoma mitocondriale** e **10** dal **genoma nucleare**.  
  
L’obiettivo dell’esercitazione è quello di selezionare i geni e le proteine corrispondenti alla **sub-unità 4 umana** 
utilizzando il sistema d' interrogazione **ENTREZ**.  
 
__Nota preliminare__: ricordate che le virgolette consentono di delimitare più parole da ricercare insieme e che più 
operatori logici possono essere utilizzati in una stessa ricerca usando le parentesi tonde come in un’espressione 
matematica.  
  
1.	Collegati al sito [https://www.ncbi.nlm.nih.gov/](https://www.ncbi.nlm.nih.gov/);   
2.	Nel menù a tendina accanto alla casella di ricerca seleziona **Nucleotide**;  
  

3. Richiedi la sequenza nucleotidica desiderata attraverso l’uso del seguente termine di ricerca: `"cytochrome c oxidase"`;  
    <details><summary></summary>
    <p>
    <b>1.446.882</b>
    </p>
    </details>

4. Prova a inserire degli errori nella nomenclatura (es: `"cytochrome c oxydase"` oppure `"cytocrome c oxidase"`). Nota le differenze nel risultato e prova a dedurne il motivo;  
    <details><summary></summary>
    <p>
    `"cytochrome c oxydase"` <b>297</b>
    </p>
    <p>  
    `"cytocrome c oxidase"` <b>220</b>
    </p>
    </details>   

5. Restringiamo la selezione richiedendo solo le sequenze nucleotidiche della subunità 4. Utilizzeremo l'operatore logico **AND**;  
    a.	`"cytochrome c oxidase" AND "subunit 4"`  
        <details><summary></summary>
        <p>
        <b>7.845</b>
        </p>
        </details>   

6.	Puoi aumentare il numero di sequenze per la cytocrome c oxidase anche utilizzando l'operatore logico **OR** e i diversi modi con i quali è possibile indicare la subutità 4 (i.e. "subunit iv", “cox4”):  
    a.	`"cytochrome c oxidase" AND ("subunit 4" OR "subunit iv" OR "cox4")`
    <details><summary></summary>
    <p>
    <b>11.069</b>
    </p>
    </details>
     
7.	Se siamo interessati a restringere le ricerche a una specifica specie, ad esempio solo alle sequenze “umane”, possiamo modificare le opzioni note come **Limits** che trovate in alto a sinistra della pagina contenente la vostra ricerca. Se non è già presente `Homo sapiens` clicchiamo su **customize** e scriviamo “Homo sapiens” nel menù che si aprirà.  
    Infine clicchiamo su “add”. In questo modo otterremo tutte le sequenze nucleotidiche specifiche dell’uomo.  
    <details><summary></summary>
    <p>
    <b>94</b>
    </p>
    </details>

**Prima di procedere al prossimo punto cliccare su “clear” per eliminare i limiti imposti precedentemente.**  

8.	Alternativamente possiamo sfruttare uno strumento più potente per selezionare le sole sequenze cox4 umane selezionando l’opzione **Advanced**: 
    a.	Nel primo campo di ricerca aggiungere la ricerca `""cytochrome c oxidase" AND ("subunit 4" OR "subunit iv" OR "cox4")"`;  
    b.	Selezionare l’operatore **AND**;  
    c.	Selezionare il field `organism` e scrivere “Homo sapiens”.  

    ![advanced](advanced.jpg)   
        <details><summary></summary>
        <p>
        <b>94</b>
        </p>
        </details>
    
9.	 Scorrendo le sequenze potremmo notare che alcune corrispondono a **Pseudogeni**. Escludi le sequenze nucleotidiche annotate come "pseudogene" selezionando le sequenze attraverso la chiave `Pseudogene`:  
    a.	Ritorna su Advanced e interseca la query **#?** (derivata dalla ricerca precedente) con la query **#?** (corrispondente all’ultima ricerca) questa volta utilizzando l’operatore **NOT**: #? NOT #?   
    NB: Il numero di sequenze trovate si è ridotto.   
    
<details>
  <summary></summary>
    <p>
    <b>82</b>
    </p>
</details>
    
10.	Ottenute le nostre sequenze possiamo selezionare la sequenza che interessa (es: **AF017115**) e visualizzare le informazioni contenute nella entry.  
  

 
## Esercizio 1. 
Utilizzando ENTREZ prova a selezionare la entry relativa all’**mRNA** per la proteina **p53** di cane.  
Suggerimenti: 
- Il simbolo ufficiale del gene è `tp53`;  
- il nome scientifico è `Canis familiaris`;
- Determinate la lunghezza del trascritto, della regione codificante, del 5’ UTR e del 3’ UTR.  

Esaminando la entry selezionata dovete:  
1. Individuare la proteina associata?  
2. Qual è il suo accession number?  
3. Quanto è lunga la proteina?  
4. Osservando la **Feature Table** cosa potete annotare?  


# Letture consigliate 
- Valle G. et al. Introduzione alla Bioinformatica (Zanichelli Ed.)   
- Citterich M. et al. Fondamenti di Bioinformatica (Zanichelli Ed.)  


[Ricerca bibliografica nella banca dati PubMed ](https://github.com/bfosso/BAFG_26_27/wiki/pubmed)                           

[Programma Esercitazioni](https://github.com/bfosso/BAFG_26_27/wiki/Programma)