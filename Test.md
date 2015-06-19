# How to test
Either inside Docker or in your own installation:
<pre> make test
</pre>

It will decompress 15 fungi genomes, extract their 21-mers and run cnidaria on it. 
The test takes approx. 30 min to run
 The raw data amounts to 301 Mb
 The Jellyfish data amounts to 2.0 Gb
 The Cnidaria data amounts to 1.7 Mb

The output should be:
Input fasta and Jellyfish databases:
<pre>$ ls -sh1 test/data/fungi
total 2.3G
4.0K Aspergillus_fumigatus_uid14003
 29M Aspergillus_fumigatus_uid14003.fasta
189M Aspergillus_fumigatus_uid14003.fasta.21.jf
4.0K Aspergillus_fumigatus_uid14003.fasta.21.jf.timming
4.0K Aspergillus_fumigatus_uid14003.sh
4.0K Aspergillus_nidulans_FGSC_A4_uid13961
 29M Aspergillus_nidulans_FGSC_A4_uid13961.fasta
194M Aspergillus_nidulans_FGSC_A4_uid13961.fasta.21.jf
4.0K Aspergillus_nidulans_FGSC_A4_uid13961.fasta.21.jf.timming
4.0K Aspergillus_nidulans_FGSC_A4_uid13961.sh
4.0K Aspergillus_niger_CBS_513_88_uid19263
 33M Aspergillus_niger_CBS_513_88_uid19263.fasta
226M Aspergillus_niger_CBS_513_88_uid19263.fasta.21.jf
4.0K Aspergillus_niger_CBS_513_88_uid19263.fasta.21.jf.timming
4.0K Aspergillus_niger_CBS_513_88_uid19263.sh
4.0K Aspergillus_oryzae_RIB40_uid28175
 36M Aspergillus_oryzae_RIB40_uid28175.fasta
246M Aspergillus_oryzae_RIB40_uid28175.fasta.21.jf
4.0K Aspergillus_oryzae_RIB40_uid28175.fasta.21.jf.timming
4.0K Aspergillus_oryzae_RIB40_uid28175.sh
4.0K Candida_dubliniensis_CD36_uid38659
 15M Candida_dubliniensis_CD36_uid38659.fasta
 93M Candida_dubliniensis_CD36_uid38659.fasta.21.jf
4.0K Candida_dubliniensis_CD36_uid38659.fasta.21.jf.timming
4.0K Candida_dubliniensis_CD36_uid38659.sh
4.0K Candida_glabrata
4.0K Candida_glabrata_CBS138_uid12376
 12M Candida_glabrata_CBS138_uid12376.fasta
 81M Candida_glabrata_CBS138_uid12376.fasta.21.jf
4.0K Candida_glabrata_CBS138_uid12376.fasta.21.jf.timming
4.0K Candida_glabrata_CBS138_uid12376.sh
 12M Candida_glabrata.fasta
 81M Candida_glabrata.fasta.21.jf
4.0K Candida_glabrata.fasta.21.jf.timming
4.0K Candida_glabrata.sh
4.0K Cryptococcus_gattii_WM276
 18M Cryptococcus_gattii_WM276.fasta
118M Cryptococcus_gattii_WM276.fasta.21.jf
4.0K Cryptococcus_gattii_WM276.fasta.21.jf.timming
4.0K Cryptococcus_gattii_WM276.sh
4.0K Cryptococcus_neoformans_var_JEC21_uid10698
 19M Cryptococcus_neoformans_var_JEC21_uid10698.fasta
122M Cryptococcus_neoformans_var_JEC21_uid10698.fasta.21.jf
4.0K Cryptococcus_neoformans_var_JEC21_uid10698.fasta.21.jf.timming
4.0K Cryptococcus_neoformans_var_JEC21_uid10698.sh
4.0K Kluyveromyces_lactis_NRRL_Y-1140_uid12377
 11M Kluyveromyces_lactis_NRRL_Y-1140_uid12377.fasta
 71M Kluyveromyces_lactis_NRRL_Y-1140_uid12377.fasta.21.jf
4.0K Kluyveromyces_lactis_NRRL_Y-1140_uid12377.fasta.21.jf.timming
4.0K Kluyveromyces_lactis_NRRL_Y-1140_uid12377.sh
 44K Neurospora_crassa_uid132
 37M Neurospora_crassa_uid132.fasta
250M Neurospora_crassa_uid132.fasta.21.jf
4.0K Neurospora_crassa_uid132.fasta.21.jf.timming
4.0K Neurospora_crassa_uid132.sh
4.0K Saccharomyces_cerevisiae_uid128
 12M Saccharomyces_cerevisiae_uid128.fasta
 77M Saccharomyces_cerevisiae_uid128.fasta.21.jf
4.0K Saccharomyces_cerevisiae_uid128.fasta.21.jf.timming
4.0K Saccharomyces_cerevisiae_uid128.sh
   0 Schizosaccharomyces_pombe_uid127
 13M Schizosaccharomyces_pombe_uid127.fasta
 82M Schizosaccharomyces_pombe_uid127.fasta.21.jf
4.0K Schizosaccharomyces_pombe_uid127.fasta.21.jf.timming
4.0K Schizosaccharomyces_pombe_uid127.sh
4.0K Yarrowia_lipolytica_CLIB122_uid12414
 20M Yarrowia_lipolytica_CLIB122_uid12414.fasta
134M Yarrowia_lipolytica_CLIB122_uid12414.fasta.21.jf
4.0K Yarrowia_lipolytica_CLIB122_uid12414.fasta.21.jf.timming
4.0K Yarrowia_lipolytica_CLIB122_uid12414.sh
4.0K Zygosaccharomyces_rouxii_CBS_732_uid39573
9.5M Zygosaccharomyces_rouxii_CBS_732_uid39573.fasta
 65M Zygosaccharomyces_rouxii_CBS_732_uid39573.fasta.21.jf
4.0K Zygosaccharomyces_rouxii_CBS_732_uid39573.fasta.21.jf.timming
4.0K Zygosaccharomyces_rouxii_CBS_732_uid39573.sh
</pre>

The output:
<pre>
$ ls test/out/
Makefile
test/

$ ls test/out/test/
total 1.2M
 12K Makefile
 28K test_0001_0001.cnm
 16K test_0001_0001.json
4.0K test_0001_0001.json.count.csv
4.0K test_0001_0001.json.csv
4.0K test_0001_0001.json.no_scale.jaccard_dissimilarity.matrix
4.0K test_0001_0001.json.no_scale.jaccard_dissimilarity.nj
 72K test_0001_0001.json.no_scale.jaccard_dissimilarity.nj.png
4.0K test_0001_0001.json.no_scale.jaccard_dissimilarity.nj.tree
4.0K test_0001_0001.json.no_scale.jaccard_dissimilarity_sqrt.matrix
4.0K test_0001_0001.json.no_scale.jaccard_dissimilarity_sqrt.nj
 76K test_0001_0001.json.no_scale.jaccard_dissimilarity_sqrt.nj.png
4.0K test_0001_0001.json.no_scale.jaccard_dissimilarity_sqrt.nj.tree
4.0K test_0001_0001.json.no_scale.jaccard_dissimilarity_sqrt.upgma
 76K test_0001_0001.json.no_scale.jaccard_dissimilarity_sqrt.upgma.png
4.0K test_0001_0001.json.no_scale.jaccard_dissimilarity_sqrt.upgma.tree
4.0K test_0001_0001.json.no_scale.jaccard_dissimilarity.upgma
 76K test_0001_0001.json.no_scale.jaccard_dissimilarity.upgma.png
4.0K test_0001_0001.json.no_scale.jaccard_dissimilarity.upgma.tree
   0 test_0001_0001.json.pngok
416K test_0001_0001.log
   0 test_0001_0001.ok
4.0K test.all.count.csv
8.0K test.all.csv
   0 test.cnm
   0 test.json
4.0K test.json.count.csv
4.0K test.json.csv
4.0K test.json.no_scale.jaccard_dissimilarity.matrix
4.0K test.json.no_scale.jaccard_dissimilarity.nj
 72K test.json.no_scale.jaccard_dissimilarity.nj.png
4.0K test.json.no_scale.jaccard_dissimilarity.nj.tree
4.0K test.json.no_scale.jaccard_dissimilarity_sqrt.matrix
4.0K test.json.no_scale.jaccard_dissimilarity_sqrt.nj
 72K test.json.no_scale.jaccard_dissimilarity_sqrt.nj.png
4.0K test.json.no_scale.jaccard_dissimilarity_sqrt.nj.tree
4.0K test.json.no_scale.jaccard_dissimilarity_sqrt.upgma
 76K test.json.no_scale.jaccard_dissimilarity_sqrt.upgma.png
4.0K test.json.no_scale.jaccard_dissimilarity_sqrt.upgma.tree
4.0K test.json.no_scale.jaccard_dissimilarity.upgma
 72K test.json.no_scale.jaccard_dissimilarity.upgma.png
4.0K test.json.no_scale.jaccard_dissimilarity.upgma.tree
   0 test.json.pngok
4.0K test.log
   0 test.ok
</pre>

The phylogenetic trees:
<pre>
$ cat test.json.no_scale.jaccard_dissimilarity.nj.tree
                              /-Cryptococcus neoformans var JEC21 uid10698
                    /edge.0--|
                   |          \-Cryptococcus gattii WM276
                   |
          /edge.4--|                              /-Aspergillus niger CBS 513 88 uid19263
         |         |                    /edge.1--|
         |         |          /edge.2--|          \-Aspergillus oryzae RIB40 uid28175
         |         |         |         |
         |          \edge.3--|          \-Aspergillus fumigatus uid14003
         |                   |
         |                    \-Aspergillus nidulans FGSC A4 uid13961
         |
-root----|          /-Neurospora crassa uid132
         |-edge.5--|
         |          \-Yarrowia lipolytica CLIB122 uid12414
         |
         |                    /-Candida dubliniensis CD36 uid38659
         |          /edge.9--|
         |         |         |          /-Zygosaccharomyces rouxii CBS 732 uid39573
         |         |          \edge.8--|
         |         |                   |          /-Kluyveromyces lactis NRRL Y-1140 uid12377
          \edge.10-|                    \edge.7--|
                   |                             |          /-Candida glabrata CBS138 uid12376
                   |                              \edge.6--|
                   |                                        \-Saccharomyces cerevisiae uid128
                   |
                    \-Schizosaccharomyces pombe uid127
</pre>

Newick tree
<pre>
$ cat test.json.no_scale.jaccard_dissimilarity.nj
(((Cryptococcus_neoformans_var_JEC21_uid10698:0.0178604557174,Cryptococcus_gattii_WM276:0.0173134981567):0.4993077284,(((Aspergillus_niger_CBS_513_88_uid19263:0.345930782661,Aspergillus_oryzae_RIB40_uid28175:0.346370249728):0.034782079948,Aspergillus_fumigatus_uid14003:0.385379378235):0.0393350255391,Aspergillus_nidulans_FGSC_A4_uid13961:0.426129781102):0.0548021380182):0.0111478680149,('Neurospora crassa uid132':0.432396815528,Yarrowia_lipolytica_CLIB122_uid12414:0.44897381579):0.0177549831691,((Candida_dubliniensis_CD36_uid38659:0.416702677849,(Zygosaccharomyces_rouxii_CBS_732_uid39573:0.408443601479,(Kluyveromyces_lactis_NRRL_Y-1140_uid12377:0.395501824207,(Candida_glabrata_CBS138_uid12376:0.383440146903,Saccharomyces_cerevisiae_uid128:0.373946775161):0.0135771064445):0.0234388374394):0.0488771035835):0.0164746506052,Schizosaccharomyces_pombe_uid127:0.469881795743):0.013057881288);
</pre>

Image:
![](https://raw.githubusercontent.com/sauloal/cnidaria/gh-pages/test_0001_0001.json.no_scale.jaccard_dissimilarity.nj.png)


https://raw.githubusercontent.com/sauloal/cnidaria/gh-pages/test_0001_0001.json.no_scale.jaccard_dissimilarity.nj.png