# 2025 BBC Workshop Session 1A - Advanced Tool Tips and Tricks

### VSCode

VS Code is a feature-rich text editor that is available to all HPC users through [OnDemand](https://ondemand.vai.zone). Along with managing code, VS Code has a terminal, Git integration and supports syntax for many different coding languages. 

1. To open a VS Code session for to [OnDemand](https://ondemand.vai.zone)
2. Click on the VS Code box to open the session options menu 

<img width="954" height="915" alt="onDemand_screenshot_2" src="https://github.com/user-attachments/assets/0db37d01-1d28-4db7-9a76-2af80622a810" />

3. You can prioritize partitions for your session using commas between node types: `short,long,bigmem`
4. Runtime of 2 hours

<img width="677" height="781" alt="VS_Code_newsession_Screenshot_4" src="https://github.com/user-attachments/assets/e5031db5-1ca7-4aea-a9ef-0b8c340f5c74" />

5. Click `Launch`
6. Wait a moment for your session to begin and click "Connect" once it does

<img width="675" height="316" alt="VS_Code_newsession_Screenshot_3" src="https://github.com/user-attachments/assets/c546aeb6-e259-44d7-bcfd-945fa6e522d5" />


7. You're in!

<img width="953" height="916" alt="VS_Code_newsession_Screenshot_3" src="https://github.com/user-attachments/assets/38737fb9-36a5-4b1c-abc0-49257052fef2" />

8. Open a Terminal in VS Code
To open the terminal in VS Code, click the menu button found at the top left of `EXPLORER`. 
Click "Terminal" and then "New Terminal"
OR 
Press "ctrl" + "shift" + "`"

### Find

Bash's `find` tool is a great resource for searching through files and directories if you're not sure where they are, but you know some information about them. 

We need to find the directory where we can build our own workspace for the workshop. Here's what we know about the directory:

1) We're looking for a directory
2) It's not buried very deep in beyond `/varidata/researchtemp/hpctmp/`
3) It contains a sub-directory called `day1A`
4) You'll have access to it (permissions)

Using these pieces of information, you can use `find` to search for our target directory.

Firstly, we need to give `find` a directory to begin searching:

> find /varidata/researchtmp/hpctmp

We can use the `-maxdepth` argument to speed up our search and clean up our output. `-maxdepth` limits how far into the given directory `find` will search: 

> find /varidata/researchtemp/hpctmp -maxdepth 3 

Next, we know we're looking for a directory, so we will limit our search results to directories with the `-type d` argument (`-type f` would be used to locate a file): 

> find /varidata/researchtemp/hpctmp -maxdepth 3 -type d  

It contains "day1A", so we use `-name` to tell the program the results should contain "day1A":

> find /varidata/researchtemp/hpctmp -maxdepth 3 -type d -name "day1A"

We know we'll have access to the directory we're searching for, so we can ignore directories for which you have no permissions. `2> /dev/null` removes permission errors from output: 

> find /varidata/researchtemp/hpctmp -maxdepth 3 -type d -name "day1A" 2> /dev/null

Once you've found it, navigate to it in your VS Code session: 
    File > Open Folder 
    OR
    Press "ctrl" + "k", then "ctrl" + "o"
    Then copy/paste the path you've found

This will restart your session and bring up a list of files in the `EXPLORER` tab on the left of your screen.

Once you've made it to your target directory, make yourself a new directory and `cd` into it: 
> mkdir robert.fillinger
> cd robert.fillinger

Now we can do some bioinformatics projects. 

### GNU parallel 

Parallelization is a very powerful computation technique you can use to split processes into threads so your processors can spread the computation across multiple cores to finish them faster. A lot of bioinformatics tools have an option called "threads" that does this for you. Even tools with built-in parallelization may take a while to run, and you may have multiple jobs you need to run. The `parallel` tool allows you to run those multi-core jobs concurrently. 

Firstly, we need some data to work on. Let's build some symlinks of fastq files found in `../day1B/RNA_GSE123235/raw_data/`

> ln -sr ../../day1B/RNA_GSE123235/raw_data/SRR*.fastq.gz ./

Now, we'll load two modules: parallel and fastqc

> module load bbc2/parallel/parallel-20240922 bbc2/fastqc/fastqc-0.12.1 

Let's run fastqc on the fastq files without using `parallel` (we can use `time` to measure how fast it goes): 

    $ time fastqc *.fastq.gz  # This takes about 30 seconds to run
    real    0m25.311s  # Real time                                                                         │
    user    0m24.606s  # CPU time                                                                          │
    sys     0m1.030s   # Time used by the system (not important)

To run this in parallel, first we must call `parallel`: 

> parallel

For the first test, we'll use the `--dryrun` tag to see what commands `parallel` will execute before running them: 

> parallel --dryrun

Next, we tell `parallel` what tool we want to parallelize: 

> parallel --dryrun fastqc

We can feed the same list as we did before: `*.fastq.gz`, but we need to inform parallel that we're giving it split input using `:::` 

    $ parallel --dryrun fastqc ::: *.fastq.gz 
    fastqc SRR8269910_1.fastq.gz
    fastqc SRR8269910_2.fastq.gz
    fastqc SRR8269911_1.fastq.gz
    fastqc SRR8269911_2.fastq.gz
    fastqc SRR8269912_1.fastq.gz
    fastqc SRR8269912_2.fastq.gz
    fastqc SRR8269913_1.fastq.gz
    fastqc SRR8269913_2.fastq.gz
    ....

Once you've confirmed the commands will run correctly, we can remove `--dryrun` and run `parallel` for real:

> parallel fastqc ::: *.fastq.gz  # This goes much faster

We can also add the time command to compare it against fastqc without `parallel`: 

    $ time parallel fastqc ::: *.fastq.gz  # To see how fast it goes
    real    0m13.585s  # Half the time                                                                            │
    user    1m55.001s  # ~4x the amount of CPU time                                                               │
    sys     0m10.868s

Parallel can be fed a list of input using a file: 

> ls *.fastq.gz > input.txt

Instead of using 3 hyphens `:::`, we use four hyphens `::::` to indicate that the information is listed in a file. 

> parallel fastqc :::: input.txt

    $ time parallel fastqc :::: input.txt  
    real    0m13.437s  # No real difference in time                                                         │
    user    1m51.516s  # Still about ~4x the amount of CPU time              
    sys     0m10.765s

`parallel` can be used with most tools, but keep in mind that it multiplies the load on your available resources. Without restrictions, `parallel` will use *all* the cores available to it. You can use the `-j` tag in parallel to restrict the number of cores `parallel` uses simultaneously. 

> parallel -j 2 fastqc :::: input.txt #will only run on two cores at a time

    $ time parallel -j 2 fastqc :::: input.txt
    real    0m27.268s  # No real time benefit when just running 2 cores                                                                                   │
    user    1m27.412s  # Still using more computer resources than a non-parallel run                                                                                    │
    sys     0m7.194s

> parallel -j 4 fastqc :::: input.txt

    $ time parallel -j 4 fastqc :::: input.txt
    real    0m13.771s  # Running 4 threads, we get all of the benefit                                                                          │
    user    1m29.855s  # And we don't use as many resources                                       │
    sys     0m7.390s

Core availability on the HPC is ultimately restricted by the node and the number of cores requested on the session start page. The same restrictions apply to the RAM available. Basically, if you want to maximize speed by running `parallel`, you'll need to maximize your available cores and RAM. 

### tmux

`tmux` is short for Terminal Multiplexer and is used to run concurrent terminal sessions *within* a single session. It's a way to "parallelize" your terminal sessions as well as organize jobs and run them in the background even after you log off the HPC. You can even run `tmux` in VS Code's terminal.

Let's start a new tmux session. 

> tmux new -s new_session

This should bring you to a fresh terminal window with a green line along the bottom. You've opened a `tmux` session and can now interact with it once after using "ctrl" + "b":

    `"`	 # Split pane horizontally
    `%`	 # Split pane vertically
    `o`	 # Switch between panes
    `x`	 # Kill current window
    `&`	 # Close current window and exit session (saves other active windows)

We can also create new sessions inside a tmux session: 

> tmux new -s newer_session -d  # Errors without -d tag

Use "ctrl" + "b" then "d" to "detach" or exit from the `tmux` session, though it does not close any processes

If you log out of your terminal or exit `tmux`, you can log back in and find your old session using

> tmux ls               # To see your old sessions

> tmux attach -t <ID#>  # <ID#> is the number you find all the way to the left in your `tmux ls` output

When you've made too many sessions and you don't need any of them use this: 

> tmux kill-session -a  # Kills all sessions except for the one you're currently in

> tmux kill-server      # Kills all tmux sessions

### Rscript -e

We're using R, so we'll need to load an R module:

> module load bbc2/R/R-4.5.0

Rscript is most commonly used to run `.R` files, but it can be used to run small tasks in the command line without having to run a file using the `-e` tag. 

> Rscript -e 

It can be used as a calculator:

    $ Rscript -e '5+6'  # Addition
    [1] 11
    $ Rscript -e '5-6'  # Subtraction
    [1] -1
    $ Rscript -e '5*6'  # Multiplication
    [1] 30
    $ Rscript -e '5/6'  # Division
    [1] 0.8333333
    $ Rscript -e '5^2'  # Exponents
    [1] 25
    $ Rscript -e 'log(5,2)'  # Logarithms (log2 of 5)
    [1] 2.321928
    $ Rscript -e '5%%2'  # Modulus (shows only the remainder from a division calculation)
    [1] 2

String lines of R code together with `;` to get multiple results: 

    $ Rscript -e '5+6; 5-6; 5*6; 5/6; 5^2; log(5,2); 5%%2'
    [1] 11
    [1] -1
    [1] 30
    [1] 0.8333333
    [1] 25
    [1] 2.321928
    [1] 1

Conveniently, you can write R code directly in your terminal without `;` by not closing your quotes: 

    $ Rscript -e 'x <-5
    > y <- 6
    > x+y
    > '
    [1] 11

We can view and manipulate files:

    $ ls *.fastq.gz > fq_list.txt 
    $ Rscript -e 'read.csv("fq_list.txt", header = FALSE)
    > df$V2 = rep("fastq_file", nrow(df))
    > print(df)
    > df[,c(2,1)]
    > '

Pass arguments from outside the command line into your Rscript expression

    $ Rscript -e "args<-commandArgs(TRUE); print(args[1]); print(args[2])" string1 string2
    > [1] "string1"
    > [1] "string2"

The biggest thing to take away from this is that `Rscript -e` is best used for small tasks you don't need to save. 

### Bash scripts

Bash scripts are executable files that can run your command-line code. These are incredibly useful for saving and replicating commands you've used, as well as automating those commands.

Use the `touch` command to generate a file: 

> touch bash_script.sh

You can open your bash script in VS Code to edit it. One of the more useful commands is the `echo` command, which is bash's "print" function. 

    echo "Hello world"  # add this to your file

You can run your bash script with the `sh` command: 

    $ sh bash_script.sh
    Hello world

You can define and call variables in your script: 

    x="Hello"  # Be careful to NOT use spaces when defining variables while writing in bash
    y="world"
    echo $x $y

Command line arguments can be passed directly to bash scripts. Add the following line to your bash script
    
    x="Hello"  # Be careful to NOT use spaces when defining variables while writing in bash
    y="world"
    echo $x $y
    echo $1 $2

Now execute your bash script and add two arguments to the end of the command: 

    $ sh bash_script.sh Hi there
    Hello world
    Hi there

Use bash scripts to save commands as variables and call them

    x="Hello"  # Be careful to NOT use spaces when defining variables while writing in bash
    y="world"
    echo $x $y
    echo $1 $2
    var=$(ls *.fastq.gz)  # Save command output as a variable with parentheses $(<command>)
    echo ${var}           # Call your command line variable with curly brackets ${<var_name>}
    
Call software modules in your bash script and execute code with them: 

    module load bbc2/fastqc/fastqc-0.12.1
    fastqc *.fastq.gz 

Use them as a place to save commands and have all the output in one place:

    module load bbc2/parallel/parallel-20240922
    module load bbc2/fastqc/fastqc-0.12.1
    
    file_list=$(ls *.fastq.gz)  

    parallel --dryrun -j 4 fastqc ::: ${file_list}  

    time parallel -j 4 fastqc ::: ${file_list}

Save output from your bash script with the `>` operator: 

    $ sh bash_script.sh > output.txt
    .... 

View your output with the `cat` command: 

    $ cat output.txt
    fastqc SRR8269910_1.fastq.gz
    fastqc SRR8269910_2.fastq.gz
    fastqc SRR8269911_1.fastq.gz
    fastqc SRR8269911_2.fastq.gz
    ....

Save *all* output from your bash script with the `>` and `2>&1` operator:

    $ sh bash_script.sh > output.txt 2>&1
    $ cat output.txt
    ....
 
Hopefully, this is useful! 
