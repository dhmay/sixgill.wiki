**Sixgill** (Six-frame Genome-Inferred Libraries for LC-MS/MS... yes, I know, that's pretty forced) is a tool for using shotgun metagenomics sequencing reads to construct databases of 'proteinlets':
short protein fragments for database search of LC-MS/MS metaproteomics data. A comprehensive set of 
resources for building and using proteinlet databases is [here](http://noble.gs.washington.edu/proj/proteinlet/).

The main Sixgill command is **sixgill_build**, which builds a proteinlet database from files containing shotgun metagenomic sequencing reads and optional filtering criteria. We have also provided utilities for filtering proteinlet databases, merging multiple databases together, and building FASTA databases from proteinlet databases.

## Database files

Proteinlet databases are tab-delimited files, [bgzipped](http://manpages.ubuntu.com/manpages/raring/man1/bgzip.1.html) because the databases can be quite large. All of the commands described below take these compressed databases as input or produce them as output.

## Commands

* [sixgill_build](#sixgill_build): build a proteinlet database
* [sixgill_filter](#sixgill_filter): filter a database according to specified criteria
* [sixgill_merge](#sixgill_merge): merge multiple databases into a single database
* [sixgill_makefasta](#sixgill_makefasta): make a FASTA database from a proteinlet database

### sixgill_build

Build a proteinlet database and save it to a bgzipped tab-separated value file. 
Optionally, also output a FASTA database with the amino acid sequences, with each entry having
its sequence as its name. 

#### required arguments:

*   --out: output file
* fastq files containing reads to translate

#### optional arguments:

* --minproteinletlength: minimum length of a proteinlet to keep
* --minqualscore: minimum base-call quality score over the whole coding sequence
* --minorflength: minimum length of the open reading frame
*   --minlongesttryppeplen: minimum length of the longest tryptic peptide
*   --maxreads: stop early if we hit this many reads (for testing)
*   --minreadcount: minimum read count for each output
*   --outfasta: output protein fasta database file 
*   --debug: Enable debug logging

### sixgill_filter

Filter a proteinlet database.

#### required arguments:

*  input database file
*  --out: output proteinlet database file

#### optional arguments:

*  --minorflength: minimum ORF length
*  --minaaseqlength: minimum AA sequence length
*  --minreadcount: minimum read count
*  --minquality: minimum basecall quality
*  --minlongesttryppeplen: minimum length of the longest tryptic peptide
*  --maxproteinlets: maximum number of proteinlets to write
*  --debug: Enable debug logging

### sixgill_merge

Merge multiple proteinlet databases into a single database.

#### required arguments:

* database files to merge
* --out: output file

#### optional arguments:

*  --minorflength: minimum ORF length
*  --minaaseqlength: minimum AA sequence length
*  --minqualscore: minimum base-call quality score over the length of the coding sequence
*  --minreadcount: minimum read count
*  --minlongesttryppeplen: minimum length of the longest tryptic peptide
*  --debug:               Enable debug logging

### sixgill_makefasta

Make a FASTA database containing the sequences (amino acid or nucleotide) from the proteinlets in a proteinlet database.
The name of each entry is the same as the sequence.

#### required arguments:

* input database file
* --out: output fasta file

#### optional arguments:

* --type: type of fasta file to write. Must be one of:
  * aa: amino acid
  * ntsingle: a single nucleotide coding sequence for each entry
  * ntmulti: all coding sequences for each entry
*  --debug:               Enable debug logging