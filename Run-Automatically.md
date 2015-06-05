# How to run:
from inside cnidaria folder, add "scripts" folder to your PATH by:
    - type, from this folder, every time you open a new terminal

<pre>export PATH=$PWD/scripts:$PATH

</pre>

    - add (only once) cnidaria/scripts to your $HOME/.bashrc and restart (only once) your terminal

<pre>export PATH=$PWD/scripts:$PATH
echo "export PATH=$PWD/scripts:$PATH" >> $HOME/.bashrc
</pre>

## choose kmer size
Edit scripts/jf_opts and select k-mer size

## verify if samtools is installed (_only if working with BAM/CRAM_)
**Make sure samtools is in your PATH**
<pre>
samtools
</pre>

## how to generate jf database files:
*   jf_from_fasta.sh converts FASTA to JF.
*   jf_from_fastq.sh converts FASTA to JF.
*   jf_from_cram.sh converts CRAM to JF (requires samtools >= 1.1 in PATH).
*   jf_from_bam.sh converts BAM to JF (requires samtools >= 1.1 in PATH).


## Go to the folder where your fasta files are:
Run ./run.sh

It will search for all fasta/cram/bam under the current folder and convert them to JF.

### Create a filelist.csv file

Create a filelist.csv file, a tab delimited file containg the name of your JF files and their "pretty" name:

<pre>/home/user/cnidaria/data/input/spp1.fas.21.jf	Species 01
/home/user/cnidaria/data/input/spp2.fas.21.jf	Species 02
/home/user/cnidaria/data/input/spp3.fas.21.jf	Species 03
/home/user/cnidaria/data/input/spp4.fas.21.jf	Species 04
/home/user/cnidaria/data/input/spp5.fas.21.jf	Species 05
</pre>

### Create a test_def.csv file

Create a test_def.csv file, a tab delimited file containing the run names

<pre>test01	/home/user/cnidaria/data/input/spp1.fas.21.jf
test01	/home/user/cnidaria/data/input/spp2.fas.21.jf
test01  /home/user/cnidaria/data/input/spp3.fas.21.jf
test01  /home/user/cnidaria/data/input/spp4.fas.21.jf
test01  /home/user/cnidaria/data/input/spp5.fas.21.jf
</pre>

## Run

### Automatically

#### Create a Makefile

Create a Makefile for your runs by using scripts/gen_mkfile.py.

It will create a Makefile for your analysis calling all programs in the correct order for: split, calculate, merge, generate statistics and plot graphs in one go

<pre>$ scripts/gen_mkfile.py -h
#usage: gen_mkfile.py [-h] [-thr [NUM_THREADS]] [-min [MINVAL]]
#                     [-se [SAVE_EVERY]] [-me] [-nm] [-ec] [-nem]
#                     file_list def_file out_dir kmer_size num_pieces

# ./gen_mkfile.py file_list def_file out_folder kmer_size number_of_pieces
$ ./gen_mkfile.py /home/user/cnidaria/data/filelist.csv \
  /home/user/cnidaria/data/test_def.csv \
  /home/user/cnidaria/data/output 21 20
</pre>

#### Run Makefile

Go to the output folder ( /home/user/cnidaria/data/output ) and run:

<pre>$ make all
</pre>

Or do a specific run:

<pre>$ make test01
</pre>

the makefile contains:

<pre># Run Cnidaria for each of the pieces
ulimit -c unlimited && time /home/user/cnidaria/scripts/cnidaria.py --export-complete \
--num-pieces 20 --piece-num 1 --outfile test01 /home/user/cnidaria/data/input/spp{1,2,3,4,5}.fas.21.jf

# Merge all the pieces
ulimit -c unlimited && time /home/user/cnidaria/scripts/cnidaria.py --export-complete \
--num-pieces 20 --merge-only --outfile test01 /home/user/cnidaria/data/input/spp{1,2,3,4,5}.fas.21.jf

# Create statistics of the results
/home/user/cnidaria/scripts/cnidaria_stats.py test01_0001_0020.json /home/user/cnidaria/data/filelist.csv
...
/home/user/cnidaria/scripts/cnidaria_stats.py test01_0020_0020.json /home/user/cnidaria/data/filelist.csv

# Verify if the merging occured well
/home/user/cnidaria/scripts/verify_csvs.py test01_00{01,02,...,19,20}_0020.json.csv test01.json.csv

# Merge statistics in single files
cat test*.json.csv               > test01.all.csv
cat test01_*_0020.json.count.csv > test01.all.count.csv

# Convert trees into PNG
/home/user/cnidaria/scripts/newick_to_png.py test01_00{01,02,...,19,20}_0020.json.no_scale.jaccard_dissimilarity.nj
</pre>

The output files are:

<pre># Results of individual pieces
test01_0001_0020.cne
test01_0001_0020.cnm
test01_0001_0020.json
test01_0001_0020.json.count.csv
test01_0001_0020.json.csv
test01_0001_0020.json.no_scale.jaccard_dissimilarity.matrix
test01_0001_0020.json.no_scale.jaccard_dissimilarity.nj
test01_0001_0020.json.no_scale.jaccard_dissimilarity.nj.png
test01_0001_0020.json.no_scale.jaccard_dissimilarity.nj.tree

# Global results
test01.all.count.csv
test01.all.csv
test01.cne
test01.cnm
test01.json
test01.json.count.csv
test01.json.csv
test01.json.no_scale.jaccard_dissimilarity.matrix
test01.json.no_scale.jaccard_dissimilarity.nj
test01.json.no_scale.jaccard_dissimilarity.nj.png
test01.json.no_scale.jaccard_dissimilarity.nj.tree
</pre>

**CNE** - a Cnidaria Complete Database file containing both k-mer and presence/absence list

**JSON** - a Cnidaria Summary Database file containing only the matrix of shared/total k-mers counts

**MATRIX** - a jaccard distance matrix calculated from the JSON file

**NJ** - a NEWICK neighbour-joining tree based in MATRIX

**PNG** - a tree image beased in NJ

**TREE** - an ASCII art tree based in NJ

#### To create HTML report

<pre>$ /home/user/cnidaria/scripts/report/stats_report.py test01.json \
  /home/user/cnidaria/data/filelist.csv \
  test01.json.no_scale.jaccard_dissimilarity.nj

#which will generate:
#test01_kmer_stats_report.html
</pre>
