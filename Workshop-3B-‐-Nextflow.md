# Nextflow

On this section of the workshop we are going to learn about `Nextflow` by comparing its key concepts to what we just learned from `Snakemake`'s. Using the previous examples, we'll compare how the workflows are built and highlight their differences. 

## Key concepts


- A **process** is like a Snakemake **rule** — it runs a command and produces outputs.
- **Channels** connect processes — think of them as “pipes” that send files or values from one step to another.
- It decides what to run based on **how data “flows” through channels**. Instead of inferring from input/output dependencies, you describe how the data moves. 
- It's based on the **`Groovy` language** (using JVM). In addition to that, it offers helpers/operators that are tailored to handle most common data manipulation.  
- Good parallelization capabilities: speeds up execution by running independent steps concurrently.


## A simple workflow

Let's take a look at the first workflow presented in  the `Snakemake`portion:

```python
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


This is how it would look on `Nextflow`:

```groovy
#!/usr/bin/env nextflow

nextflow.enable.dsl=2

process COUNT_LETTERS {
	input:	
		val word
	output:
		path 'output.txt'	
	script:	
		"""
		printf "$word" | wc -c > 'output.txt'
		"""
}

workflow {
	COUNT_LETTERS(channel.of("michigan"))
}
```


It looks fairly similar, let's examine it closer.

- **Processes / Rules**

Processes in Nextflow resemble Snakemake rules but are not equivalent. Both define inputs, outputs, and commands, yet their meaning differs. In Snakemake, inputs and outputs refer to concrete file paths on disk, while in Nextflow they define how data and files flow between tasks. 

- **Orchestration:** `rule all` vs `workflow {}`

There is no need for a “rule all” in Nextflow. Instead, the `workflow` block defines what gets executed and in what order, using channels to pass data between processes. This reflects a more dynamic and reactive way of building pipelines, where data, not files, drives execution.

- **Channels**

In Snakemake, the workflow is target-driven: you specify the final files you want, and rules describe how to create them. In contrast, Nextflow is dataflow-driven: processes react to data that arrives through channels, and the pipeline is orchestrated in the `workflow` block.

- **Groovy syntax**

Another important distinction is syntax. Nextflow relies on Groovy, so its structure and keywords—such as `val` for values and `path` for files—differ from Python’s. The syntax might look similar, but the logic behind it reflects Nextflow’s streaming model rather than Snakemake’s dependency graph.

## Running the script

Let's run the script by first loading the `Nextflow` module:

```bash
module load bbc2/nextflow/nextflow-25.04.07
```

Save the script and save it as `count_1.nf`

Run the script:

```bash
nextflow run count_1.nf
```


When the script runs, Nextflow prints information about the workflow execution to the console: the launch ID, the working directory (`work/`), and progress updates for each process. Each task runs in its own uniquely named subfolder inside `work/`, identified by a hash-like ID (for example, `work/9a/3b9c...`). Inside that folder you’ll find the command script that was executed, the standard output and error logs, and any files produced by the process. 

Nextflow keeps a record of task metadata, allowing you to resume or clean up executions later. Running `nextflow clean` removes cached work directories and temporary logs from previous runs. 

### **Where are the files?**

Each process runs in its own isolated work directory, and outputs are emitted through channels rather than written directly to their final location.

Let's take for example another comparison between Snakemake and Nextflow. 

```python
rule all:
    input:
        expand("results/count_letters/{word}.txt", word=["michigan","science","medical","workflows","easy"])

rule count_letters:
    input:
    output:
        "results/count_letters/{word}.txt"
    shell:
        """
        printf "{wildcards.word}" | wc -c > {output}
        """
```

```groovy
#!/usr/bin/env nextflow

nextflow.enable.dsl=2

process COUNT_LETTERS {

	tag "${word}"
	publishDir "results/count_letters", mode: 'copy'
	
	input:
		val word
	output:
		path "${word}.txt"
	script:	
		"""		
		printf "${word}" | wc -c > ${word}.txt		
		"""
}

workflow {
	// Feed each word (like Snakemake's expand) to the process
	COUNT_LETTERS( channel.fromList(['michigan','science','medical','workflows','easy']) )
}

```

>Save the file as`count_2.nf` and run it with `nextflow run count_2.nf`

With `publishDir` we can specify where to copy, link, or move any particular path outside the `work` folder. This makes it easy to separate intermediate files from the final deliverables of the pipeline.

In Snakemake, multiple files are usually handled through wildcards and file-matching patterns that generate targets dynamically. Nextflow, on the other hand, uses _channels_: streams of data items that control how tasks are distributed and executed. A channel can contain one or many elements, and each element triggers a new process run. 

## Reading from a `csv` file (Channels)

Let's take a closer look at *channels* with the next example we previously ran.

```python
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



```groovy
#!/usr/bin/env nextflow

nextflow.enable.dsl=2

process COUNT_LETTERS {

	publishDir "results/count_letters", mode: 'copy'

	input:	
		val word
	output:
		path "${word}.txt"
	script:
	"""
	printf '${word}' | wc -c > ${word}.txt
	"""
}

process SUM_LETTER_COUNTS {

publishDir "results/sum_letter_counts/", mode: 'copy'

	input:
		path count_files
	output:
		path "summed.txt"
	script:
	"""
	cat ${count_files} | awk '{sum += \$1} END {print "Total:", sum}' > summed.txt
	"""
}

workflow {

// Feed each word (like Snakemake's expand) to the process

	words_ch = channel.fromPath("words.csv")	
							.splitCsv()
							.map { item -> item[0] }
							.view { csv -> "Processing $csv" }
	
	count_ch = COUNT_LETTERS(words_ch)
	
	SUM_LETTER_COUNTS(count_ch.collect())

}
```


>Save the file as`count_3.nf` and run it with `nextflow run count_3.nf`

In the Snakemake version, you load `words.csv` with pandas and use that DataFrame to expand the list of expected targets. Wildcards create one output per word, and those files become the inputs to the final “sum” rule. The dependency graph is built from file paths. Everything writes directly to the declared file locations.

In the Nextflow version,  a channel loads `words.csv`, splits it into rows, maps to the word column, and each element on that channel triggers a `COUNT_LETTERS` task. For this example, we used `.view` to check the elements of value that is being passed through the channel. The `SUM_LETTER_COUNTS` process expects file paths; using `collect()` groups all emitted paths into a single batch so they can be summed at once. 

This highlights the core difference: Snakemake generates many targets with wildcards and file patterns, while Nextflow drives parallelism through channels and operators that transform and group data as it flows.



##  Check a pre-built workflow

```bash
git clone https://github.com/vari-bbc/nextflow_template.git
```


## `nf-core`: Reusable Nextflow Pipelines

>`nf-core` is a community-driven collection of high-quality Nextflow pipelines that follow consistent structure, testing, and documentation standards. Each pipeline is designed for reproducibility, portability, and scalability, making it easy to run complex analyses across different computing environments with minimal setup.

You can browse and install pipelines directly from the command line:

```bash
pip install nf-core
nf-core list
nf-core launch nf-core/rnaseq
```

Once launched, you can execute it as a regular Nextflow workflow, choosing appropriate configuration profiles and environment:

You can check the website to check in-depth documentation on how to run, what parameters to change, how's the output 

```text
https://nf-co.re
```

## Learning Resources

- Official Documentation

  - [Nextflow Documentation](https://www.nextflow.io/docs/latest/index.html)
    
  - [Nextflow DSL2 Guide](https://www.nextflow.io/docs/latest/dsl2.html)
    
  - [nf-core Tutorials](https://nf-co.re/usage/tutorials)
    

- Tutorials and Courses

  - [Seqera Labs Training Hub](https://training.seqera.io/)
    
  - [Nextflow Academy (free intro course)](https://training.nextflow.io/)
    
  - [nf-core YouTube Channel](https://www.youtube.com/c/nf-core)
    
