[Snakemake](https://snakemake.readthedocs.io/en/stable/index.html) and [Nextflow](https://www.nextflow.io/docs/latest/index.html) are two popular workflow managers used in bioinformatics. Both are designed to facilitate reproducible analyses and to generalize code for handling a large number of samples and parameters.

Nextflow stands out due to its impressive collection of community-generated workflows available through [nf-core](https://nf-co.re/). These are great resources, but we find that they often do not do _exactly_ what we want. In addition, in their effort to appease "everyone", the parameters and output from their workflows can become as overwhelming as those from the bioinformatic tools that they try to encapsulate. While we can try to edit these nf-core workflows, it is cleaner and often easier to simply write our own workflows from the beginning. In this vein, Snakemake shines because many users may find that Snakemake is easier to learn and implement, largely because it is based on Python, a language that many people are already familiar with and is often considered highly readable. In contrast, Nextflow is more of a standalone framework and is built on Groovy, a lesser-known language for the Java platform.

Ultimately, we think that learning both workflow managers can be beneficial, similar to how it is useful to know both R and Python for bioinformatic analyses. However, learning Snakemake may allow users to start building their own workflows in a relatively short amount of time. Users may find it sufficient to learn just enough Nextflow to make small tweaks to nf-core workflows, when those are needed. 

# I. A workflow to count the number of letters in a word

In this section, we will demonstrate the core concepts of Snakemake using a very simple workflow to count the letters in words.

**1. RULES ARE THE BUILDING BLOCKS OF SNAKEMAKE.**

> [!IMPORTANT]
> Each rule has specific input and output, which allows sequences of rules to be specified implicitly.

<img width="300" height="300" alt="Picture1" src="https://github.com/user-attachments/assets/401b9d3b-2e30-40bd-aeb9-bb116bd5c994" />

> [!IMPORTANT]
> "Rule all" specifies the desired targets. Snakemake looks at the input and output of all available rules to determine the sequence of rules to run in order to create the targets.

<img width="600" height="300" alt="Picture2" src="https://github.com/user-attachments/assets/926a7136-d2f1-4fc8-9f66-9700dd4bb2c4" />

---

**2. LET'S MAKE A SNAKEMAKE WORKFLOW.**

0. Like the previous workshops, navigate to `/varidata/researchtemp/hpctmp/bbc_workshop_2025/day3A/` and make a new folder with your name.

1. Copy the code below into a new file and name it `Snakefile`. Note the use of `wc`, which we introduced in [Workshop 1](https://github.com/vari-bbc/bioinfo_workshop_2025/wiki/Workshop-1B%E2%80%90-Command%E2%80%90line-tips-and-tricks#pipe-).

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

2. Run `module load bbc2/snakemake/snakemake-9.13.2`. Confirm `snakemake` is loaded by running `snakemake -h`.
3. Snakemake dry runs allow you to see what jobs will be run without making any changes. Run `snakemake -np`.

>[!IMPORTANT]
> `snakemake -n` does a dry run of the workflow, which means Snakemake shows you what will be run without actually running anything. Adding the '-p' option makes Snakemake also print out the commands that will be run for each job. Dry runs are extremely useful for verifying that any code changes to a Snakemake workflow do what you want them to do. Remember the command `snakemake -np` well!

4. Now let's run the workflow for real. Run `snakemake --cores 2`. The `--cores` arguments specifies the maximum number of jobs to run at a time.
5. After the workflow is done, check the results in `results/count_letters/michigan.txt`.

---

**3. WILDCARDS MAKE RULES GENERALIZABLE TO DIFFERENT INPUT FILES AND PARAMETERS.**

1. Let's rewrite `rule count_letters` to allow it to count any word. Edit `rule count_letters` to the following.

```
rule count_letters:
    input:
    output:
        "results/count_letters/{word}.txt"
    shell:
        """
        printf "{wildcards.word}" | wc -c > {output}

        """
```

2. Remove the previous results with `rm -r results`.
3. Run the rewritten workflow with `snakemake --cores 2` as before.
4. Confirm that the results are the same as the hard-coded version before.
5. Edit `rule all` to add more targets to make the workflow count other words. Check that everything works by running `snakemake -np`.

```
rule all:
    input:
        "results/count_letters/michigan.txt",
        "results/count_letters/science.txt",
        "results/count_letters/medical.txt",
        "results/count_letters/workflows.txt",
        "results/count_letters/easy.txt"
```

6. For readability, we can actually simplify what we wrote in 5. by using the Snakemake function, `expand`, as shown below. Do another dry run to confirm that the workflow is the same as 5. Actually run the workflow with `snakemake --cores 2`. Check the `results` to confirm that the workflow worked as expected.

```
rule all:
    input:
        expand("results/count_letters/{word}.txt", word=["michigan","science","medical","workflows","easy"])

```

---

**4. LET'S ADD ANOTHER RULE TO THE SNAKEFILE.**

Copy the rule below into Snakefile. This rule uses awk to sum the counts of the different words (see Workshop 1 for the [awk tutorial](https://github.com/vari-bbc/bioinfo_workshop_2025/wiki/Workshop-1B%E2%80%90-Command%E2%80%90line-tips-and-tricks#editing-files-with-awk)).

> [!TIP]
> Note how the braces for the awk command have to be escaped by enclosing them in a second pair of braces. This tells Snakemake not to try to substitute the contents enclosed by the braces.

> [!IMPORTANT] 
> The order in which rules are written in `Snakefile` does not matter, except that `rule all` must **ALWAYS** be the first rule.

```
rule sum_letter_counts:
    input:
        expand("results/count_letters/{prefix}.txt", prefix=["michigan","science","medical","workflows","easy"])
    output:
        "results/sum_letter_counts/summed.txt"
    shell:
        """
        cat {input} | awk '{{sum += $1}} END {{print "Total:", sum}}' > {output}

        """
```

To tell Snakemake to run this new rule, we must designate it as a target by including its output in `rule all`. Note that we do not have to specify the output of `rule count_letters` in `rule all` anymore (though it is not harmful to leave them in `rule all`); Snakemake 'knows' that the output of `rule count_letters` are required for `rule sum_letter_counts`. Modify `rule all` as follows.

```
rule all:
    input: 
        "results/sum_letter_counts/summed.txt"

```

Run the workflow with `snakemake --cores 2`.

---

**5. WHEN DOES SNAKEMAKE RUN (OR RERUN) JOBS?**

- When 'targets' specified in `rule all` are missing. We have shown this above already when we reran the workflow by deleting the `results` folder created by a previous run.
- When the modification time of an input file is later than that of output files AND the contents of that input file have changed. Test this by changing the modification time of one of the output files of `rule count_letters`, by running `touch results/count_letters/michigan.txt`. Confirm that no reruns were triggered by doing a dry run: `snakemake -np`. Now open `results/count_letters/michigan.txt` in your editor and replace the number with a different one, and see what jobs get triggered when you do another dry run.

> [!WARNING]
> Be very careful to avoid making unintentional changes to your results files.

- When code (checksum of code in 'run:' or 'shell:'; script modification time if using 'script:') or parameters inside rules have changed. Test this by adding an extra new line in the `shell:` code block in `rule count_letters`. Run `snakemake -np` to see which jobs have been triggered to rerun.

> [!TIP]
> When in doubt, I recommend rerunning the workflow from the beginning by removing all results.

---

**6. USE A SAMPLESHEET INSTEAD OF HARD-CODING THE WORDS INTO THE WORKFLOW.**

Write all your words into a text file, one word per line, and naming the column 'word'. Save the file as `words.csv`. Make sure this file is in the same folder as your `Snakefile`.

```
word
michigan
science
medical
workflows
easy
```

Add the following code to the top of your `Snakefile` to read in `words.csv` created above as a [Pandas](https://pandas.pydata.org/docs/user_guide/index.html#user-guide) dataframe.

```
import pandas as pd

words = pd.read_csv("words.csv", dtype={"word": str})

```

Finally, we replace the hard-coded list of words in the input directive of `rule sum_letter_counts` with the 'word' column from the 'words' dataframe.

```
rule sum_letter_counts:
    input:
        expand("results/count_letters/{prefix}.txt", prefix=words['word'])

```

As always, ensure your workflow is working properly by doing a dry run with `snakemake -np`.

---

**7. MAKE A DAG VISUALIZATION.**

At this point, your `Snakefile` should look like below.

```
import pandas as pd

words = pd.read_csv("words.csv", dtype={"word": str})

rule all:
    input:
        "results/sum_letter_counts/summed.txt"

rule count_letters:
    input:
    output:
        "results/count_letters/{word}.txt"
    shell:
        """
        printf "{wildcards.word}" | wc -c > {output}

        """

rule sum_letter_counts:
    input:
        expand("results/count_letters/{prefix}.txt", prefix=words['word'])
    output:
        "results/sum_letter_counts/summed.txt"
    shell:
        """
        cat {input} | awk '{{sum += $1}} END {{print "Total:", sum}}' > {output}

        """
```

After confirming that your workflow looks like the above code and that a dry run runs as expected, use the command `snakemake --rulegraph | dot -Tpng > rulegraph.png` to make a figure showing the rule dependencies of the workflow. Open `rulegraph.png` and it should look like below.

<img width="153" height="251" alt="rulegraph" src="https://github.com/user-attachments/assets/979dc174-c734-402b-aa87-1f7a1ca2f4ca" />

---

**8. USING FUNCTIONS FOR PARAMETERS (OR INPUT).**

Look at the help for `wc` using the command `wc --help`. So far we have been using `wc -c` to count the letters in our words, but the help section of `wc` indicates that `wc -c` actually counts bytes, not characters. It turns out `wc -c` may give a value higher than the number of letters (characters) if there are non-ASCII characters.

1. To demonstrate this, add the word `café` to the bottom of `words.csv`. Now, run `snakemake --cores 2`.

Note how Snakemake runs `rule count_letters` for the new word, but not the other words that were already processed, and 'knows' that `rule sum_letter_counts` needs to be rerun to account for the new word. Look at the result for the new word with `cat results/count_letters/café.txt`.

The `wc` help section indicates that the correct option is actually `-m`. How can we compare the results of `wc -m` to that of `wc -c`?

2. First, we will introduce a new directive called `params:`, which, as the name suggests, is used to store the parameters for the commands in a rule (in fact, entire commands can go into `params:`).

In your `rule count_letters`, add the `params:` directive as shown below, and modify the `wc` invocation in the `shell:` directive to use the value in `params.wc_arg` instead of the hard-coded `-c`. Verify that the workflow performs the same as before by deleting `results` and doing a dry run.

```
rule count_letters:
    input:
    output:
        "results/count_letters/{word}.txt"
    params:
        wc_arg = "-c"
    shell:
        """
        printf "{wildcards.word}" | wc {params.wc_arg} > {output}

        """
```

3. Modify `rule all` to indicate that we want separate folders for the `wc -c` counts and the `wc -m` counts.

```
rule all:
    input:
        expand("results/sum_letter_counts/{wc_invoc}/summed.txt", wc_invoc=['wcm','wcc'])
```

4. Modify the `output:` and `input:` directives in `rule sum_letter_counts` to produce the new summed output requested in `rule all` and to request the input required to produce that new output, respectively.

<details>
<summary><b>Click for solution.</b></summary>

```
rule sum_letter_counts:
    input:
        expand("results/count_letters/{{wc_invoc}}/{prefix}.txt", prefix=words['word'])
    output:
        "results/sum_letter_counts/{wc_invoc}/summed.txt"
    shell:
        """
        cat {input} | awk '{{sum += $1}} END {{print "Total:", sum}}' > {output}

        """
```

</details>

5. Similarly, we need to make changes to the `output:` and `params:` directives in `rule count_letters`. For the `params` section, we can use a Python function to supply the `-c` or `-m` argument when `wildcard.wc_invoc` is `wcc` or `wcm` respectively. 

```
rule count_letters:
    input:
    output:
        "results/count_letters/{wc_invoc}/{word}.txt"
    params:
        wc_arg = pick_wc
    shell:
        """
        printf "{wildcards.word}" | wc {params.wc_arg} > {output}

        """
```

6. We need to add the `pick_wc` function that will supply the correct `wc` argument. This function must be defined before `rule count_letters` which calls it.

```
def pick_wc(wildcards):
    if (wildcards.wc_invoc == "wcc"):
        return "-c"
    elif (wildcards.wc_invoc == "wcm"):
        return "-m"
    else:
        raise Exception("Invalid wc_invoc wildcard value.")
```

7. Your `Snakefile` should now look like this.

```
import pandas as pd

words = pd.read_csv("words.csv", dtype={"word": str})

rule all:
    input:
        expand("results/sum_letter_counts/{wc_invoc}/summed.txt", wc_invoc=['wcm','wcc'])

def pick_wc(wildcards):
    if (wildcards.wc_invoc == "wcc"):
        return "-c"
    elif (wildcards.wc_invoc == "wcm"):
        return "-m"
    else:
        raise Exception("Invalid wc_invoc wildcard value.")

rule count_letters:
    input:
    output:
        "results/count_letters/{wc_invoc}/{word}.txt"
    params:
        wc_arg = pick_wc
    shell:
        """
        printf "{wildcards.word}" | wc {params.wc_arg} > {output}

        """

rule sum_letter_counts:
    input:
        expand("results/count_letters/{{wc_invoc}}/{prefix}.txt", prefix=words['word'])
    output:
        "results/sum_letter_counts/{wc_invoc}/summed.txt"
    shell:
        """
        cat {input} | awk '{{sum += $1}} END {{print "Total:", sum}}' > {output}

        """
```

8. Do a dry run, then run the updated workflow.

9. Compare the results between `wc -m` and `wc -c`.

```
head results/sum_letter_counts/wc*/*

head results/count_letters/*/*
```

Alternatively, we can use [GNU parallel](https://github.com/vari-bbc/bioinfo_workshop_2025/wiki/Workshop-1A-%E2%80%90-Advanced-Tool-Tips-and-Tricks#gnu-parallel) to print the two types of counts for each word next to each other for easier comparison.

```
module load bbc2/parallel/parallel-20240922

ls -1 results/count_letters/wcc/ | parallel -j 4 -k --will-cite "head results/count_letters/wcc/{} results/count_letters/wcm/{}; echo '##############'"
```

# II. Going beyond the basic Snakemake features

In [Section I](#i-a-workflow-to-count-the-number-of-letters-in-a-word), we demonstrated the core concepts underlying a Snakemake workflow, such as tracking the provenance of results and automated organization of workflow steps to produce desired final results. In this section, we will download and interact with a ready-built Snakemake workflow to showcase some other highly useful Snakemake features, including:

- Automated submission of SLURM jobs using the [generic cluster plugin](https://snakemake.github.io/snakemake-plugin-catalog/plugins/executor/cluster-generic.html).
- Automatic benchmarking of runtime and CPU time.
- Organization of output logs of each job.
- Specification of software environments via [environment modules](https://github.com/vari-bbc/bioinfo_workshop_2025/wiki/Workshop-2A-%E2%80%90-Environments,-Containers,-and-Reproducibility#linux-environment-modules) or [conda](https://github.com/vari-bbc/bioinfo_workshop_2025/wiki/Workshop-2A-%E2%80%90-Environments,-Containers,-and-Reproducibility#conda) or [singularity/apptainer](https://github.com/vari-bbc/bioinfo_workshop_2025/wiki/Workshop-2A-%E2%80%90-Environments,-Containers,-and-Reproducibility#docker--singularity-on-vais-hpc); using Snakemake profiles to choose which "software deployment method" (SDM) to use.

> [!WARNING]
> If you wish to use conda environments, it is recommended to install Snakemake in a conda environment instead of using the BBC's Snakemake environment module.

**1. DOWNLOAD A PRE-BUILT WORKFLOW.**

Ensure you are in your `/varidata/researchtemp/hpctmp/bbc_workshop_2025/day3A/<user.name>` folder. Then, clone the [snakemake_template](https://github.com/vari-bbc/snakemake_template) repo using the following command.

```
git clone https://github.com/vari-bbc/snakemake_template.git
```

---

**2. AS ALWAYS, DO A DRY RUN TO SEE WHAT THE WORKFLOW DOES.**

First, change directory into the repo that you just downloaded.

```
cd snakemake_template
```

Then, do the dry run.

```
snakemake -np
```

---

**3. USING A CONFIG FILE.**

A config file allows users to control specific settings for the workflow. 

```
cat config/config.yaml
```

In Snakemake, config files are read in using the `configfile:` directive.

```
grep 'config' workflow/Snakefile
```

Subsequently, config settings can be accessed in the workflow using `config["item_id"]`. For example, see how the samplesheet specified in `config/config.yaml` is imported. 

```
head -n 11  workflow/rules/common.smk
```

---

**4. LOOK AT THE SAMPLESHEET**

We can use the `column` command to print the tsv file with consistent column spacing.

```
column -ts $'\t' config/samples.tsv
```

---

**5. A NEW WAY TO ORGANIZE RULES**

Instead of putting all the rules into `Snakefile`, they can be specified in standalone .smk files then imported in the `Snakefile` using `include:`.

```
grep 'include' workflow/Snakefile
```

Then look at the contents of one of the .smk files that are imported.

```
cat workflow/rules/helloworld.smk
```

---

**6. LOOK AT SOME NEW RULE DIRECTIVES**

We will discuss what some of these do.

```
grep -A 31 'rule fastqc' workflow/rules/qc.smk
```

---

**7. ACTUALLY RUN THE WORKFLOW.**

Previously, we have always run our workflows in a single session. Here, we utilize the SLURM framework implemented in the HPC at VAI. To understand how this works, let's take a look at `bin/run_snake.slurm` and `profile/generic_slurm/config.v9+.yaml`.

```
head -n999 bin/run_snake.slurm profile/generic_slurm/config.v9+.yaml
```

To run the workflow, use the following command. Recall that the 'workshop' partition is a temporary SLURM partition that will be disabled after the workshop. In normal use, try `-p long` or leaving out `-p` entirely.

```
sbatch -p workshop bin/run_snake.slurm
```

---

**8. CHECK THAT THE WORKFLOW RAN SUCCESSFULLY.**

While a workflow is running, you can use the usual SLURM commands, such as `squeue`, to check on progress. Note that there is the main job that we submitted ourselves above, and also task-specific jobs submitted by Snakemake.

```
squeue -u <user.name>
```

After all jobs are completed, always check that the workflow finished successfully by ensuring that the bottom of the job log says "n of n steps(100%) done", where 'n' is the total number of jobs run by Snakemake.

```
tail snake_workflow.e
```

---

**9. LOOK AT THE RESULTS FOLDER.**

```
ls results
head -n 999 results/helloworld*/helloworld.txt
```

---

**10. LOOK AT THE BENCHMARKS.**

See [here](https://snakemake.readthedocs.io/en/stable/snakefiles/rules.html#benchmark-rules) for the meaning of each column.

```
column -ts $'\t' benchmarks/multiqc/multiqc.txt
```

---

**11. LOOK AT THE LOGS.**

Look at the logs for the workflow commands themselves.

```
cat logs/multiqc/multiqc.e
```

Look at the logs from the SLURM scheduler and from Snakemake. Look for the "Activating environment modules..." line in `logs/slurm/fastqc/sample1_R1.e` which tells you that Snakemake is using fastQC from the environment module. 

```
cat logs/slurm/helloworld_docker/log.e
cat logs/slurm/fastqc/sample1_R1.e
```

See how the line in `logs/slurm/fastqc/sample1_R1.e` changes if you replace `software-deployment-method: "env-modules"` in `profile/generic_slurm/config.v9+.yaml` with `software-deployment-method: "apptainer"`; rerun the workflow by removing the `results` folder and using `sbatch -p workshop bin/run_snake.slurm` again.

---

# III. Useful features we didn't have time to cover

- Using Snakemake to run time or compute-intensive R or Python scripts.
- Other Snakemake [plugins](https://snakemake.github.io/snakemake-plugin-catalog/index.html), such as for facilitating AWS jobs.
- [Shadow rules](https://snakemake.readthedocs.io/en/v5.7.3/snakefiles/rules.html#shadow-rules) to isolate jobs from each other to prevent conflicts with intermediate files.
- Using [checkpoints](https://snakemake.readthedocs.io/en/v5.7.3/snakefiles/rules.html#data-dependent-conditional-execution) to write workflows where the number and nature of output files may be unknown before running the workflow.


