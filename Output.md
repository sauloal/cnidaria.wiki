* Output Files
    - [JSON File](#json-file)
    - [Complete File (.cne)](#complete-file-cne)
* [Filter For Presence/Absence](#filter-for-presenceabsence)


# Output Files
## General
0001_0020 means thread 1 out of 20.

```bash
# Results of individual pieces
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
```

**CNE** - a Cnidaria Complete Database file containing both k-mer and presence/absence list

**JSON** - a Cnidaria Summary Database file containing only the matrix of shared/total k-mers counts

**MATRIX** - a jaccard distance matrix calculated from the JSON file

**NJ** - a NEWICK neighbour-joining tree based in MATRIX

**PNG** - a tree image beased in NJ

**.count.csv** - an ASCII art tree based in NJ

**.csv** - an ASCII art tree based in NJ

## JSON File

```bash
{
"num_infiles":3,                 => number of sequences
"num_srcfiles":3,                => number of files (might not be the same as number of sequences)
"num_combinations":0,            => not used
"complete_registers":1406959993, => number of kmers
"min_val":2,                     => minimum number of species having a kmer to generate the JSON report (nothing to do with the CNE report)
"max_val":3,                     => maximum number of species having a kmer to generate the JSON report (nothing to do with the CNE report)
"save_every":1,                  => sampling (1 = no sampliing)
"num_pieces":1,                  => if the merging was split, what was the number of pieces
"piece_num":0,                   => if the merging was split, what is this piece position
"kmer_size":31,                  => kmer size in bp
"kmer_bytes":8,                  => kmer size in bp (2 bits per bp)
"data_bytes":1,                  => size, in bytes, of presence/absence list
"block_bytes":9,                 => size, in bytes, of a block containing k-mer and presence/absence list
"j_offset":1896,                 => jellyfish hashing internals
"j_size":4294967296,             => jellyfish hashing internals
"j_matrices_size":1,             => jellyfish hashing internals 
"j_matrices":[{                  => jellyfish hashing internals
"r":32,
"c":62,
"l":62,
"columns":[4076151366,297922355,2914987773,1818276056,4017113960,2118333886,2094414662,3625528161,
961333575,2834678692,2952312046,4226838616,3262593030,3335110749,2180498335,3545008600,3886083536]}],
"version":8,                       => cnidaria file version
"filetype":"cnidaria/json_matrix", => cnidaria file type
"in_filenames":[                   => input k-mer files
"/home/cnidaria/cnidaria/data/input/spp1.fas.21.jf", 
"/home/cnidaria/cnidaria/data/input/spp2.fas.21.jf", 
"/home/cnidaria/cnidaria/data/input/spp3.fas.21.jf", ],
"src_filenames":[                  => input merge files (might not be the same as k-mer input files
"/home/cnidaria/cnidaria/data/input/spp1.fas.21.jf", 
"/home/cnidaria/cnidaria/data/input/spp2.fas.21.jf", 
"/home/cnidaria/cnidaria/data/input/spp3.fas.21.jf", ],
"num_kmer_total_spp":              => total number of k-mers per species
[351226445,749965518,634623046],
"num_kmer_valid_spp":              => total number of valid k-mers per species ( min_val >= count >= max_val )
[324515342,326347640,4555453], 
"matrix":                          => matrix (num_infiles X num_infiles X num_infiles) of valid k-mers with subcells containing the number of species in which such combination happened
[[[0,0,0],
[0,322007966,2291597],
[0,0,0]]]}
```

## Complete File (.cne)

```bash
[JSON_POS][ [KMER_BYTES][DATA_BYTES] X complete_registers ][JSON][/EOF]

JSON_POS           = [INT64] coordinates, in byte, for JSON in the END of current file
KMER_BYTES         = obtained from JSON (for 31, 8)
DATA_BYTES         = obtained from JSON (for  3, 1)
complete_registers = obtained from JSON
JSON               = JSON string until the end of file (EOF) containing all variables
```

# Filter For Presence/Absence

srcipts cnidaria_cne_filter.py

```bash
exe path        : ../scripts/cnidaria_cne_filter.py
exe abs path    : /home/cnidaria/cnidaria/scripts/cnidaria_cne_filter.py
exe dir         : /home/cnidaria/cnidaria/scripts
venv dir        : /home/cnidaria/cnidaria/scripts/venv/lib
venv dir c      : /home/cnidaria/cnidaria/scripts/venv/lib/libc4.8
venv dir png    : /home/cnidaria/cnidaria/scripts/venv/lib/png
site-package dir: /home/cnidaria/cnidaria/scripts/venv/lib/python2.7/site-packages
 cnidaria reader: importing simplejson
usage: cnidaria_cne_filter.py [-h] [--dry] [--titles TITLES] [--sep SEP]
                              [--out OUT] [--format {fasta,lst,tab}]
                              [--print_every PRINT_EVERY] [--piece PIECE]
                              [--pieces PIECES]
                              [--require [REQUIRE [REQUIRE ...]]]
                              [--requires REQUIRES]
                              [--forbid [FORBID [FORBID ...]]]
                              [--forbids FORBIDS] --infile INFILE

Cnidaria CNE file filter

optional arguments:
  -h, --help            show this help message and exit
  --dry                 Dry run
  --titles TITLES       Titles file
  --sep SEP             List separator
  --out OUT             Output basename (default: out.[format])
  --format {fasta,lst,tab}
                        Output Format (fasta, lst, tab)
  --print_every PRINT_EVERY
                        Piece number
  --piece PIECE         Piece number
  --pieces PIECES       Number of Pieces
  --require [REQUIRE [REQUIRE ...]]
                        Required sample
  --requires REQUIRES   Required samples (comma separated)
  --forbid [FORBID [FORBID ...]]
                        Forbidden sample
  --forbids FORBIDS     Forbidden samples (comma separated)
  --infile INFILE       Input CNE file
```



Example: This will generate a fasta file containing all k-mers present in species 1 and absent in species 2 and 3.

```bash
scripts/cnidaria_cne_filter.py --infile test01.cne --require "Species 01" --forbids "Species 02,Species 03" --out "test01_s1_not_s23"
```