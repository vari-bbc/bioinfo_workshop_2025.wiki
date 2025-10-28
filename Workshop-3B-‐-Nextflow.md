Let's run the script by first loading the `Nextflow` module:

```bash
module load bbc2/nextflow/nextflow-25.04.07
```

Save the script and save it as `main.nf`

Run the script:

```bash
nextflow run main.nf
```

## Simple workflow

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
	COUNT_LETTERS( channel.fromList(['michigan','science','medical','workflows','easy']) )
}

```

## Reading from a csv file (Channels)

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
	printf '${word}' | wc -c > ${word}.txt
	"""
}

workflow {

	words_ch = channel.fromPath("words.csv")
						.splitCsv()						
						.map { item -> item[0] }
						.view { csv -> "Processing $csv" }

	COUNT_LETTERS(words_ch)

}
```

## Other rules and variables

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

	words_ch = channel.fromPath("words.csv")	
							.splitCsv()
							.map { item -> item[0] }
							.view { csv -> "Processing $csv" }
	
	count_ch = COUNT_LETTERS(words_ch)
	
	SUM_LETTER_COUNTS(count_ch.collect())

}
```