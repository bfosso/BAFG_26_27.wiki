Metabarcoding
==============
- [Introduzione](#introduzione)
- [Metabarcoding approach](#metabarcoding-approach)
- [Analisi di dati reali](#analisi-di-dati-reali)
  - [Analisi su usegalaxy.eu](#analisi-su-usegalaxy.eu)
  - [Denoising](#denoising)
  - [Classificazione tassonomica](#classificazione-tassonomica)
  - [Alpha e Beta Diversità](#alpha-e-beta-diversit)
  - [Analisi comparativa tra le condizioni](#analisi-comparativa-tra-le-due-condizioni)


# Introduzione
L'approccio metagenomico si basa sull'analisi del materiale genetico totale (**metagenoma**) direttamente estratto da un 
campione ambientale (Kunin et al., 2008; Wooley et al., 2010).  
Anche se il metagenoma consiste nell'intero contenuto genetico delle specie viventi in un determinato habitat, questo 
nuovo approccio è applicato principalmente per indagare sulle comunità microbiche.  
Considerando che circa il **99%** delle specie batteriche non possono essere isolate e coltivate mediante tecniche 
standard di laboratorio (Staley and Konopka, 1985), l'approccio metagenomico, che non prevede alcuna procedura di 
coltivazione, offre uno strumento senza precedenti per allargare la conoscenza del mondo microbico. L’importanza di 
poter di poter accedere alla porzione microbica “nascosta” risiede nel fatto che circa i due terzi della biodiversità 
presente sulla terra siano composti da microorganismi (Singh et al., 2009).  
I microorganismi, i loro genomi e le iterazioni che tra loro stabiliscono in ogni ambiente che colonizzano sono definiti con il termine **microbiota**.  
Il grande interesse verso le comunità microbiche è dato dal fatto che esse sono capaci di colonizzare qualsiasi habitat, dal terreno alle acque oceaniche, compreso il corpo umano.  
Proprio considerando il corpo umano, la composizione del microbioma cambia a seconda del sito anatomico o dell’età del soggetto (Turnbaugh et al., 2013), ma anche in base allo stile di vita.   
Inoltre, l’avvento delle tecnologie di sequenziamento di nuova generazione a elevato throughput (**Next-Generation Sequencing, NGS**) (Nowrousian, 2010) ha sostenuto lo studio di tutti i possibili habitat.  
La metagenomica può effettuare il profiling del microbioma mediante due approcci:  
1.	**Classificazione tassonomica**: in questo caso l'obiettivo principale è quello d' identificare gli organismi viventi nell' ambiente (Simon and Daniel, 2011), possibilmente a livello di specie. Questa metodologia richiede, dopo il sequenziamento, una fase di classificazione per assegnare le read ai rispettivi gruppi tassonomici;  
2.	**Caratterizzazione funzionale**: l'obbiettivo principale è quello di rivelare il repertorio di funzioni genetiche della comunità in oggetto d’indagine mediante analisi del DNA o RNA totale o sistemi di espressione eterologhi (solitamente E. coli) (Prakash and Taylor, 2012; Simon and Daniel, 2011).  
  
Quanto al metodo di sequenziamento, sono utilizzati due approcci principali:  
•	L’analisi dell’intero metagenoma/meta-trascrittoma basata sul sequenziamento **shotgun** del DNA/RNA totale estratto dal campione. Quest’approccio consente di ottenere sia informazioni tassonomiche che funzionali ma è notevolmente costoso in termini di sequenziamento e analisi computazionale.  
•	La strategia **amplicon-based** o **metabarcoding** che si basa sull' amplificazione selettiva di specifici marcatori tassonomici utilizzando coppie di **primer universali** capaci di essere efficienti su grandi gruppi tassonomici (ad esempio batteri, funghi, ecc) ed il successivo sequenziamento high-throughput delle librerie di ampliconi ottenute.  
    Quest’approccio può fornire informazioni solo sulla composizione tassonomica del campione ma con superiore capacità d’identificazione e risoluzione a livello di specie.  
    Inoltre, risulta meno costoso in termini di sequenziamento e analisi computazionale.  
    Le regioni marker più utilizzate includono:  
    * diverse combinazioni delle regioni iper-variabili del gene del **rRNA 16S (nei batteri)**;  
    * gli **spaziatori interni trascritti (ITS) dei geni del cluster degli RNA ribosomiali (nei funghi)**;  
    * specifiche porzioni del gene della Citocromo c ossidasi 1 mitocondriale (nei Metazoa).  
    
## Metabarcoding approach
[Giusto un po' di teoria](https://docs.google.com/presentation/d/1fP-sWpi_G3dnXOL_VB-ohXLCiaspA-NLwcgfB1BRckM/edit?usp=sharing).  
Scopo dell’esercitazione odierna è l’analisi del microbioma umano attraverso l’approccio di metabarconding, che possiamo idealmente suddividere in 5 step principali:  
1.	Raccolta dei campioni;  
2.	Estrazione del metagenoma (insieme dei genomi degli \[micro\]organismi che condividono lo stesso ambiente);  
3.	Amplificazione del marker tassonomico;  
4.	Sequenziamento;  
5.	Analisi bioinformatica dei dati.  
![picture1](https://gitlab.com/bfosso/bafg-2025-2026/-/raw/master/Metabarcoding/Picture1.png?ref_type=heads)  
**Figura 1: rappresentazione schematica degli step che caratterizzano l’approccio metabarcoding.**

Un marcatore genetico di specie ideale dovrebbe avere le seguenti caratteristiche:  
1.	essere ubiquitario, o almeno largamente condiviso nel range tassonomico di interesse;  
2.	essere abbastanza variabile da consentire la discriminazione ai più profondi livelli tassonomici;  
3.	essere affiancato per regioni altamente conservate adatte per il disegno primer universali;  
4.	avere una dimensione paragonabile ai limiti di lunghezza delle piattaforme NGS attuali.  
![picture2](https://gitlab.com/bfosso/bafg-2025-2026/-/raw/master/Metabarcoding/Picture2.png?ref_type=heads)  
*Figura 2: rappresentazione della variabilità del gene per l’rRNA 16S nei procarioti.*

# Analisi di dati reali
Per illustrare il funzionamento di un workflow di DNA metabarcoding utilizzando ***DADA2***, useremo un dataset generato da Schloss lab nel loro [MiSeq SOP](https://www.mothur.org/wiki/MiSeq_SOP). Si tratta di un sequenziamento ***Illumina Miseq 2x250*** di ***ampliconi V4 del gene 16S rRNA*** da campioni fecali di topi dopo lo svezzamento con campionamento longitudinale. Loro [descrivono l'esperimento](https://www.mothur.org/wiki/MiSeq_SOP#Logistics) come segue:

Il laboratorio Schloss è interessato a comprendere l’effetto delle normali variazioni del microbioma intestinale sulla salute dell’ospite. A tal fine, abbiamo raccolto quotidianamente feci fresche dai topi per 365 giorni dopo lo svezzamento. Durante i primi 150 giorni dopo lo svezzamento (dpw), non è stato fatto nulla ai nostri topi se non permettere loro di mangiare, ingrassare e stare bene. ***Lo scopo dell'esercitazione è capire se la rapida variazione di peso osservata durante i primi 10 dpw avesse influito sulla stabilità del microbioma rispetto a quello osservato tra il 140° e il 150° giorno***

Per velocizzare l’analisi ai fini di questo tutorial, useremo solo un sottoinsieme di questi dati. Esamineremo un singolo topo in 20 diversi momenti temporali (10 iniziali, 10 finali).

## Analisi su usegalaxy.eu
Effettueremo le analisi di questo dataset sull'infrastruttura Galaxy. Per preparare l'area di lavoro esegui i seguenti passaggi:

1. Entra nella tua utenza su [usegalaxy.eu](https://usegalaxy.eu/)

2. Clicca [qui](https://usegalaxy.eu/u/gdefazio/h/dbba-lab-metabarcoding) per aprire ed importare la history che utilizzeremo come base per la nostra esecitazione

3. Modifica il nome della history una volta importata

4. Clicca sull'icona _cappello di laurea_ posto in alto in bianco su sfondo celeste, nella barra di ricerca scrivi `dada` e scegli il secondo tutorial


## Denoising
* Effettuiamo il [**Denoising**](https://docs.google.com/presentation/d/1fP-sWpi_G3dnXOL_VB-ohXLCiaspA-NLwcgfB1BRckM/edit?usp=sharing) dei dati:  
    Il **Denoising** (letteralmente eliminazione del rumore di fondo (*noise*)) è una procedura che permette di riconoscere il rumore introdotto dalla PCR e dal sequenziamento.  
      
    Il trimming delle sequenze PE: 
    ![read](https://gitlab.com/bfosso/bafg-2025-2026/-/raw/master/Metabarcoding/V4.png?ref_type=heads)  
    
    Prima di decidere se trimmare le sequenze al 3' e di quanto trimmare dobbiamo valutare quanto le due read si sovrappongono. Per farlo possiamo tenere conto della formula:  
    ![sovrapposizione](https://gitlab.com/bfosso/bafg-2025-2026/-/raw/master/Metabarcoding/sovrapposizione.png?ref_type=heads)  
    Dove:  
        - R è la lunghezza nominale delle read;
        - L è la lunghezza media dell' amplicone.  
    Nel nostro caso l' amplicone ha una lunghezza media di ~280 nt, per cui: **S = 2*250 - 280 = 500 - 280 = 220**.  
    
    <details><summary></summary>
    <p>
    <b>In considerazione della qualità delle sequenze e della possibile regione di sovrapposizione in caso di read corte conviene modulare il trimming alle ultime posizioni delle reads.</b>
    </p>
    </details>
    
       

## Classificazione tassonomica

Dal teorema di  Bayes, la probabilità che una sequenza ignota, S, appartenga al genere G è 

$$P(G \mid S) = \frac{P(S \mid G) \times P(G)}{P(S)}$$
* P(G) è la probabilità a priori di una sequenza di appartenere al genere G
* P(S) è la probabilità di osservare la sequenza S in qualsiasi genere. 

Questo tipo di classificatori assumono che tutti i generi abbiano eguale probabilità di essere visti da cui consegue la possibilità di ignorare le costanti P(G) e P(S). Queste assunzioni definiscono la natura _naïve_ di questo tipo di classificatori che prendono il nome di _Naïve Bayesian Classifiers_. In definitiva, con queste assunzioni possiamo dire che

$$P(G \mid S) = P(S \mid G)$$

In altre parole la probabilità del genere G data la sequenza S è pari alla probabilità della sequenza S dato il genere G.

## Alpha e Beta Diversità
La Diversità è una misura della complessità del sistema che stiamo osservando, in funzione del numero di oggetti e della loro abbondanza relativa.  
![diversità](https://gitlab.com/bfosso/bafg-2025-2026/-/raw/master/Metabarcoding/diversita.png?ref_type=heads)

In particolare:  
- **alpha**: diversità intra-campione. Si possono utilizzare diverse metriche:  
  - *Richness*: rappresenta il numero di specie differenti osservate in una comunità biologica;  
  - *Eveness*: indica quanto sia uniforme la comunità osservata;  
  - *Shannon Index*: è una misura quantitativa della ricchezza di specie;  
              ![shannon](https://gitlab.com/bfosso/bafg-2025-2026/-/raw/master/Metabarcoding/shannon.gif?ref_type=heads)  
  - *Faith's Phylogenetic Diversity*: una misura qualitativa della richness della comunità in esame che tiene conto delle relazioni filogenetiche.  

- **beta**: diversità inter-campione: utilizziamo delle misure che indicano quanto differenti sono due comunità. Queste misure non fanno altro che andare a compare i campioni a coppie, per cui alla fine dell'analisi si ottiene una matrice che indica la dissimilarità tra ciascuna coppia di campioni. Esistono diverse tipologie di metriche per calcolare la Beta diversità:   
  - Distanza di **Jaccard**: una misura qualitativa della dissimilarità;  
              ![jaccard dissimilarity](https://gitlab.com/bfosso/bafg-2025-2026/-/raw/master/Metabarcoding/Jaccard-Dissimilarity.gif?ref_type=heads)  
              ![jaccard similarity](https://gitlab.com/bfosso/bafg-2025-2026/-/raw/master/Metabarcoding/Jaccard_similarity.gif?ref_type=heads)  
              X e Y rappresentano i campioni in analisi e in particolare le specie osservate. Quindi la misura tiene conto solo del fatto che una specie sia osservata o meno e non della sua abbondanza.   
  - Distanza di **Bray-Curtis**: una misura quantitativa della dissimilarità;  
              ![bray curtis](https://gitlab.com/bfosso/bafg-2025-2026/-/raw/master/Metabarcoding/bray_curtis.gif?ref_type=heads)  
              Dove:  
                  - *i* e *j* sono i due campioni in analisi;  
                  - S<sub>i</sub> e S<sub>j</sub> rappresentano la somma delle conte delle specie osservate nei siti *i* e *j*;  
                  - C<sub>ij</sub>: E' la somma delle conte più basse delle specie comuni a entrambi i siti.  
  - Distanza *unweighted UniFrac*: una misura qualitativa della dissimilarità che incorpora le relazioni filogenetiche tra le ASV;  
  - Distanza *weighted UniFrac*: una misura quantitativa della dissimilarità che incorpora le relazioni filogenetiche tra le ASV;  
- **gamma**: diversità totale.  

Al fine di poter comparare i dati ottenuti li dobbiamo **normalizzare**. La procedura di Normalizzazione utilizzata per i dati del microbioma è la **Rarefazione**.  
  Questa procedura si basa sulla scelta di un valore di rarefazione (*sampling depth*) a cui tutti i campioni saranno ricondotti. In pratica, si effettua un campionamento senza reimmissione, fino a raggiungere il valore di rarefazione prescelto.  
  Tutti i campioni con conte al di sotto del sampling depth saranno scartati.  

## Analisi comparativa tra le due condizioni  
Utilizzeremo [**ANCOM-BC (analysis of composition of microbiomes with bias-correction)**](https://www.nature.com/articles/s41467-020-17041-7) per andare a effettuare una analisi comparativa tra le due tipologie tumorali analizzate.

Cerco il tool [ANCOM-BC](https://usegalaxy.eu/?tool_id=toolshed.g2.bx.psu.edu/repos/iuc/ancombc/ancombc/1.4.0+galaxy0) ed inserisco le seguenti opzioni:
- __File containing a phyloseq object *__: Indichiamo l'oggetto Phyloseq
- __Formula__: `When`
- __Name of the group variable in the metadata__: `When`

## Letture consigliate    
- Michael C. Whitlock, Dolph Schluter ANALISI STATISTICA DEI DATI BIOLOGICI - Capitolo 13  

[Programma Esercitazioni](../README.md) 