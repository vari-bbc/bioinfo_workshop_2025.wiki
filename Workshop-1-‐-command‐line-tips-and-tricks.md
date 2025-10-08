For all the following commands in this section, we assume that you are in
`/varidata/researchtemp/hpctmp/bbc_workshop_2025/day1B/`.

If not, you can navigate there by running:

***

```sh

cd /varidata/researchtemp/hpctmp/bbc_workshop_2025/day1B/
```


# Pipe "|"

In Linux, a pipe is a mechanism that allows the standard output (stdout) of one command or process to be directed into the standard input (stdin) of another command or process. This creates a “pipeline” of commands where data flows sequentially from one to the next, such as:

`command 1 | command 2 | command 3`           

In the above pipeline, the output from command 1 is used as input for command 2, and the output from command 2 is used as input for command 3.

Pipe `|` in Linux functions very similarly as pipe operators in R: `%>%` or `|>` .         



Below, we use pipe to get information that we are interested from a meta sheet from a GEO RNA-seq dataset. It is downloaded from GEO [GSE123235](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE123235).   


### Commands of pipe examples:

`cd /varidata/researchtemp/hpctmp/bbc_workshop_2025/day1B`             

`cd RNA_seq_GSE123235/samplesheet`

`cat SraRunTable_workshop.csv | cut -d"," -f 1-8 | head`


The above command shows the first 10 rows of the meta file. Note, this file is comma delimited (ends with .csv), and we used `cut` to cut out certain sections of the standard input (stdin), and we specify delimiter as ",". We only showing the first 8 fields/columns.          




Try another pipe of commands:  
`cat SraRunTable_workshop.csv | cut -d"," -f 1-8 | grep -i "LCMV" | wc -l`      
Here, we are counting how many samples were infected with LCMV (note, one row represents one sample).                    



Lastly, if we want to direct the stdin into a new file, we can use direct `>`, then a file name.     
`cat SRR8269907_1.fastq.gz SRR8269911_1.fastq.gz | gzip > combined_CD8_LCMV.fastq.gz`  
Above pipe and direct combined two fastq files from two biological samples and zipped them into a new file `combined_CD8_LCMV.fastq.gz`.



* * *



***
# stdin, stdout, and stderr

These three are default data streams used by computer programs, especially in Unix-like systems. They are separate channels that a program uses to send information to the user or another program.  
**stdout**: normal program output (things you usually want to process or save).  
**stderr**: error/diagnostic messages (things you usually want to see even if you redirect stdout).

Try:  
`cat SraRunTable_workshop.csv`  
The stdout is the content of the file.

Now try:  
`cat missing`  
The stderr shows "No such file or directory".

You might want stdout and sterr going to different files.

`> file` → stdout to file

`2> file` → stderr to file

`&> file` → (bash) stdout+stderr to file

`2>&1` → make stderr follow wherever stdout goes

Try:  
`grep "LCMV" SraRunTable_workshop.csv > matches.tsv 2> errors.log`  
Since it worked, so you will be lines with LCMV in matches.tsv, and nothing in errors.log

Now try:  
`grep "LCMV" missing.tsv > matches.tsv 2> errors.log`  
Now you see there is nothing in matches.tsv, and "No such file or directory" in errors.log.

* * *

# Single, double quote, and escape

**Single qutoe**: preserves the literal value of each character within the quotes, Single quotes won't interpolate anything  
**Double quote**: Double quote preserves the literal value of all characters within the quotes, with the exception of \$, \`, .

Try following commands:  
`echo "$HOME"`  
`echo '$HOME'`  
What differences did you see?  
Note, `$HOME` in Linux is environment variable that stores the absolute path to the current user's home directory.

**Escaping** is how you tell the shell “treat this special character literally.”  
Let's see how the following examples:  
`echo "He said \"Hello\" to me"`  
`echo "He said "Hello" to me"`  
`echo 'He said \"Hello\" to me'`  
The reason that the second one does not work is because the shell thinks the string ends at the second ". We will cover escape more in the regex later.

✅ Rule of thumb:

Use single quotes '...' when you want the string exactly as typed.

Use double quotes "..." when you want to allow variables or commands inside.

* * *

# regex

Regex is one of the most important features in Linux and modern programming. It is a broad topic, we will only cover the basics here and show you some typical usage in Bioinformatics.

The main command we will be using in this section is `grep`.  
There are a few flavors of grep:

- Basic Regular Expressions (BRE): Include basic metacharacters (^, \$, ., \[\], \*)
- Extended Regular Expressions (ERE): Add support for additional metacharacters ((, ), {, }, ?, +, |)
- Perl compatible regular expression (PCRE). It is an advanced regex flavor that extends standard regex with powerful features like \\d, \\w, lookaheads, lookbehinds, and non-greedy quantifiers.

We will be using Extended Regular Expressions in our examples below.  
You already seen how we used `grep` to search for LCMV samples in the meta file:  
`grep "LCMV" /varidata/researchtemp/hpctmp/bbc_workshop_2025/day1B/RNA_seq_GSE123235/samplesheet/SraRunTable_workshop.csv`

***Anchors:*** ^ start, \$ end, \\b word boundary (PCRE).  
`cat /varidata/researchtemp/hpctmp/bbc_workshop_2025/day1B/genomes/gencode.vM38.pc_transcripts.fa | grep -E "^>" | wc -l`  
This will only search the ">" at the begining of each line for each gene sequences.

***Quantifiers:*** specifies how many times the preceding character, group must occur:  
Some commonly used ones  
![Screenshot 2025-10-02 at 10.12.43 AM.png](:/e8a0c28fb22349d48b7726b5e78caa8b)

Let's use this to find poly A tails from genes:  
`cat /varidata/researchtemp/hpctmp/bbc_workshop_2025/day1B/genomes/gencode.vM38.pc_transcripts.fa | grep -E "A{20,}$"`  
Note, we are using the end anchor "\$" and find at least 20 As in the transcript sequences.

***Alternation:*** lets you match one pattern or another using `|` operator.  
`cd /varidata/researchtemp/hpctmp/bbc_workshop_2025/day1B/RNA_seq_GSE123235/raw_data`  
`ls | grep -E 'SRR[0-9]{7,}_(1|2)\.fastq$'`  
This wil match read 1 and read 2 files. Note the quantifier we used.

***Character classes***:  
`[0-9]`→ matches any digit from 0-9  
`[a-z]` → matches any lowercase letter.  
`[A-Z]` → matches any lowercase letter.  
\[a-zA-Z\]→ matches any letters.  
Combine character class with quantifiers, we can match lots of things:  
`cat /varidata/researchtemp/hpctmp/bbc_workshop_2025/day1B/RNA_seq_GSE123235/samplesheet/ SraRunTable_workshop.csv | grep -E "[A-Z]{3,}[0-9]+"`  
This will catch accession numbers, project numbers.

***Lastly, metacharacters***: metacharacters are the special symbols that don’t just mean themselves but have a special function in defining search patterns. If you want to match any of them, you need escape.  
Some common metacharacters:  
![Screenshot 2025-10-02 at 9.52.18 AM.png](:/a3283b30e16a4f59b1085597a0eab2b1)


**Further reading**: NEED TO FIND one.

**Great tool**: [regex101](https://regex101.com/)

* * *

# Exercise 2

Let's put what we learned to use! Go to [regex101](https://regex101.com/) to create a regex to match all the fastq file names below: sequences downloaded from European Nucleotide Archive (ENA) have file names start with ERR, and files from Sequence Read Archive (SRA) they start with SRR in `RNA_seq_GSE123235/raw_data`.   

Please pay attention to the variation in file names: paried end reads (1 and 2, or r1 and r2, or R1 and R2); single end reads; zipped, and not zipped; files ends with "fastq.gz" or "fq.gz" 
`SRR8269921_1.fastq.gz`
`SRR8269921_2.fastq.gz`
`SRR8269921_r1.fastq.gz`
`SRR8269921_R2.fastq.gz`
`ERR13925021.fastq.gz`
`ERR13925021.fq.gz`
`SRR8269959_1.fastq`

Your regex should consider all these sitautions. 


* * *

# Wildcards, brace expansion

Wildcards are special characters that represent one or more other characters in file and directory names.
They’re most often used in commands like ls, cp, mv, rm, etc.
Here are some most commonly used wildcards:
![Screenshot 2025-10-04 at 11.15.03 PM.png](:/69845f47e0de4d63b516eb22b206a730)
You can list all the files in raw_data in raw_data that ends with fastq.gz
`ls *.fastq.gz`
If you want to list both forward and reverse reads of SRR8269914:
`ls SRR8269914_[12].fastq.gz`

* * *

# Symlinks

A symlink (symbolic link) in Linux is a shortcut or reference that points to another file or directory.  

You can link to a directory:
`ln -s ../genomes/ genomes`
Or a file:
`ln -s ../genomes/gencode.vM38.pc_transcripts.fa hg38.fa`

You can remove symlink:
`rm hg38.fa`
`rm genomes` Note, not rm genomes/

* * *

# xargs
xargs executes commands from standard input — it takes output from one command (like a list of files) and passes it as arguments to another command. It’s super useful when a command doesn’t accept input through a pipe directly.

Below, we list the meta sheets from ENA and SRA (note they have different file exrensions), and count number of lines in each file.
`cd RNA_seq_GSE123235/samplesheet`
`ls *.[ct]sv | xargs wc -l`
*Note*: we used brace expasnion to match both .tsv and .csv files.

***

# rsync
`rsync`: **r**emote **sync**hronization. It is a powerful Linux command to copy and synchronize files or directories — locally or remotely — while transferring only the differences.

Syntax:
`rsync [options] source destination`

The most comonly used options are:
![Screenshot 2025-10-05 at 2.19.58 PM.png](:/fa17bc47e2f048d5b5414dfed1a16a60)
Let's try to rsync a dir to back up:


⚡ ***Pro Tips***

Always use ``/`` carefully at the end of source dir:

`rsync -av /source /dest` → copies /source into /dest/source

`rsync -av /source/ /dest`→ copies contents of /source into /dest


🗂️ Think of it like moving boxes:

/source → moving the whole box (folder)

/source/ → moving what’s inside the box (the contents)


* * *

# Editing files with awk
`awk` is a text-processing tool that reads input line by line, splits each line into fields, and lets you filter, transform, or summarize data easily — especially from tables, tsv and csv files.

syntax:
`awk 'pattern { action }' file

$1, $2, $3 = first, second, third field
$0 = whole line

***Print specific columns***
`cd RNA_seq_GSE123235/samplesheet`
`awk '{print $1, $2}' PRJEB34105.tsv  | head`
This can be super useful if we want to rearrange columns:
`awk '{print $4, $2}' PRJEB34105.tsv  | head`

Set a different filed separater:
`awk -F, '{print $1, $3}' data.csv`
F stands for field separator.

***Conditional filtering***
Print the accession number of samples from LCMV. 
 `awk -F"," '/LCMV/ {print $1}' SraRunTable_workshop.csv`

 ***Do math***
 Print library size for a gene count table:
`cd RNA_seq_GSE123235/results/gene_counts`
`awk '{sum += $3} END {print "Total:", sum}' GSE123235_rawCount.txt`
This will print the summutation of all gene counts from column 3 (LCMV_Cp1_Tim3 sample). 


# Bash safety options
At some point, you will want to do some coding using a bash script -- simply a text file that contains a series of commands you would normally type in a Linux terminal.

When you execute multiple commands, you need some guard rails, such as:
`set -euo pipefail`
- -e: stop on error
- -u: stop on unset variable
- -o pipefail: catch pipeline errors

Let's try to create one:
* * *
Go to your home dir:
`cd ~`
`mkdir bbc_workshop_2025`
`cd bbc_workshop_2025`
`touch script.sh`

Now, you should be able to see bash.sh in "file exploer" on the left hand side under directory bbc_workshop_2025. 

Drag first_bash.sh to the editing area. 

Copy the following into first_bash.sh
```
#!/bin/bash
set -u
fastq="/varidata/researchtemp/hpctmp/bbc_workshop_2025/day1B/RNA_seq_GSE123235/raw_data/SRR8269959_1.fastq"`
grep "AA" ${fstq} > matched_AA.txt
``````

Then in Terminal, type `bash script.sh`. See what is happening. 
Now, comment (adding "#" to the begining of the line) `set -u` and see what the script does. 

Similarly, the other two Bash safety options stops the script when it encouters any error in a commnad, so your script is more reliable and less likely to silently fail.

This might be a good source for this:
https://data-skills.github.io/unix-and-bash/03-bash-scripts/index.html






* * *

# 	Add one more excercise
Here we have two scripts, bad_script.sh and good_script.sh:
First look at bad_script and see if you can spot any mistake. Then repeat the above steps to copy the code in bad_script.sh into your `~/bbc_workshop_2025` folder and run it.  
```
#!/bin/bash

module load bwa
module load samtools

cd ~/bbc_workshop_2025

mkdir raw_data results

ln -s /varidata/researchtemp/hpctmp/bbc_workshop_2025/day1B/RNA_seq_GSE123235/raw_data/*.fastq raw_data/
ln -s /varidata/research/projects/bbc/versioned_references/latest/data/hg38_gencode/indexes/bwa ref_genome

# Oops — typo in variable name
fastq1="$HOME/bbc_workshop_2025/raw_data/SRR8269959_1.fastq"
fastq2="$HOME/bbc_workshop_2025/raw_data/SRR8269959_2.fastq"
ref_genome="ref_genome/hg38_gencode"

# This will fail silently if the typo happens
bwa mem ${ref_genome} ${fstq1} ${fastq2} > results/output.sam

echo "Finished!"
``````

- Add "set -euo pipefail" right below bash shebang, and see how this changes the results after you run it. 

- If you were fix this bad_script.sh, how would you fix it?

- Check out the good_script.sh below and see what the differences are?       


good_script:
```#!/bin/bash
set -euo pipefail

module load bbc2/bwa/bwa-0.7.17
module load bbc2/samtools/samtools-1.20

cd ~/bbc_workshop_2025

# Make directories safely
mkdir -p raw_data results

# Link example data
ln -sf /varidata/researchtemp/hpctmp/bbc_workshop_2025/day1B/RNA_seq_GSE123235/raw_data/SRR8269959_1.fastq raw_data/
ln -sf /varidata/researchtemp/hpctmp/bbc_workshop_2025/day1B/RNA_seq_GSE123235/raw_data/SRR8269959_2.fastq raw_data/

# Define variables
fastq1="$HOME/bbc_workshop_2025/raw_data/SRR8269959_1.fastq"
fastq2="$HOME/bbc_workshop_2025/raw_data/SRR8269959_2.fastq"
ref_genome="/varidata/research/projects/bbc/versioned_references/latest/data/hg38_gencode/indexes/bwa/hg38_gencode"

# Run BWA + Samtools (pipefail makes this safe)
bwa mem "$ref_genome" "$fastq1" "$fastq2" | samtools view -bS - > results/output.bam

echo "Alignment finished"
``````


Questions:
How did tags "f" in `ln -s` help to prevent error?
How did  `mkdir -p` help to prevent error? 


Good coding habits takes a lots of practice. Do not afrait to make mistkaes and practice more! Happy coding! 

***

