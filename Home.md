Sixgill is a tool for using shotgun metagenomics sequencing reads to construct databases of 'proteinlets':
short protein fragments for database search of LC-MS/MS metaproteomics data. A comprehensive set of 
resources for building and using proteinlet databases is [here](http://noble.gs.washington.edu/proj/proteinlet/).

## Commands

### sixgill_build

Build a proteinlet database. 

#### arguments: 

##### required:

*   --out: output file
* list of fastq files containing reads to translate

##### optional:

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

### sixgill_merge

Merge multiple proteinlet databases into a single database.

### sixgill_makefasta

Make a FASTA database containing the sequences (amino acid or nucleotide) from the proteinlets in a proteinlet database.
