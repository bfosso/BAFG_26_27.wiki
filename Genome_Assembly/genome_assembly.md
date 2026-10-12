GENOME ASSEMBLY
====

- [Introduzione](#introduzione)
- [APPROCCI BIOINFORMATICI PER L’ASSEMBLAGGIO DELLE SHORT READ: I GRAFI DI DE BRUIJN](#approcci-bioinformatici-per-lassemblaggio-delle-short-reads-i-grafi-di-de-bruijn)
  - [SPAdes](#spades)
- [APPROCCI BIOINFORMATICI PER L’ASSEMBLAGGIO DELLE LONG READS](#approcci-bioinformatici-per-lassemblaggio-delle-long-reads-repeat-graph)
- [VALUTAZIONE DELL’ASSEMBLAGGIO OTTENUTO](#valutazione-dellassemblaggio-ottenuto)
- [SCOPO DELL'ESERCITAZIONE 1](#scopo-dellesercitazione-1)
    * [Valutazione preliminare della qualità delle sequenze e trimming](#valutazione-preliminare-della-qualit-delle-sequenze-e-trimming)  
    * [SPAdes](#spades)
        * [Meccanismo di funzionamento di SPAdes](#meccanismo-di-funzionamento-di-spadeshttpswwwncbinlmnihgovpmcarticlespmc3342519po138889)
        * [Applicazione di SPAdes](#applicazione-di-spades)
    * [Annotazione funzionale del Genoma](#annotazione-funzionale-del-genoma)
- [SCOPO DELL'ESERCITAZIONE 2](#scopo-dellesercitazione-2)
    * [Assemblaggio di un Genoma Batterico utilizzando Short e Long Reads](#assemblaggio-di-un-genoma-batterico-utilizzando-short-e-long-reads)
    * [Assemblaggio di un Genoma Batterico utilizzando Long Reads](#assemblaggio-di-un-genoma-batterico-utilizzando-long-reads)

    

## INTRODUZIONE
Il sequenziamento di un genoma segue principalmente quattro fasi:  
1. **Isolamento del genoma d' interesse**. La qualità del DNA di partenza influenza profondamente il processo di sequenziamento e assemblaggio del genoma. La qualità del DNA di partenza si misura in termini di **Purezza** e **Integrità strutturale**.  
    * **Purezza**: l’utilizzo di una procedura di estrazione del DNA non appropriata per la matrice di partenza può portare alla presenza di contaminanti come *polisaccaridi*, *proteoglicani*, *proteine*, *metaboliti*, *pigmenti*, etc. Questi influenzano negativamente le procedure di preparazione delle librerie soprattutto per gli approcci PCR-free (**PacBio** e **Nanopore**) e **Mate-Pair** e riducono l’efficienza gli approcci che prevedono passaggi di amplificazione in PCR.  
    * **Integrità strutturale**: la presenza di *fenoli*, *etanolo* e *Sali* (e.g. EDTA) possono danneggiare il DNA. Una inappropriata conservazione del DNA a -20°C in acqua favorisce la degradazione per idrolisi. L’utilizzo di buffer per la conservazione a pH inadeguato favoriscono la formazione di nick.  
2. **Frammentazione del DNA**: La frammentazione può essere ottenuta per *sonicazione*, *nebulizzazione* o *taglio enzimatico*. E’ un passaggio fondamentale perché il DNA presente nelle cellule deve essere frammentato nel modo più casuale possibile al fine di leggere ogni nucleotide ogni nucleotide del genoma ottenendone la migliore rappresentazione;  
3. **Sequenziamento**. La profondità del sequenziamento influenza profondamente la qualità di un assemblaggio. Si utilizza il concetto di **coverage** per indicare che il numero medio di volte che una base del genoma viene osservata. Quindi una stima della dimensione del genoma è fondamentale per settare adeguatamente i parametri di sequenziamento.  
4. **Analisi Bioinformatica e assemblaggio del genoma**.  

Con il termine **assemblaggio** intendiamo l’operazione di ricostruzione della sequenza completa delle molecole di DNA (cromosomi, organelli e plasmidi) presenti in una cellula.  
Tecnicamente l’operazione consiste nella concatenazione delle read ottenute con il sequenziamento al fine di ottenere dei contigui (**contig** in inglese) di dimensione maggiore.  
Due approcci di sequenziamento e assemblaggio del genoma sono stati sviluppati nel corso degli ultimi 20 anni, il **“Clone by Clone”** e il **“Whole Genome Sequencing (WGS)”**.  
Il WGS è oggigiorno il principale approccio utilizzato per il sequenziamento dei genomi, soprattutto con l’avvento delle tecnologie di sequenziamento di nuova generazione (**Next Generation Sequencing, NGS** o **High Throughput Sequencing, HTS**).  
Nel corso dell’ultimo decennio sono state sviluppate diverse tecnologie per il sequenziamento degli acidi nucleici, distinte in tecnologie di seconda e terza generazione (Buermans and den Dunnen, 2014):  
    *	**II generazione**: **Roche 454** (Dismessa nel 2016), **SOLiD** e **Illumina**;  
    *	**III generazione**: **Pacific Biosciences (PacBIO)** e **Oxford Nanopore Technologies (ONT)**.  
____
Per questa esercitazione utilizzeremo delle sequenze prodotte utilizzando la tecnologia [Illumina](https://www.illumina.com) e quella [Nanopore](https://nanoporetech.com).  
____

## APPROCCI BIOINFORMATICI PER L’ASSEMBLAGGIO DELLE SHORT READS: I GRAFI DI DE BRUIJN
I programmi che permettono di assemblare le WGS read utilizzano l’approccio basato sulla costruzione e la successiva risoluzione dei [**grafi di de Bruijn**](https://en.wikipedia.org/wiki/De_Bruijn_graph).  
In parole semplici, un grafo di de Brujin descrive le sovrapposizioni di stringe di simboli.  
Nel nostro caso le stringhe dei simboli sono costituite da sequenze di nucleotidi di una determinata lunghezza, dette **k-mer**, dove il **k** indica la lunghezza della parola.  
I k-mer vengono ottenuti a partire dalle read di sequenziamento. Nella **Figura 3** e **Figura 4** sono mostrati i grafi di de Bruijn generati a partire da due sequenza di 17 nucleotidi suddivise in k-mer lunghi 7 (7mer).  
In particolare, la Figura 3 rappresenta un grafo per un set di k-mer che non contengono alcuna ripetizione, mentre la Figura 4, rappresenta il un grafo contente un k-mer ripetuto.  
![kmer](kmer7.png)  
***FIGURA 3: GRAFO DI DE BRUIJN IN UNA SEQUENZA CHE NON CONTIENE K-MER RIPETUTI.** [REF](HTTP://WWW.HOMOLOG.US/TUTORIALS/INDEX.PHP?P=2.1&S=1)*  

![kmer2](kmer7_1.png)  
***FIGURA 4: GRAFO DI DE BRUIJN IN UNA SEQUENZA CHE CONTIENE K-MER RIPETUTI.** [REF](HTTP://WWW.HOMOLOG.US/TUTORIALS/INDEX.PHP?P=2.1&S=1)*  

In un grafo di de Bruijn i k-mer rappresentano gli archi che connettono due vertici **V<sub>a</sub>** e **V<sub>b</sub>**, dove **V<sub>a</sub>** sia prefisso di **V<sub>b</sub>** (tolta la prima base) o **V<sub>b</sub>** sia suffisso di **V<sub>a</sub>** (tolta l’ultima base).  
Il vantaggio di questo approccio consta nel fatto di non dover calcolare la similarità tra tutte le coppie di sequenze prodotte con un approccio di sequenziamento massivo.  
Per ciascun nodo possiamo definire due proprietà:  
- **indegree** numero di nodi (vertici del grafico) che precedo il nodo in esame;  
- **outdegree** numero di nodi seguono il nodo di interesse.  

Questo ci permette di definire un nodo come **HUB** se il valore di _indegree_ o di _outdegree_ sono **diversi** da 1.  
Un path (percorso) compreso tra due HUB è definito come ***HUB-path*** o (***h-path***). La lunghezza dell'h-path si calcola considerando il numero di edge coperte.  
![h-path](hub_path.jpg)  
***FIGURA 5: ESEMPI DI H-PATH. [REF](https://pmc.ncbi.nlm.nih.gov/articles/PMC3342519/#s002)***


Per la risoluzione del grafo si applica un metodo definito **Percorso Euleriano**, che prevede _esattamente un passaggio per ciascun arco_.  
La presenza di regioni ripetute o errori di sequenziamento rende l'individuazione di un percorso Euleriano più complessa per cui si generalizza la definizione ammettendo percorsi per cui un arco è visitato almeno una volta.  
Gli esempi riportati nelle figure 3 e 4 mostrano una estrema semplificazione del problema, ma già la presenza di una ripetizione nella figura 4, fa si che la risoluzione del grafo (identificazione della sequenza biologica) diventi più complessa.  

![grafoA](grafoA.png)  

![grafoB](grafoB.png)  
***FIGURA 6: ESEMPIO DI GRAFO DI DE BRUIJN COMPLESSO***  

In **Figura 6** è riportato un grafo di de Bruijn più complesso, che mostra delle biforcazioni dovute a polimorfismi e/o errori (nt in rosso) e un bubble (regione rappresentata in grande in 6b). Per esempio la risoluzione del bubble in figura 6b è possibile tenendo conto del coverage dei k-mer, in pratica il numero di volte che uno specifico k-mer è osservato nelle nostre reads.  
K-mer con una bassa rappresentazione probabilmente presentano degli errori di sequenziamento. Bubble e biforcazioni si possono generare anche in presenza di regioni ripetute che rendono più complesso il processo di ricostruzione del genoma.  

La scelta della lunghezza del k-mer influenza la costruzione e la risoluzione dei grafi. Programmi di assemblaggio, come **Velvet** +([Zerbino and Birney, 2008](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2336801/)) e **SPAdes** ([Bankevich et al., 2012](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3342519/)), utilizzano un approccio a più step, in cui utilizzano k-mer di diversa lunghezza variabile (e.g. 25 – 31) e poi assemblano le read andando a utilizzare i grafi generati.   

Non ci sono regole particolari per la scelta della lunghezza dei k-mer ma possiamo assumere alcuni principi di base:
* la lunghezza dei k-mer deve essere dispari per evitare la formazione di palindromi;
    ```
        8mer: ATTCCTTA
        8mer complement: TAAGGAAT
        8mer reverse complement TAAGGAAT
    ```  
* deve essere inferiore alla lunghezza delle read, altrimenti sarà difficile osservare overlap.  

In linea generale k-mer corti aumentano la **connettività** ma (ottimo per regioni del genoma a basso coverage) ma aumentano le connessioni ambigue (regioni ripetute).  
I kmer più lunghi permettono di aumentare la specificità (ridurre il rumore durante l’assemblaggio) ma tendono a ridurre la connettività.  
___
*Parliamo di coverage del kmer (**multiplicità**): non ci si riferisce al numero di volte in cui un singolo nt viene osservato ma al numero di volte in cui uno specifico k-mer è osservato. Come abbiamo precedentemente visto quest’ultima osservazione può essere utilizzata per risolvere le bubble nei grafi di de Bruijn.*
___
[Indice](#genome-assembly)

### SPAdes
SPAdes è un algoritmo sviluppato per l’assembly dei genomi che utilizza un approccio automatico per definire i grafi di de 
Bruijn partendo da k-mer di differente lunghezza (i.e 21, 33 e 55).  
La scelta della lunghezza di K è complessa e riflette alcuni limiti degli approcci di sequenziamento:  
- **k** corti creano dei grafi più _connessi_ ma falliscono nella definizione dei regioni ricche di ripetizioni;  
- **k** più lunghi se da una parte aiutano a risolvere piccole ripetizione, dall'altra parte danno vita ad assemblaggi più frammentati perchè falliscono nel trovare sovrapposizioni tra le read, soprattutto nelle regioni a bassa copertura.  
#### [Meccanismo di funzionamento di SPAdes](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3342519/#!po=13.8889)
SPAdes applica un processo a 4 stadi:  
- **Stadio 1**: SPAdes costruisce il grado di de Bruijn utilizzando k-mer di lunghezza multipla in modo da rimuovere il rumore introdotto da read chimeriche e bubble.  
    In particolare, l'utilizzo di k-mer di diversa lunghezza permette di usare quelli più corti per caratterizzare regioni a basso coverage per ridurre la frammentazione e kmer più lunghi per regioni a elevato coverage e risolvere eventuali errori del grafo.  
    ![multiDBG](multiDBG.jpg)  
    ***FIGURA 7: ESEMPIO DI MULTI-KMER DBG. [REF](https://pmc.ncbi.nlm.nih.gov/articles/PMC3342519/#s002)***  
- **Stadio 2**: calcola la distanza esatta tra 2 k-mer nel genoma.  
    Questo approccio permette di stimare correttamente la distanza tra due k-mer indipendentemente dalla dimensione settata durante la preparazione della libreria. Si basa sul cercare 2 k-mers appartenenti a una coppia di reads PE all'interno del grafo costruito durante lo **Stage 1**. Non viene utilizzato tutto il grafo ma solo gli **hub-path**. Quello che si ottiene alla fine sono le _bikmers_ definito come {a,b|d}.  
- **Stadio 3**: Costruisce il *paired assembly graph*.  
    ![pe-graph](PE-graph.jpg)  
    ***FIGURA 8: ESEMPIO DI MULTI-KMER DBG. [REF](https://pmc.ncbi.nlm.nih.gov/articles/PMC3342519/#s002)***  
- **Stadio 4**: genera i contig.  

## APPROCCI BIOINFORMATICI PER L’ASSEMBLAGGIO DELLE LONG READS: REPEAT GRAPH
L'assemblaggio del long reads ci pone dinanzi a problematiche differenti rispetto a quelle delle short reads.  
A seconda dell'approccio di sequenziamento utilizzato, verranno analizzate sequenze che mostrano un tasso di errore generalmente 
più elevato rispetto a quello osservato con le short reads. Ciononostante, la disponibilità di sequenze più lunghe rappresenta
un vantaggio non trascurabile.  
Fondamentalmente sono disponibili approcci basati su:
 - de Brujin Graph;
 - Repeat Graph;
 - String graph.  

Per gli scopi di questa esercitazione utilizzeremo [**flye**](https://www.nature.com/articles/s41587-019-0072-8) per l'assemblaggio di read
ONT, che si basa sul principio dei Repeat Graph.  

![repeat graph](flye_repeat_graph.jpg)
***FIGURA 8: ESEMPIO DI REPEAT GRAPH. [REF](https://doi.org/10.1101/247148)*** 

## VALUTAZIONE DELL’ASSEMBLAGGIO OTTENUTO
Il risultato ottimale di un assemblaggio è costituito da una serie di contig che rappresentano in rapporto 1:1 le molecole di DNA presenti nel genoma.  
Questo goal è difficile da raggiungere per le caratteristiche intrinseche dei genomi come la presenza di regioni ripetute.  
Per descrivere un assemblaggio possiamo utilizzare:  
* la lunghezza totale combinata dei contig o degli scaffold;  
* la media e la deviazione standard della lunghezza dei contig;  
* **N50**: definisce la qualità dell’assemblaggio in termini di continuità. Operativamente si può considerare come la **mediana ponderata della lunghezza dei contig osservati**.  
    Dato un set di contig ognuno con la sua lunghezza, N50 è definito come la lunghezza minima al 50% del genoma (se nota) o dell’assemblaggio.  
    Se consideriamo 7 contig ordinati per lunghezza in modo decrescente 10, 10, 20, 30, 50, 70, 120 la dimensione totale del genoma è pari a 310.  
    Metà della lunghezza del genoma è pari a 155, per cui si raggiunge sommando 10 + 10 + 20 + 30 + 50 + 70 = 190. Ne consegue che l’ N50 è pari a 70. 
    Valori auspicabili di N50 sono nell’ordine di decine di Kbp.  
    ![N50-limitation.png](N50-limitation.png)  
    ***FIGURA 9: ESEMPIO RELATIVO AL CALCOLO DELL'N50***  

* **L50**: il numero minimo di contig la cui lunghezza è pari a N50.  
    Considerando l’esempio precedente L50 = 2.  

    
## SCOPO DELL'ESERCITAZIONE 1
Lo scopo delle esercitazioni è l'assemblaggio del genoma di ***Phoecicula Vulgatus strain MG01-03***.  
Utilizzeremo read prodotte con sequenziamento **Illumina** in modalità paired-end 2x100.  

### Valutazione preliminare della qualità delle sequenze e trimming
Prima di procedere con l' assembly delle reads ottenute occorre valutarne la qualità.  
1.	Collegatevi al server.  
2.	Attiviamo l'ambiente virtuale che sarà necessario per l' esercitazione.  
    `source /opt/miniconda3/bin/activate assembly`  
3.	Creiamo la cartella contenente i dati del genome assembly e spostiamoci al suo interno:  
    `mkdir genome_assembly_short && cd genome_assembly_short`        
4.	Eseguiamo il [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) per valutare la qualità delle sequenze:  
    `mkdir pre_trimming`   
    poi: 
    ```
    fastqc --noextract -t 2 -o pre_trimming /data/practices_data/genome_assembly/Illumina/DRR328570_*.fastq.gz
    ```  
    Scaricate i risultati del FastQC.  
5.	effettuiamo il trimming delle sequenze utilizzando il programma **sickle** \[1\]:
    
    >sickle pe -f /data/practices_data/genome_assembly/Illumina/DRR328570_1.fastq.gz \
    -r /data/practices_data/genome_assembly/Illumina/DRR328570_2.fastq.gz \
    -t sanger -o DRR328570_trimmed_1.fastq.gz -p DRR328570_trimmed_2.fastq.gz \
    -s DRR328570_trimmed_s.fastq.gz -q 25 -l 45 -g

6.	riutilizziamo il FastQC per valutare le sequenze trimmate:  
    ```
    mkdir post_trimming
    ```    
    poi:
    ```   
    fastqc --noextract -t 2 -o post_trimming /data/practices_data/genome_assembly/Illumina/*_trimmed_*.fastq.gz 
    ```    
    Scaricate i risultati del FastQC.  

    
#### Applicazione di SPAdes

1. Eseguiamo SPAdes:  
    ***Per questioni di natura prettamente computazionale l’esecuzione di SPAdes è già stata effettuata. Però possiamo valutare la qualità dell'assemblaggio ottenuto.***  
    
> spades.py -t 20 --careful -o spades_application -1 DRR328570_1.fastq.gz -2 DRR328570_2.fastq.gz -s DRR328570_s.fastq.gz

Applichiamo quast sui dati generati con SPAdes:  
1. Eseguiamo quast sull'assembly generato da SPAdes:  

   >quast.py -s spades_application/contigs.fasta \
    -o quast_spades \
    -R /data/practices_data/genome_assembly/NZ_AP025232.1.fasta
    -1 DRR328570_1.fastq.gz \
    -2 DRR328570_2.fastq.gz \
    --single DRR328570_s.fastq.gz 

Copiamo la cartella generata con Quast la cartella generata da quast.   
```
cp -r /data/practices_data/genome_assembly/Illumina/quast_spades .
```


Valutiamo il grafo generato (**Figura 7**).  
![spades_bandage](spades_bandage.png)    
***FIGURA 10: DE BRUIJN GRAPH OTTENUTO CON SPADES***  



## SCOPO DELL'ESERCITAZIONE 2
Lo scopo della esercitazione è l'assemblaggio del genoma di ***Phoecicula Vulgatus strain MG01-03***.  
Utilizzeremo dati **ONT** e un tool pensato proprio per le long reads e chiamato flye [4](https://www.nature.com/articles/s41587-019-0072-8).  

## Valutazione della qualità delle read Nanopore
1. Creiamo una cartella per eseguire le nostre analisi:
    ```
   mkdir genome_assembly_long && cd genome_assembly_long
   ```
2. Come prima operazione valutiamo la qualità delle sequenze:  
    
    > fastqc -t 4 --nano --noextract -o $(pwd) /data/practices_data/genome_assembly/Nanopore/DRR328574_1.fastq.gz
    
    ```
    cp /data/practices_data/genome_assembly/Nanopore/DRR328574_1_fastqc.* .
    ```

## Assembly con Flye
1. Effettuiamo l'assembly utilizzando flye [4](https://www.nature.com/articles/s41587-019-0072-8):

    >flye --nano-raw /data/practices_data/microbiome/genome_assembly/Nanopore/DRR328574_1.fastq.gz \
        -g 5.2m -o flye_assembly \
        -t 30

2. Valutiamo la qualità dell'assemblato:
    >quast.py -s /data/practices_data/microbiome/genome_assembly/Nanopore/flye_assembly/assembly.fasta \
        -o quast_Nanopore \
        -r /data/practices_data/microbiome/genome_assembly/NZ_AP025232.1.fasta \
        --single /data/practices_data/microbiome/genome_assembly/Nanopore/DRR328574_1.fastq.gz

Copiamo nella nostra area di lavoro il risultato prodotto da quast:
```
cp -r /data/practices_data/genome_assembly/Nanopore/quast_Nanopore .
```

Valutiamo il grafo generato (**Figura 11**).  
![flye_bandage](flye_vulgatus.png)  
***FIGURA 11: DE BRUIJN GRAPH OTTENUTO CON FLYE***  

### Annotazione funzionale del Genoma
Una volta assemblato un genoma ed essere giunti alla conclusione che la qualità dell'assemblaggio e soddisfacente, possiamo procedere alla sua **annotazione**.  
Con **annotazione** di un genoma intendiamo la procedura bioinformatica attraverso la quale identifichiamo i geni, i prodotti di questi geni e cerchiamo di associare una funziona a questi prodotti.  
In questo caso utilizzeremo un programma chiamato [**PROKKA**](https://academic.oup.com/bioinformatics/article/30/14/2068/2390517). Questo programma utilizza una serie di altri tool per identificare le "feature" le loro coordinate e associare una annotazione funzionale.  

|   Tool   |          Funzione          |
|:--------:|:--------------------------:|
| Prodigal |   Coding sequence (CDS)    |
| RNAmmer  | Ribosomal RNA genes (rRNA) |
| Aragorn  |     Transfer RNA genes     |  
| SignalP  |   Signal leader peptides   |
| Infernal |       Non-coding RNA       |

A scopo esemplificativo andremo a visualizzare o dati di annotazione ottenuti con la prima applicazione di SPAdes.  
Di seguito la linea di comando utilizzata per eseguire _PROKKA_ sui contig ottenuti assemblando i dati Illumina:  

> prokka --cpus 20 --outdir genome_annotation --genus Bacteroides --mincontiglen 200  spades_application/contigs.fasta    

Qui di seguito il comando necessario per processare i dati Nanopore:  

> prokka --cpus 20 --outdir genome_annotation --genus Bacteroides --mincontiglen 200  flye_assembly/assembly.fasta     


Adesso possiamo copiare i dati nella nostra cartella e iniziare a visualizzare i prodotti ottenuti:  
```
cp -r /data/practices_data/genome_assembly/Illumina/genome_annotation ~/genome_assembly_short/prokka_Illumina

cd ~/genome_assembly_short/prokka_Illumina
```

Adesso possiamo copiare i dati ottenuti con prokka sull'assemblato ottenuto sui dati Nanopore:  
```
cp -r /data/practices_data/genome_assembly/Nanopore/genome_annotation ~/genome_assembly_long/prokka_Nanopore

cd ~/genome_assembly_short/prokka_Nanopore
```
All'interno della cartella troveremo i file con le seguenti estensioni:  

| Suffix |                   Description of file contents                    |
|:------:|:-----------------------------------------------------------------:|
|  .fna  |            FASTA file contente i contigs (nucleotide)             |
|  .faa  |           FASTA file la traduzione delle CDS (protein)            | 
|  .ffn  | FASTA file contenente tutte le annotazioni genomiche (nucleotide) | 
|  .fsa  | Contig formattati per la sottomissione in banca dati (nucleotide) | 
|  .tbl  |         Feature table per la sottomissione in banca dati          | 
|  .sqn  |             Sequin per la sottomissione in banca dati             | 
|  .gbk  |          Genbank file contenente sequenze e annotazione           | 
|  .gff  |           GFF v3 file contenente sequenze e annotazione           | 
|  .log  |                        Log file di Prokka                         | 
|  .txt  |          statistiche relative al processo di annotazione          |
|  .err  |     file che riporta le problematiche associate al file .sqn      | 




## Letture consigliate
\[1\] Joshi NA, Fass JN. (2011). Sickle: A sliding-window, adaptive, quality-based trimming tool for FastQ files 
(Version 1.33) [Software].  Available at [https://github.com/najoshi/sickle](https://github.com/najoshi/sickle).  
\[2\] Zerbino,D.R. and Birney,E. (2008) Velvet: algorithms for de novo short read assembly using de Bruijn graphs. Genome research, 18 %6, 821–9 % &.  
\[3\] Bankevich,A. et al. (2012) SPAdes: A New Genome Assembly Algorithm and Its Applications to Single-Cell Sequencing. Journal of Computational Biology, 19, 455–477.    
\[4\] Kolmogorov, M. et al. Assembly of long, error-prone reads using repeat graphs. Nat. Biotech. 37: 540-546 (2019)  
[Programma Esercitazioni](../README.md) 

  

    

