Workshop 3 – Running time/resource-intensive R or Python code as scripts/SLURM jobs. Parallelizing (for example to test multiple parameters or run the same thing for multiple datasets) using job arrays, or workflow managers like Snakemake and Nextflow.

# Snakemake tutorial

The exercises below demonstrate the core concepts underlying Snakemake.

***

## A Snakemake workflow consists of rules

Each rule has specific input and output, which allows sequences of rules to be specified implicitly.

<img width="300" height="300" alt="Picture1" src="https://github.com/user-attachments/assets/f3b58d7f-2e30-4646-9308-6cd5e82d0e26" />

## "Rule all" specifies the desired targets

Snakemake looks at the input and output of rules to determine the sequence of rules to run in order to create the targets specified in rule all.

<img width="600" height="300" alt="Picture2" src="https://github.com/user-attachments/assets/0bf4f661-fce9-43ea-b13e-bf838da4b4a3" />

## Let's make a real Snakemake workflow

Copy the code below into a new file and name it `Snakefile`.

```
rule all:
    input: 
        "results/count_letters/michigan.txt",

rule count_letters:
    input:
    output:
        "results/count_letters/michigan.txt"
    shell:
        """
        printf "michigan" | wc -c > {output}

        """
```
