## In rfci-md5 branch: `SEED` sequences do not need to be in the Rfamseq-Genomes sequence database

### `SEED` sequences `S` must have name in `<name>/<start>-<end>` format and satisfy one or more of:
  1. `<name>` exists in Rfamseq-Genomes and md5 matches. 
  2. `<name>` exists as valid `accession.version` in GenBank and md5 matches.
  3. `<name>` exists as valid `URS_taxid` in RNAcentral and md5 matches.
  
  - where 'md5 matches' means md5 of sequence `S` is identical to md5 of subsequence of `<name>` from `<start>` to `<end>` from relevant DB. This is checked by fetching subsequence from DB and calculating md5, and comparing to calculated md5 of unaligned `S` from `SEED` file.

### Changes to Perl code required to get info on seed sequences into rfmake output files (`outlist`, `species`, `taxinfo` etc.) files, so curators see their info alongside Rfamseq-Genomes hits:
  1. `SEEDTBLOUT` and `SEEDSCORES` added to SVN files
  2. `rfsearch.pl` now searches fasta-ized version of `SEED` in addition to Rfamseq-Genomes and reversed db
  3. `rfmake.pl` and related code now generates `SEEDTBLOUT` and `SEEDSCORES`
  4. sequence taxonomic information for `SEED` seqs is looked up in RfamLive `rfamseq` and `taxonomy` tables, and if not found, fetched from GenBank and NCBI taxonomy (`Bio::Rfam::FamilyIO::fetch_seed_sequence_info()`)

### Changes to RfamLive updates to maintain information on seed sequences not in Rfamseq-Genomes:
  1. rfci.pl triggers the following updates

TO BE COMPLETED