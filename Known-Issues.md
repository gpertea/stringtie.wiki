* v1.0.1 has problems parsing some new Ensembl **GTF** files when they contain records/lines without transcript_id (e.g. gene definition lines). This will be corrected in the next version but until then a quick solution is to create a new GTF file with only the lines that have the transcript_id attribute, something like this:

`fgrep -w transcript_id Homo_sapiens.GRCh38.78.gtf \`  
` > Homo_sapiens.GRCh38.78.transcripts.gtf`

Then use the new file with the -G option in stringtie, instead of the original Ensembl GTF - all the transcript definitions will be kept intact. 
