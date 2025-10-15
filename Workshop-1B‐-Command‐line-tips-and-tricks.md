# Preparation

For all the commands in this section. We first need to copy the workshop material to your home dir. 

In your VS Code session: File > Open Folder OR Press "ctrl" + "k", then "ctrl" + "o" Then type `~`, which means your home dir. This will restart your session and bring up a list of files in the EXPLORER tab on the left. Then open a terminal if you do not have one: 

`mkdir -p ~/bbc_workshop_2025/day1B`

`cd ~/bbc_workshop_2025/day1B`

Next, we will use `rsync` to copy all the files from day1B dir in hpctmp to your home dir: 

`rsync -ahv /varidata/researchtemp/hpctmp/bbc_workshop_2025/day1B/ .`

Now, you can check to see the content of the day1B dir by using:     
`tree -L 2` 


**Make sure to use the Tab key for auto-completion to improve efficiency and accuracy.**

<br>

# Pipe "|"

In Linux, a pipe is a mechanism that allows the standard output (stdout) of one command or process to be directed into the standard input (stdin) of another command or process. This creates a “pipeline” of commands where data flows sequentially from one to the next, such as:

`command 1 | command 2 | command 3`           

In the above pipeline, the output from command 1 is used as input for command 2, and the output from command 2 is used as input for command 3.

Pipe `|` in Linux functions very similarly as pipe operators in R: `%>%` or `|>` .         



Below, we use pipe to extract information of interest from a metadata sheet of a GEO RNA-seq dataset, downloaded from [GSE123235](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE123235).   


### Practice:

`cd ~/bbc_workshop_2025/day1B/RNA_GSE123235/samplesheet`             

`cat SraRunTable_workshop.csv | cut -d"," -f 1-8 | head`


The above command displays the first 10 rows of the metadata file. Note that this file is comma-delimited (it ends with .csv), and we use `cut` to extract specific sections from the standard input (**stdin**) by specifying the delimiter as a comma (,). Here, we are displaying only the first eight fields (columns). 

<br>       

Try another pipe:  

`cat SraRunTable_workshop.csv | cut -d"," -f 1-8 | grep -i "LCMV" | wc -l`          

Here, we are counting how many samples were infected with LCMV (note, one row represents one sample).    
       
<br>

Lastly, if we want to redirect the standard output (**stdout**) into a new file, we can use the redirection operator `>` followed by the file name:      

`cd ../raw_data`

`cat SRR8269907_1.fq.gz SRR8269911_1.fastq.gz > combined_CD8_LCMV.fastq.gz`    


The above pipeline of commands combines two FASTQ files from two biological samples and compresses them into a new file, `combined_CD8_LCMV.fastq.gz`.
<br>
<br>

# stdin, stdout, and stderr

These three are the default data streams used by computer programs, especially in Unix-like systems. They are separate channels that a program uses to send information either to the user or to another program.     

**stdout**: Normal program output — information you usually want to process or save.  
**stderr**: error/diagnostic messages — information you usually want to see even if you redirect stdout.

### Examples: 
Try:  
`cd ../samplesheet`

`cat SraRunTable_workshop.csv`  
The **stdout** is the content of the file.

Now try:  
`cat missing.txt`  
The **stderr** shows: `No such file or directory`.            
<br>

### Redirecting stdour and stderr: 
Sometimes you may want to send stdout and stderr to different files: 

| Operator  | Description                                      |
| --------- | ------------------------------------------------ |
| `> file`  | Redirect stdout to a file                        |
| `2> file` | Redirect stderr to a file                        |
| `&> file` | Redirect both stdout and stderr to a file        |
| `2>&1`    | Make stderr follow wherever stdout goes          |


### Practice:  
`grep "LCMV" SraRunTable_workshop.csv > matches.tsv 2> errors.log`  
✅ This command works successfully, so matches.tsv will contain the lines with LCMV, and errors.log will be empty.

Now try:  
`grep "LCMV" missing.tsv > matches.tsv 2> errors.log`  
❌ Since the file doesn’t exist, matches.tsv will be empty, and errors.log will contain the message:  `No such file or directory`.

<br>


# Single, double quote, and escape

**Single qutoe**: preserves the literal value of each character within the quotes. Single quotes won't interpolate anything.   
**Double quote**: Double quote preserves the literal value of all characters within the quotes, with the exception of \$, \`, .

Try following commands:  
`echo "$HOME"`  
`echo '$HOME'`  
What differences did you see?  
Note, `$HOME` in Linux is a environment variable that stores the absolute path to the current user's home directory.    
`echo` is a simple command that prints text or variables to the **stdout**.

**Escaping** is how you tell the shell “treat this special character literally.”  
Let’s look at the following examples:  
`echo "He said \"Hello\" to me"`  
`echo "He said "Hello" to me"`  
`echo 'He said \"Hello\" to me'`  
The second command does not work because the shell interprets the second quotation mark (") as the end of the string.  
We will cover escape more in the regex later.

✅ Rule of thumb:

Use single quotes '...' when you want the string exactly as typed.

Use double quotes "..." when you want to allow variables or commands inside.
<br>


# regex

Regular expressions (regex) are one of the most powerful and widely used in Linux and modern programming. It's a broad topic, so we’ll focus on the basics here and demonstrate some common applications in bioinformatics.  

The main command we will be using in this section is `grep`.  
There are a few flavors of grep:

- Basic Regular Expressions (BRE): Include basic metacharacters ^, $, ., [], and *.
- Extended Regular Expressions (ERE): Adds support for additional metacharacters like  (), {}, ?, +, and |.
- Perl compatible regular expression (PCRE): An advanced flavor that extends standard regex with powerful features such as \d, \w, lookaheads, lookbehinds, and non-greedy quantifiers.  

In the examples below, we’ll use Extended Regular Expressions (ERE).

You’ve already seen how we used grep to search for LCMV samples in the metadata file:   
`grep "LCMV" SraRunTable_workshop.csv`

***Anchors:*** `^` = start of a line, `$` = end of a line, `\b` = word boundary (PCRE only).   

`cat ../../genomes/gencode.vM38.sub_transcripts.fa | grep -E "^>" | wc -l`   

This counts how many lines begin with the `>` character — that is, the number of gene sequences in the transcript fa file.

<br>

***Quantifiers:*** specifies how many times the preceding character and group occur:    

Some commonly used quantifiers: 
| Quantifier | Meaning                   | Example  | Matches                   |
| :--------- | :------------------------ | :------- | :------------------------ |
| `*`        | 0 or more                 | `A*`     | `""`, `A`, `AA`, `AAA...` |
| `+`        | 1 or more                 | `C+`     | `C`, `CC`, `CCC...`       |
| `?`        | 0 or 1 (optional)         | `G?`     | `""`, `G`                 |
| `{n}`      | exactly *n* times         | `T{3}`   | `TTT`                     |
| `{n,}`     | at least *n* times        | `A{2,}`  | `AA`, `AAA`, `AAAA...`    |
| `{n,m}`    | between *n* and *m* times | `C{2,4}` | `CC`, `CCC`, `CCCC`       |


Let's use this to find poly A tails from genes:  

`cd ../../genomes` 

`cat gencode.vM38.sub_transcripts.fa | grep -E "A{15,}$"`   

Note, we are using the end anchor "\$" and find at least 15 As in the transcript sequences.

<br>

***Alternation:*** Let you match one pattern or another using `|` operator.  

`cd ../RNA_GSE123235/raw_data`  
`ls | grep -E 'SRR[0-9]{7,}_(1|2)\.fastq$'`  
This matches both read 1 and read 2 files.   
Note, we also used quantifiers.

<br>

***Character classes***:  

| Pattern    | Description                                |
| :--------- | :----------------------------------------- |
| `[0-9]`    | Matches any digit from 0–9                 |
| `[a-z]`    | Matches any lowercase letter               |
| `[A-Z]`    | Matches any uppercase letter               |
| `[a-zA-Z]` | Matches any letter, uppercase or lowercase |

Combine character classes with quantifiers to match more complex patterns:    
`cd ../samplesheet`     
`cat SraRunTable_workshop.csv | grep -E "[A-Z]{3,}[0-9]+"`  
This will match accession numbers and project numbers that contain three or more uppercase letters followed by one or more digits.

<br>

***Lastly, metacharacters***: Metacharacters are special symbols that have a specific meaning in search patterns. If you want to match them literally, you need to escape them with a backslash `\`.

Some common metacharacters:  
| Metacharacter | Meaning                               | Example                                              |
| :------------ | :------------------------------------ | :--------------------------------------------------- |
| `.`           | Any single character (except newline) | `A.C` matches `AAC`, `ABC`, `A9C`                    |
| `^`           | Start of line / anchor                | `^ATG` matches `ATG` only at the beginning of a line |
| `$`           | End of line / anchor                  | `TAA$` matches `TAA` only at the end of a line       |
| `*`           | 0 or more of the previous character   | `A*` matches `""`, `A`, `AA`, `AAA...`               |
| `+`           | 1 or more of the previous character   | `C+` matches `C`, `CC`, `CCC`                        |
| `?`           | 0 or 1 of the previous character      | `G?` matches `""` or `G`                             |
| `{m,n}`       | Repeat between *m* and *n* times      | `A{2,4}` matches `AA`, `AAA`, `AAAA`                 |
| `[]`          | Character class                       | `[AG]` matches `A` or `G`                            |
| `()`          | Grouping or capturing                 | `(ATG)+` matches one or more repeats of `ATG`        |                                           |
| `\`           | Escape next character                 | `\.` matches a literal dot `.`                       |

<br>

**Great tool for regex**: [regex101](https://regex101.com/)

<br>


# Exercise 2

Let's put what we've learned to use! Go to [regex101](https://regex101.com/) and create a regex that matches all the FASTQ file names below **except the last one**. Files from the European Nucleotide Archive (ENA) start with ERR; files from the Sequence Read Archive (SRA) start with SRR. The raw sequences can be found in RNA_GSE123235/raw_data.   

Pay attention to variations in file names: paired-end reads (1/2, r1/r2, R1/R2), single-end reads, compressed (.gz) or not, and extensions.


```
SRR8269911_1.fastq.gz
SRR8269911_1.fastq.gz
SRR8269935_r1.fastq.gz
SRR8269947_R2.fastq.gz
ERR13925021.fastq.gz
ERR13925023.fq.gz
SRR8269959_1.fastq
``````

<br>


# Wildcards

**Wildcards** are special characters that represent one or more other characters in file and directory names.
They’re most often used in commands like `ls`, `cp`, `mv`, `rm`, etc.  

Here are some most commonly used wildcards:

| Wildcard             | Meaning                                               | Example             | Explanation                                        |
| :------------------- | :---------------------------------------------------- | :------------------ | :------------------------------------------------- |
| `*`                  | Matches **zero or more characters**                   | `ls *.txt`          | Lists all files ending with `.txt`                 |
| `?`                  | Matches **exactly one character**                     | `ls file?.txt`      | Matches `file1.txt`, `fileA.txt`, etc.             |
| `[ ... ]`            | Matches **any one character** inside the brackets     | `ls file[123].txt`  | Matches `file1.txt`, `file2.txt`, or `file3.txt`   |
| `[!...]` or `[^...]` | Matches **any one character not** inside the brackets | `ls file[!a-z].txt` | Matches files like `file1.txt` but not `filea.txt` |


You can list all the files in raw_data that end with .fastq.gz: 

`cd ~/bbc_workshop_2025/day1B/RNA_GSE123235/raw_data`

`ls *.fastq.gz` 

If you want to list both forward and reverse reads of SRR8269914:

`ls SRR8269914_[12].fastq.gz`

<br>


# Symlinks

A symlink (symbolic link) in Linux is a shortcut or reference that points to another file or directory.  

You can link to a directory: 

`cd ~/bbc_workshop_2025/day1B/RNA_GSE123235/`    

`ln -s ../genomes/ genomes`

Or a file:

`ln -s ../genomes/gencode.vM38.sub_transcripts.fa hg38.fa` 



You can remove symlink:

`rm hg38.fa` 

`rm genomes`  Note, not `rm genomes/`

<br>


# xargs
xargs executes commands from standard input — it takes output from one command (like a list of files) and passes it as arguments to another command. It’s super useful when a command doesn’t accept input through a pipe directly.

Below, we list the meta sheets from ENA and SRA (note they have different file exrensions), and count number of lines in each file:

`cd samplesheet`

`ls *.[ct]sv | xargs wc -l`

*Note*: we used wildcards to match both .tsv and .csv files.

<br>


# rsync
`rsync`: **r**emote **sync**hronization. It is a powerful Linux command to copy and synchronize files or directories — locally or remotely — while transferring only the differences.

***Syntax:***
`rsync [options] source destination`           


The most commonly used options are:
| Option | Meaning          | Description                                                                                                                    |
| :----- | :--------------- | :----------------------------------------------------------------------------------------------------------------------------- |
| `-a`   | **Archive mode** | Enables recursion and preserves symbolic links, permissions, timestamps, group, and ownership — essentially a full, safe copy. |
| `-v`   | **Verbose**      | Shows detailed information about what files are being transferred and the progress of the synchronization.                     |


Check the command we ran earlier: 

`cd ~/bbc_workshop_2025/day1B`

`rsync -ahv /varidata/researchtemp/hpctmp/bbc_workshop_2025/day1B/ .`

Since you already have most of the files, if there are no changes in the source directory, nothing will be copied. 


⚡ ***Pro Tips***

Use ``/`` carefully at the end of **source** dir:

`rsync -av /source /dest` → copies /source into /dest/source

`rsync -av /source/ /dest`→ copies contents of /source into /dest


🗂️ Think of it like moving boxes:

/source → moving the whole box (folder)

/source/ → moving what’s inside the box (the contents)


<br>


# Editing files with awk
`awk` is a text-processing tool that reads input line by line, splits each line into fields, and let you filter, transform, or summarize data easily — especially from tables, tsv, and csv files.

***Syntax:***
`awk 'pattern { action }' file`

$1, $2, $3 = first, second, third field  
$0 = whole line

### Practice:
***Print specific columns:***

`cd ~/bbc_workshop_2025/day1B/RNA_GSE123235/samplesheet`

`awk '{print $1, $2}' PRJEB34105.tsv | head`

<br>

`awk` can be super useful if we want to rearrange columns:

`awk '{print $4, $2}' PRJEB34105.tsv | head`

<br>

Set a different field separator:   

`awk -F, '{print $1, $3}' SraRunTable_workshop.csv | head` 

F stands for field separator.

<br>

***Conditional filtering:*** 

Print the accession number of samples from LCMV: 

`awk -F"," '/LCMV/ {print $1}' SraRunTable_workshop.csv`

<br>

***Do math:***

Print library size for a gene count table:

`cd ../results/gene_counts` 

`awk '{sum += $3} END {print "Total:", sum}' GSE123235_rawCount.txt`

This command prints the sum of all gene counts from column 3 (LCMV_Cp1_Tim3 sample).    


<br>


# Bash safety options
At some point, you’ll want to write code using a Bash script — a simple text file that contains a series of commands you would normally type in a Linux terminal. 


When you execute multiple commands in a script, you need some guardrails to make it safer and more reliable — for example:

`set -euo pipefail` 
⚠️ **Warning: Do not put "set -euo pipefail" in Terminal!**
- -e: stop on error
- -u: stop on unset variable
- -o pipefail: catch pipeline errors


Let's try to create one:


`cd ~/bbc_workshop_2025/day1B`   

`mkdir -p scripts && cd scripts/`

`touch script.sh`

Now, you should be able to see script.sh in "file exploer" on the left hand side under directory "scripts". 

Drag script.sh to the editing area. 

Copy the following lines into first_bash.sh: 
```
#!/bin/bash 
set -u
fastq="$HOME/bbc_workshop_2025/day1B/RNA_GSE123235/raw_data/SRR8269959_1.fastq"
grep "AA" ${fstq} > matched_AA.txt
``````

Then go back to the terminal and type `bash script.sh` to see what happens.

Now, comment out the line set -u (by adding # at the beginning) and see how the script behaves.


Similarly, the other two Bash safety options stop the script when it encounters any error in a command, making your script more reliable and less likely to fail silently.

<br>


# Exercise 3
Here we have two scripts, bad_script.sh and good_script.sh. 

First look at bad_script and see if you can spot any mistake. Then repeat the above steps to copy the code in bad_script.sh into your `~/bbc_workshop_2025/day1B/scripts` folder and run it.  

```
#!/bin/bash

module load bbc2/bwa/bwa-0.7.17
module load bbc2/samtools/samtools-1.20

cd ~/bbc_workshop_2025

mkdir raw_data results

ln -s /varidata/researchtemp/hpctmp/bbc_workshop_2025/day1B/RNA_GSE123235/raw_data/*.fastq raw_data/

# Oops — typo in variable name
fastq1="$HOME/bbc_workshop_2025/raw_data/SRR8269959_1.fastq"
fastq2="$HOME/bbc_workshop_2025/raw_data/SRR8269959_2.fastq"
ref_genome="/varidata/research/projects/bbc/versioned_references/latest/data/hg38_gencode/indexes/bwa/hg38_gencode"

# This will fail silently if the typo happens
bwa mem ${ref_genome} ${fstq1} ${fastq2} > results/output.sam

echo "Finished!"
``````

- Add "set -euo pipefail" right below bash shebang in bad_script.sh, and see how this changes the results after you run it. 

- If you were fix this bad_script.sh, how would you fix it?

- Check out the good_script.sh below and see what the differences are?       


good_script.sh:
```
#!/bin/bash
set -euo pipefail

module load bbc2/bwa/bwa-0.7.17
module load bbc2/samtools/samtools-1.20

cd ~/bbc_workshop_2025

# Make directories safely
mkdir -p raw_data results

# Link example data
ln -sf /varidata/researchtemp/hpctmp/bbc_workshop_2025/day1B/RNA_GSE123235/raw_data/*.fastq raw_data/

# Define variables
fastq1="$HOME/bbc_workshop_2025/raw_data/SRR8269959_1.fastq"
fastq2="$HOME/bbc_workshop_2025/raw_data/SRR8269959_2.fastq"

ref_genome="/varidata/research/projects/bbc/versioned_references/latest/data/hg38_gencode/indexes/bwa/hg38_gencode"

# Run BWA + Samtools (pipefail makes this safe)
bwa mem "$ref_genome" "$fastq1" "$fastq2" | samtools view -bS - > results/output.bam

echo "Alignment finished"
``````


Questions:

1. How did tag `f` in `ln -s` help to prevent error?  

2. How did  `mkdir -p` help to prevent error? 


<br>


**Good coding habits take a lot of practice. Don’t be afraid to make mistakes — and keep practicing! Happy coding!**


