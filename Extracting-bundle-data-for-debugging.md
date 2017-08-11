There are rare situations where a particular input data configuration (read alignments + reference annotation in a genomic region) might cause StringTie to crash or produce inadequate results. StringTie groups overlapping alignments and reference annotations into _bundles_, and each bundle is processed individually by StringTie in order to infer the _assembled transcripts_ for each bundle.

In the rare event of a StringTie program crashing during processing of a bundle, we should identify the bundle (i.e. the genomic region) which triggered the program failure. Since StringTie is generally run with multiple threads (a value >1 for the `-p` option), multiple bundles might be processed at the time of the crash, so the log file (generated with the `-v` option) will not accurately show which bundle caused the crash. So the next step in the attempt of debugging StringTie for such situations would be to re-run StringTie on the same data, with the same command line options _except_ the `-p` option which should no longer be used for debugging purposes here, while adding the `-v` option so this output of stringtie will look something like this (the last few lines):
```
[08/05 11:39:39]>bundle chr21:5011799-5017150(8) (1 guides) loaded, begins processing...
[08/05 11:39:39]^bundle chr21:5011799-5017150(8) done (1 processed potential transcripts).
[08/05 11:39:39]>bundle chr21:5018461-5244053(4619) (30 guides) loaded, begins processing...
Segmentation fault
```
In the example above the bundle causing the crash seems to be `chr21:5018461-5244053`. Admittedly it also possible (though unlikely) that the crash was caused by the data loading thread which might have encountered some malformed data while preparing the next bundle. This "loading thread" is reading the alignments while the current bundle is being processed; this loading thread cannot be disabled at run time and it has nothing to do with the `-p` option. However, this is very unlikely to be the cause of a StringTie crash (unless the input BAM file was corrupted for some reason; `samtools` can be used to check for that), so for the reminder of this article we'll assume that the problem (possible bug) is with the bundle being processed. 

In order to help developers investigate the StringTie failure on a particular bundle, one should pull all the read alignments from that bundle into a smaller BAM file and share only this smaller BAM file with the developers, if possible. Additionally, if reference annotation was used with the `-G` option, all the "guides" (reference transcripts)  in that bundle should also be pulled in a smaller GFF file and shared with the developers. 

Assuming that the original BAM file was called `sample1.bam` and the reference genome annotation file was called `gencode.gtf`, the following commands can be used to generate the smaller BAM and GFF files for the bundle in the example above:
* Make sure the .bam file is indexed:

`samtools index sample1.bam`

* Extract the alignments from that bundle:

`samtools -b view sample1.bam chr21:5018461-5244053 > bundle_c21.bam`

* Also extract the reference annotation (if any) for that bundle:

`gffread -r chr21:5018461-5244053 -o- gencode.gtf | gzip -c > bundle_c21.gff.gz`

The 2 files obtained above `bundle_c21.bam` and `bundle_c21.gff.gz` should be sent to the developer for debugging (if any of these are larger than a few megabytes, sending these files as e-mail attachments might not work, using a file storage/sharing service like Dropbox, Box or Google Drive etc. is generally the better option).

For larger files and if using a file storage/sharing service is not easy, we can also provide a FTP server for the user 
to upload such files. Please send an e-mail to `gpertea@jhu.edu` if you want to use this FTP upload option and I'll provide detailed instructions for uploading files to our FTP server.
 
