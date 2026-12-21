# Internship-Task4
DNA Sequence Analysis Using Python and Biopython
Project overview
This project analyses the human EGFR (epidermal growth factor receptor) mRNA sequence using Python and Biopython in Google Colab. It calculates basic sequence statistics, identifies and translates open reading frames (ORFs), searches for a restriction-site motif, and visualises GC content across the sequence.
Sequence information
- Gene: EGFR (epidermal growth factor receptor)
- Organism: Homo sapiens
- mRNA RefSeq accession: NM_005228.5
- Reference protein RefSeq accession: NP_005219.2
Analysis performed
1. Installed the Biopython package.
2. Read the EGFR mRNA FASTA file using Bio.SeqIO.
3. Calculated the sequence length, nucleotide counts (A, C, G and T), and overall GC content.
4. Identified ORFs on both strands, translated the longest ORF, and compared its protein sequence with the official EGFR reference protein.
5. Generated the reverse complement and searched for the GAATTC motif (EcoRI recognition site), reporting its positions in the forward and reverse-complement orientations.
6. Calculated and plotted GC content in consecutive 100-bp windows using Matplotlib.
Results
Nucleotide composition
Base	Count
A	2,736
C	2,451
G	2,282
T	2,436
Overall GC content: 47.78%
ORF and protein comparison
The longest ORF identified was on the positive strand:
- Start position: 262
- End position: 3,894
- Reading frame: 1
- ORF length: 3,633 nucleotides
- Translated protein length: 1,210 amino acids
The translated ORF was compared with the official EGFR protein sequence (NP_005219.2). The two protein sequences had the same length and were identical.
Motif search
The motif searched was GAATTC, the EcoRI recognition sequence.
- Forward orientation positions: 554, 2392, 3160, 4532, 5175, 9246, 9405, 9767
- Reverse-complement orientation positions: 554, 2392, 3160, 4532, 5175, 9246, 9405, 9767
The positions are the same because GAATTC is a palindromic sequence: its reverse complement is also GAATTC.
GC-content visualisation
GC content was plotted across the sequence using 100-bp windows. The plot displays nucleotide position (bp) on the x-axis and GC content (%) on the y-axis.
Files
- Task4.ipynb — Google Colab/Jupyter notebook containing the analysis code and outputs.
- EGFR_mRNA.fasta — EGFR mRNA nucleotide sequence used for the analysis.
- EGFR_protein.fasta — Official EGFR reference protein sequence used for comparison.
- README.md — Project description, workflow and key results.
How to run
1. Open Task4.ipynb in Google Colab.
2. Upload EGFR_mRNA.fasta and EGFR_protein.fasta to the Colab session when prompted or place them in the notebook's working directory.
3. Run the notebook cells in order.
4. Review the printed sequence statistics, ORF results, protein comparison, motif positions and GC-content plot.
Tools and libraries
- Python
- Biopython
- Matplotlib
- Google Colab
