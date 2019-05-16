## In rfci-md5 branch: Seed sequences do not need to be in the Rfamseq-Genomes sequence database

### Seed sequences `S` must have name in `<name>/<start>-<end>` format and satisfy one or more of:
  1. `<name>` exists in Rfamseq-Genomes and md5 matches. 
  2. `<name>` exists as valid `accession.version` in GenBank and md5 matches.
  3. `<name>` exists as valid `URS_taxid` in RNAcentral and md5 matches.
  
  - where 'md5 matches' means md5 of sequence `S` is identical to md5 of subsequence of `<name>` from `<start>` to `<end>` from relevant DB. This is checked by fetching subsequence from DB and calculating md5, and comparing to calculated md5 of unaligned `S` from `SEED` file.

### Changes to Perl code required to get info on seed sequences into rfmake output files (`outlist`, `species`, `taxinfo` etc.) files, so curators see seed seq info alongside Rfamseq-Genomes hits:
  1. `SEEDTBLOUT` and `SEEDSCORES` added to SVN files
  2. `rfsearch.pl` now searches fasta-ized version of `SEED` in addition to Rfamseq-Genomes and reversed db
  3. `rfmake.pl` now outputs `SEEDTBLOUT` and `SEEDSCORES`, containting seed seq taxonomic info from RfamLive `rfamseq` and `taxonomy` tables if `S` exists there, or fetched from GenBank DB and NCBI taxonomy DB if not. `Bio::Rfam::FamilyIO::fetch_seed_sequence_info()`)

### Changes to RfamLive updates by rfci.pl to maintain information on seed sequences not in Rfamseq-Genomes:
 1. `seed_regions` table is updated for all seed seqs (`search->delete()` then `populate()`)
 2. `rfamseq` table is updated by adding new `S` with `<name>` not yet in table (`populate()`)
 3. `taxonomy` table is always updated for all taxid for all seed seqs (`update_or_create()`)
 4. `rnacentral_matches` is always updated for all seed seqs (`update_or_create()') by checking via md5 if an exact match exists in RNAcentral
 

     

TO BE COMPLETED