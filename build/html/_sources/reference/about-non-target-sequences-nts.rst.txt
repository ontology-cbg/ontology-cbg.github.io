.. _about-non-target-sequences-nts:

==========================
About non-target sequences
==========================

.. container:: info-block

    1.	ONTOLOGY DNA Barcoding produces target barcodes and non-target sequences (NTS).

    2.	NTS are extra sequences generated as a side-effect of DNA barcoding using high throughput sequencing.

    3.	Each specimen can have any number of NTS associated with it.  NTS count depends on how many different sequences co-amplify with the specimen. 

    4.	NTS are usually not from the target organism, but may derive from co-amplified organisms, such as parasites, symbionts, prey, etc. Such NTS may suggest, but do not inherently indicate, organismal association. See point #10 below for recommendations for discerning putative associations from random co-amplification.

    5.	NTS can also include random contamination, nuclear pseudogenes, or artificial sequence variants that escaped filtration. 

    6.	NTS are, by default, uploaded to BOLD along with your target sequences.

    7.	NTS records are denoted by appending a “.NTS” suffix to the target organism’s Sample ID (e.g., target: sample001, NTS: sample001.NTS1, sample001.NTS2, etc). 

    8.	Because NTS are not associated with a voucher, they cannot be validated in the same manner as target barcode sequences. Therefore, all NTS records are flagged on BOLD by default. This prevents unvalidated and potentially erroneous sequences from inclusion in the Barcode Identification and BIN algorithms. 

    9.	If you wish to have an NTS record un-flagged, please ensure that the sequence is free of errors and its taxonomic identification is valid. To request an un-flag, please email support@boldsystems.org and provide justification for unflagging. Note that unflagging requests will be denied if the records do not meet BOLD’s minimum quality criteria.

    10.	The existence of NTS does not imply a biologically relevant association. We suggest that the following criteria be considered to provide support for putative organismal associations.

        I.	The association must be biologically realistic. For example, life history, known behavior, geographical range, and other biological factors can render a potential association very unlikely.  

        II.	The association should be supported by several independent detections. Although a single co-occurrence may be coincidental, the repeated detection of sequences from two species is more likely to reflect a genuine biological association. 
        
        III.	The association should be supported by high-quality sequence data. The association should be supported by NTS that are free of errors and, if protein-coding, should not contain frameshift causing indels or stop codons. Ideally, they should also have a high read depth. NTS supported by read counts similar to those in negative controls are likely to reflect cross-contamination.


.. image:: /images/NTS_decision_tree.svg
    :width: 100%
    :alt: Decision tree showing how ONTOLOGY separates the target barcode from non-target sequences (NTS)
    :class: nts-figure
