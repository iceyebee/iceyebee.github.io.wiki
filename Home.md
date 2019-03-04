Welcome to the iceyebee.github.io wiki!

*** 
### Setting Up Work Environment 
* Project management: _Trello_ <br>
* Terminal interface: _iTerm2_ <br>
* Google cloud setup & login: `ssh -i .ssh/id_rsa <username>@<ip address>`
* Note taking: Markdown language <br>
[Practice board](https://hackmd.io) <br>
[Quick sheet on markdown language](https://guides.github.com/features/mastering-markdown/)
***

### BWA Tutorials <br>
* [Background and BW Transform Principles](https://docs.google.com/presentation/d/1trQgr9fjwnibkguxhT4usiOU3Zxzp0y1Glz9wSuZQMI) <br>
* [FASTQ reads & .sam files](https://docs.google.com/presentation/d/1Bq0FLGHmicBMbadTXGUUEq6huPAy1pzqxshzmOU1kpo) <br>

[Click here to view all slides](https://drive.google.com/drive/folders/1_U1zD3uMY9bSgn4GNoUO4BDQUMVBhboa) (Google drive files) <br>
***

### NGS Tools <br>
* bam mem: <br>
**Generate SAM file**: `<program_name> -t# <reference_sequence> (FA data) <read1> <read2> (FASTQ files)` **>** `<sample_name>.sam` <br> [Original bwa code (GItHub page)](https://github.com/lh3/bwa)
* samtools: <br>
**Generate BAM file**: `<program_name> view -@# -bS` -o `<sample_name>.bam` <br>
**Viewing**: Because BAM is a binary file format, it needs to be viewed with the **samtools view** command. <br> &nbsp; One way to view it is: `samtools view <sample_name>.bam | less -S` <br>
* sambamba: <br>
`<program_name> sort -p -t# -m#G --tmpdir=/xxx/tmp <sample_name>.bam -o <sample_name>_sorted.bam` <br> 
`<program_name> flagstat -p -t# <sample_name>_sorted.bam > <sample_name>_sorted.stats`

***
### Working with Linux (Linux Commands): <br>
* .bashrc ~ interprets typed input and runs commands <br>
&nbsp;`source .bashrc` <br>
* Ctrl + c ~ stops the program <br>
* Redirecting: <br>

|STDIN|0|
|-----|:-:|
|STDOUT|1|
|STDERR|2| <br>
* pipe command: (~is useful to deal with multiple commands, not applicable to "sequential" commands) <br>
Example: `samtools view <sample_name>.bam | less -S`
* tmux 
* chmod

