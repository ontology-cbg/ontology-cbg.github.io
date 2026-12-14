.. _bioinformatics-parameters:

=========================
Bioinformatics parameters
=========================

A guide to the columns of the Bioinformatics Parameters (Bulk Input) file. Download it with **Download Bulk Input** next to **Bioinformatics Parameters** on the *RUN SETUP* screen. Default values differ between **DNA Barcoding** and **Metabarcoding**; we recommend running with the defaults first.

.. container:: file-guide

    **Primer set name**
        Name of corresponding primer sequences. In Custom Modes, must match the Primer Set Name in the :ref:`Mapping file <mapping-file>`.

    **Fw/Rv Primer Sequence**
        Nucleotide sequence string.

    **Minimum/Maximum Raw read length (bp)**
        Min / Max length of sequence+primers kept by Chopper. Primarily used to remove obvious primer dimers and errant sequencing artifacts. Kept loose to account for variable markers with variable polymorphic lengths.

    **Minimum/Maximum Target sequence length (bp)**
        Minimum / maximum desired final amplicon length (no primers/UMIs)

    **Primary OTU clustering threshold (%)**
        Threshold for clustering OTUs within samples (i.e., across replicates of the same sample in **Metabarcoding**). Somewhat akin to denoising ASVs.

    **Secondary OTU clustering threshold (%)**
        Threshold for final OTU clustering across samples.

    **Minimum # reads per OTU**
        OTUs below this read count are discarded. Default: 5 (**DNA Barcoding**) or 3 (**Metabarcoding**).

    **Identification confidence (%)**
        SINTAX confidence cutoff (0–100)

    **UMI and Fw / Rv primer error rate**
        In proportion of total base pairs (e.g., 0.125). UMI error rate used during demultiplexing.

    **UMI min overlap**
        In proportion of total UMI length (e.g., 0.75). Used during demultiplexing. We recommend 0.75 for UMIs ≥12 nucleotides, and 1 for UMIs <12 nucleotides.

    **Fw /Rv Primer min overlap**
        In proportion of total Fw or Rv Primer length (e.g., 0.75). We recommend 0.75.

    **Minimum identity for COI BIN search (%)**
        Threshold to keep matches to BINs in the final database, regardless of 'formal' BIN assignment. Matches below this threshold are labeled "NO MATCH" in the final data.

    **Minimum rank match taxonomic level**
        Taxonomic rank (e.g., Order). The rank listed here will be the lowest considered during barcoding. 
        However, if the corresponding taxonomic column is left blank, it will default to the information provided in the the next highest taxonomic column (e.g., Order -> Class) that contains descriptive text.

    **Reproducible identification (Yes/No)**
        Enter Yes or No (default: No). When, reproducible will use the same seed, but cannot use multithreading for all processes and will likely cause ONTOLOGY to run more slowly. 
        
