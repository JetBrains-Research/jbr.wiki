Open Genome Location
=====================

You can enter a desired location in Current Range field. Mouse click the field or use  `Main Menu | Navigation | Open Location ...` action.
  
  ![alt text](https://github.com/JetBrains-Research/jbr/wiki/images/open_location/goto_location_field.jp2)

Open Chromosome Range
---------------------

* Enter chromosome name or chromosome location

    Supported formats:
    * `chrName`, e.g. `chr1`, `chrX`
    * `chrName:startOffest-EndOffset`, e.g. `chr15:78764388-78966532`, `chr1:0-197195432`
    
* Press `Enter` / `Return` keyboard key or click `Go` button


Open Gene Name
--------------

* Enter gene name or [Ensembl](http://www.ensembl.org) gene id, e.g. `cd19` or `ENSG00000177455`.

  All gene names from [Ensembl] [GTF](https://www.ensembl.org/info/website/upload/gff.html) genes markup are supported. How to find which GTF file is used see in [Genes Track View](https://github.com/JetBrains-Research/jbr/wiki/Genes-Track-View) section. 


* Press `Enter` / `Return` keyboard key or click `Go` button
  As as result `cd19` gene will be shown and all other genes will be grayed out  
  
  ![alt text](https://github.com/JetBrains-Research/jbr/wiki/images/open_location/goto_gene.jp2)

  Press `Esc` keyboard key to make other genes not grayed. 
    

If you get warning `Unknown location` try some alternative gene name, e.g use [GeneCards](https://www.genecards.org) to find aliases.
  
  
Example: "CD16" gene name isn't supported.
  
![alt text](https://github.com/JetBrains-Research/jbr/wiki/images/open_location/unknown_location_cd16.jp2)

According to GeneCards [CD16 Gene](https://www.genecards.org/cgi-bin/carddisp.pl?gene=FCGR3A&keywords=CD16) is also known as `FCGR3A` and `ENSG00000203747`.  

Gene Name Auto-Completion
-------------------------

JBR can auto-complete Gene name using its prefix.

* Enter gene prefix, e.g. "act"

* Press `Ctrl+Enter` keyboard keys combination

  ![alt text](https://github.com/JetBrains-Research/jbr/wiki/images/open_location/auto_completion.jp2)

* Select gene name (e.g. `actbp1`) using mouse or `↑` `↓` keyboard keys and then `Enter` / `Return` 
* Press `Enter` / `Return` keyboard key or click `Go` button


Multiple Locations Mode
-----------------------

You can view several genome regions side by side in JBR browser. 

* Enter several genes or chromosome ranges names. Items should be comma, semicolon or space separated.  
    
    Example:
    * `actb, cd19, cd14, FCGR3A`
    * `actb; cd19; cd14; FCGR3A`
    * `actb cd19 cd14 FCGR3A`
    * `chr2, chr4:0-100222000, chr1, chr3`
    * `chr5:140009653-140014645,chr16:28940514-28952628, chr7:5560838-5576073`

  ![alt text](https://github.com/JetBrains-Research/jbr/wiki/images/open_location/multiple_genes.jp2)

* Press `Enter` / `Return` keyboard key or click `Go` button

  ![alt text](https://github.com/JetBrains-Research/jbr/wiki/images/open_location/multiple_locs.jp2)


Also, you can use predefined locations sets
  * `genes`: All genes bodies, splicing variants are grouped together
  * `transcript`: All genes transcripts (splicing variants are considered as different locations)
  * `tss`: All genes transcripts promoters area (transcription start site +/- 2000 bp)
  * `tes`: All genes TES (transcription end site +/- 2000 bp)
  * `cds`: Protein coding genes regions
  * `utr3`, `utr5`: Genes transcripts UTRs
  * `exons`, `introns`: All exons / introns
  * `repeats`, `non_repeats`: DNA Repeats locations
  * `cpg_islands`: CpG islands

Additionally, for TSS / TES you could specify custom upstream/downstream offset.
  * `tss[-2000..100]:`: Is region `[TSS - 2000 bp .. TSS + 100 bp]`, where TSS transcription start site.
  * `tes[500]`: Is region `[TES - 500 bp .. TES + 500 bp]`, where TES is transcription end site.


All genes aligned side by side are too long for rendering, you need to zoom in.

![alt text](https://github.com/JetBrains-Research/jbr/wiki/images/open_location/genes_loc.jp2)

![alt text](https://github.com/JetBrains-Research/jbr/wiki/images/open_location/genes_loc_zoomed.jp2)

[Ensembl]:[http://www.ensembl.org]