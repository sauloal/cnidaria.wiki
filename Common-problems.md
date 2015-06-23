# Common problems:
## Error when running make
Why are you running make? do you really want to compile from source?
If so, you have to install all system requirements in the [[Compile]] page

## Error running make test
```
error 2
Killed
```

You probably don't have enough RAM memory to perform the analysis.
you can try using:
``` bash
SAMPLEDATA=1 make test
```

as a long term solution, please use a computer with more RAM or edit scripts/jf_opts and edit the HASH_SIZE parameter for your k-mer of interest. for example, change from 21 mers hash size from 1G to 512M

