# ***RNA sequencing***

L’identificazione dei trascritti e la quantificazione dell’espressione genica sono due attività fondamentali della biologia molecolare sin dalla scoperta dell’RNA e della sua funzione di intermediario tra il custode dell’informazione, il genoma, ed l’applicazione delle specifiche funzioni codificate all’interno di ciascun trascritto prodotto da ciascun gene [[1](https://doi.org/10.1186/s13059-016-0881-8)].
L’avvento delle tecnologie di sequenziamento di nuova generazione ha permesso di mettere a punto delle metodiche per l’investigazione del trascrittoma.

**NB: parte degli step presentati nella nostra procedura sono già stati effettuati. Inoltre, più che dell’analisi bioinformatica in se ci occuperemo dell’analisi statistica dei dati di trascrittomica.**


## ***Installazione dei programmi necessari per l’analisi statistica***

L’analisi statistica dei dati che andremo ad analizzare sarà effettuata utilizzando R, un ambiente sviluppato appositamente per lo sviluppo e l’applicazione di pacchetti statistici. Iniziamo installando R sui vostri computer. E’ possibile scaricare la versione adatta al vostro sistema operativo utilizzando il seguente [link](https://rstudio-education.github.io/hopr/starting.html)

Successivamente installiamo una versione di RStudio, un programma che mette a disposizione un ambiente interattivo di utilizzo di R, utilizzando il seguente [link](https://www.rstudio.com/products/rstudio/download/)

Utilizziamo adesso la console per installare i pacchetti che utilizzeremo durante l’analisi statistica.

````r
install.packages("gplots")
install.packages("devtools")
source("http://bioconductor.org/biocLite.R")
biocLite()
biocLite("DESeq2")
````

A questo punto l’ambiente necessario per il nostro tutorial è completo.

## ***Caso studio***

I dati che andremo ad analizzare riguardano uno studio che ha cercato di caratterizzare il crosstalk tra IRF3 e YAP, utilizzando dei modelli knock-down per le due proteine generati utilizzando la tecnica dello siRNA (short interference RNA). Potete consultare tutte le informazioni alla pagina del progetto [PRJNA429446](https://www.ncbi.nlm.nih.gov/bioproject/?term=PRJNA429446) su SRA.

Abbiamo a disposizione tre dataset di sequenziamento:
1. SRR6458316 Control
2. SRR6458317 SiIRF3
3. SRR6458318 SiYAP

Come primo passo effettuiamo il download dei dati di sequenziamento:

```bash color='red'
fastq-dump --split-files SRR6458316
fastq-dump --split-files SRR6458317
fastq-dump --split-files SRR6458318
```

Successivamente procediamo al trimming delle sequenze:

````
sickle pe -f SRR6458316_1.fastq -r SRR6458316_2.fastq -t sanger -o SRR6458316_va1.fastq -p SRR6458316_va2.fastq -s SRR6458316_s.fastq -q 35 -l 45

sickle pe -f SRR6458317_1.fastq -r SRR6458317_2.fastq -t sanger -o SRR6458317_va1.fastq -p SRR6458317_va2.fastq -s SRR6458317_s.fastq -q 35 -l 45

sickle pe -f SRR6458318_1.fastq -r SRR6458318_2.fastq -t sanger -o SRR6458318_va1.fastq -p SRR6458318_va2.fastq -s SRR6458318_s.fastq -q 35 -l 45
````

## ***Allineamento delle reads contro il genoma di riferimento***

I programmi di allineamento delle reads contro il genomma di riferimento consentono di mappare milioni di reads in pochissime ore. Questi programmi utilizzano delle strategie che sono più o meno adatte a seconda dell'analisi che dobbiamo condurre. Ad esempio, per un'analisi di *Variant Calling* possiamo utilizzare programma di mapping chiamato BWA (Burrows-Wheeler Alignment tool), che utilizza un approccio basato sulla combinazione della trasformata di Burrows-Wheeler (https://en.wikipedia.org/wiki/Burrows–Wheeler_transform) e la costruzione dell'FM index del genoma di riferimento (https://en.wikipedia.org/wiki/FM-index) consentendo una rapida esecuzione.

Quando, però, dobbiamo procedere all’analisi di un trascrittoma la complessità del problema è incrementata dalla presenza di una ulteriore difficoltà computazionale: le read posso mappare sulle giunzioni di splicing e per questo vanno utilizzati degli accorgimenti per considerare il fatto che un allineamento possa contenere una regione genomica non rappresentata nelle nostre read (le regioni introniche). Un programma che permette di ovviare a questa problematica e STAR [[3](https://doi.org/10.1093/bioinformatics/bts635)] utilizzando un approccio chiamato Maximal Mappable Prefix MMP.

![Approccio MMP](./m_bioinformatics_29_1_15_f2.jpeg)

STAR è un programma computazionalmente intensivo, che però permette di pre-caricare il genoma di riferimento in memoria e poi condividerlo tra più processi di mapping:

````
STAR --genomeDir /home/bfosso/share/MetaShot_reference/Homo_sapiens --genomeLoad LoadAndExit
`````

Possiamo procedere al mapping delle nostre reads.

```
STAR --runThreadN 10 --genomeDir /home/bfosso/share/MetaShot_reference/Homo_sapiens --genomeLoad LoadAndKeep --readFilesIn SRR6458318_va1.fq SRR6458318_va2.fq --outSAMattributes NM --alignIntronMax 1000000 --alignIntronMin 1 --outFileNamePrefix SRR6458318_data --sjdbGTFfeatureExon /home/bfosso/share/MetaShot_reference/Homo_sapiens/gencode.v21.annotation.gtf.gz

STAR --runThreadN 10 --genomeDir /home/bfosso/share/MetaShot_reference/Homo_sapiens --genomeLoad LoadAndKeep --readFilesIn SRR6458317_va1.fq SRR6458317_va2.fq --outSAMattributes NM --alignIntronMax 1000000 --alignIntronMin 1 --outFileNamePrefix SRR6458317_data --sjdbGTFfeatureExon /home/bfosso/share/MetaShot_reference/Homo_sapiens/gencode.v21.annotation.gtf.gz

STAR --runThreadN 10 --genomeDir /home/bfosso/share/MetaShot_reference/Homo_sapiens --genomeLoad LoadAndKeep --readFilesIn SRR6458316_va1.fq SRR6458316_va2.fq --outSAMattributes NM --alignIntronMax 1000000 --alignIntronMin 1 --outFileNamePrefix SRR6458316_data --sjdbGTFfeatureExon /home/bfosso/share/MetaShot_reference/Homo_sapiens/gencode.v21.annotation.gtf.gz
```

Completato il mapping possiamo liberare la porzione di memoria occupata dal genoma di riferimento:

```
STAR --genomeDir /home/bfosso/share/MetaShot_reference/Homo_sapiens -- genomeLoad Remove
```

STAR produce un file in formato SAM (http://samtools.github.io/hts-specs/SAMtags.pdf), che dobbiamo convertire in BAM (la controparte binaria del file SAM) utilizzando il programma SAMtools [[2](https://doi.org/10.1093/gigascience/giab008)].

```
samtools view -b -S -o SRR6458316_dataAligned.out.bam SRR6458316_dataAligned.out.sam

samtools view -b -S -o SRR6458317_dataAligned.out.bam SRR6458317_dataAligned.out.sam

samtools view -b -S -o SRR6458318_dataAligned.out.bam SRR6458318_dataAligned.out.sam
```

Successivamente ordiniamo i file bam e li indicizziamo:

```
samtools sort SRR6458316_dataAligned.out.bam -o SRR6458316_dataAligned.out.sorted.bam

samtools sort SRR6458317_dataAligned.out.bam -o SRR6458317_dataAligned.out.sorted.bam

samtools sort SRR6458318_dataAligned.out.bam -o SRR6458318_dataAligned.out.sorted.bam

samtools index SRR6458316_dataAligned.out.sorted.bam

samtools index SRR6458317_dataAligned.out.sorted.bam

samtools index SRR6458318_dataAligned.out.sorted.bam
````

Come per il variant calling dobbiamo eliminare alcuni artefatti della procedura sperimentale e in particolare, andiamo ad eliminare i duplicati di PCR.

```
java -jar $picard MarkDuplicates INPUT=
SRR6458316_dataAligned.out.sorted.bam OUTPUT= SRR6458316_dep.bam METRICS_FILE=metrics.txt

java -jar $picard MarkDuplicates INPUT=SRR6458317_dataAligned.out.sorted.bam OUTPUT= SRR6458317_dep.bam METRICS_FILE=metrics.txt

java -jar $picard MarkDuplicates INPUT=SRR6458318_dataAligned.out.sorted.bam OUTPUT= SRR6458318_dep.bam METRICS_FILE=metrics.txt

java -jar picard.jar BuildBamIndex INPUT=SRR6458316_dep.bam

java -jar picard.jar BuildBamIndex INPUT=SRR6458317_dep.bam

java -jar picard.jar BuildBamIndex INPUT=SRR6458318_dep.bam
````

Sulla base dei dati di mapping andiamo a contare per ciascun gene le read che vi si allineano contro utilizzando HTSeq-count [[5](https://doi.org/10.1093/bioinformatics/btac166)]:

```
htseq-count -f bam -s no -r pos -t gene -i gene_id SRR6458316_dep.bam gencode.v21.annotation.gtf > SRR6458318_gene_count

htseq-count -f bam -s no -r pos -t gene -i gene_id SRR6458317_dep.bam gencode.v21.annotation.gtf > SRR6458317_gene_count

htseq-count -f bam -s no -r pos -t gene -i gene_id SRR6458318_dep.bam gencode.v21.annotation.gtf > SRR6458316_gene_count
````

Infine ripuliamo I file prodotti con HTSeq-count:
```R
mkdir RNA_seq && cd RNA_seq

grep -v GFF /home/epigen/rna_seq/SRR6458316_gene_count|grep -v SAM|grep -v Warning > SRR6458316_gene_count_cleaned

grep -v GFF /home/epigen/rna_seq/SRR6458317_gene_count|grep -v SAM|grep -v Warning > SRR6458317_gene_count_cleaned

grep -v GFF /home/epigen/rna_seq/SRR6458318_gene_count|grep -v SAM|grep -v Warning > SRR6458318_gene_count_cleaned
````

Adesso possiamo procedere all’analisi statistica con R. Nella vostra area di lavoro troverete lo script stat_analysis.R che dovete scaricare sul vostro computer ed aprire con Rstudio. In questo script sono eseguiti tutti gli step necessari per confrontare i nostri campioni utilizzando DESeq2 [[6](https://doi.org/10.1186/s13059-014-0550-8)].
Eseguiti tutte le applicazioni troverete nella cartella in cui avete eseguito tutte le analisi il file *gene_list.txt* che contiene i dati che analizzeremo utilizzando [AmiGO](https://amigo.geneontology.org/amigo), per valutare l’arricchimento di specifici GO nei geni che risultano variati in modo statisticamente significativo.

![AmiGO home page](./AmiGO.png)

Sulla sinistra selezionate “Advanced”:

![Panther](./Panther.png)

1. Copiate la lista di geni che trovate nel file ***“gene_list.txt”*** nella sezione ***“Enter IDs”***;
2. Selezionate ***“Homo sapiens”*** in ***“Select Organism”***
3. Selezionate ***“Functional classification viewed in gene list”*** nella sezione ***“Select Analysis”***.