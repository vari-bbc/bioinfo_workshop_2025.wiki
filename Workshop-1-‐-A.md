# 2025 BBC Workshop Session 1 - Advanced Tips and Tricks

### VSCode

VS Code is a feature-rich text editor that is available to all HPC users through [OnDemand](https://ondemand.vai.zone). Along with managing code, VS Code has a terminal, Git integration and supports syntax for many different coding languages. 

1. To open a VS Code session for to [OnDemand](https://ondemand.vai.zone)
2. Click on the VS Code box to open the session options menu 
![OnDemand](onDemand_screenshot.png)
3. Fill in the working directory with `/varidata/researchtemp/hpctmp/bbc_workshop_2025/`
4. You can prioritize partitions for your session using commas between node types: `short,long,bigmem`
5. Runtime of 1 hour
6. Click `Launch`
![OnDemand_Launch](VS_Code_session_options_screenshot_2
<img width="934" height="325" alt="Interactive_Sessions_List_VS_Code_screenshot" src="https://github.com/user-attachments/assets/b3ad46f6-53ad-4258-a6b7-5770b7d23214" />
<img width="1277" height="551" alt="onDemand_screenshot" src="https://github.com/user-attachments/assets/d92775aa-0e19-44b2-a73d-a0e95ba1fb4d" />
<img width="1586" height="463" alt="post_tmux_session" src="https://github.com/user-attachments/assets/7b09622e-895a-4e85-ad45-83ceb43d0738" />
<img width="1582" height="461" alt="pre_tmux_session" src="https://github.com/user-attachments/assets/13137b67-6644-4bec-b45c-416dd86c0e82" />
<img width="1914" height="915" alt="VS_Code_newsession_screenshot" src="https://github.com/user-attachments/assets/8511287d-ae37-4cb9-bc94-01b05bb9f54a" />
<img width="2252" height="1178" alt="VS_Code_newsession_Screenshot_2" src="https://github.com/user-attachments/assets/69d8c8b0-a242-4a36-8585-aa9464bd8473" />
<img width="1243" height="765" alt="VS_Code_session_options_screenshot_2" src="https://github.com/user-attachments/assets/eade58e7-702f-4138-847f-097ee8d3ed60" />
.png) #Change this to the home directory
7. Wait a moment for your session to begin and connect once it does
![Ondemand_ISL](Interactive_Sessions_List_VS_Code_screenshot.png) 
8. You're in!
![VS_Code_Session](VS_Code_newsession_screenshot.png)

### Open the terminal in VS Code
VS Code has an integrated terminal you can use to access the HPC. Open it from the menu button found at the top left to the left of `EXPLORER`. 

Click "Terminal" and then "New Terminal"

OR 

Press "ctrl" + "shift" + "`"

### Using find

Bash's `find` tool is a great resource for searching through files and directories if you're not sure where they are, but you know some information about them. 

We need to find the directory where we can build our own workspace for the workshop. Heres what we know about the directory:

1) We're looking for a directory
2) The directory is somewhere in `/varidata/researchtemp/hpctmp/`
3) It contains a sub-directory called `day1A`
4) It's not buried very deep in beyond `/varidata/researchtemp/hpctmp/`
5) You'll have access to it (permissions)

Using these pieces of information, you can use `find` to search for our target directory.

Firstly, we need to give `find` a directory to begin searching:

> find /varidata/researchtmp/hpctmp

Next, we know we're looking for a directory, so we will limit our search results to directories with the `-type` argument: 

> find /varidata/researchtemp/hpctmp -type d  # use `-type f` to scan for files, not directories

It contains `day1A`, so we use `-name` to tell the program the results should contain "day1A":

> find /varidata/researchtemp/hpctmp -type d -name "day1A"

We can use the `-maxdepth` argument to speed up our search and clean up our output. `-maxdepth` limits how far into a given directory `find` will search: 

> find /varidata/researchtemp/hpctmp -type d -name "day1A" -maxdepth 3

We know we'll have access to the directory we're searching for, so we can ignore directories without permissions. `2> /dev/null` removes permission errors from output: 

> find /varidata/researchtemp/hpctmp -type d -name "day1A" -maxdepth 3 2> /dev/null

Once you've found it, navigate to it in your terminal AND in your explorer: 
    File > Open Folder 
    OR
    Press "ctrl" + "k", then "ctrl" + "o"
    Then copy/paste the path you've found

This should bring up a list of files in the `EXPLORER` tab on the left of your screen.

Once you've made it to your target directory, make yourself a new directory and `cd` into it: 
> mkdir robert.fillinger
> cd robert.fillinger

Now we can do some bioinformatics projects. 

### Using GNU parallel: 

Parallelization is a very powerful computation technique you can use to split processes into threads so your processors can spread the computation across multiple cores to finish them faster. A lot of bioinformatics tools have an option called "threads" that tells the code to split your process up and to finish it faster. Even using tools with built in parallelization, they may take a while to run and you may have multiple jobs you need to run. The `parallel` tool allows you to run those multi-core jobs concurrently. 

Firstly, we need some data to work on. Let's build some symlinks of fastq files found in `../day1B/RNA_GSE123235/raw_data/`

> ln -sr ../../day1B/RNA_GSE123235/raw_data/SRR*.fastq.gz ./

Now, we'll load two modules: parallel and fastqc

> module load bbc2/parallel bbc2/fastqc 

Let's run fastqc on the fastq files without using parallel (we can use `time` to measure how fast it goes): 

    $ time fastqc *.fastq.gz  # This takes about 30 seconds to run
    real    0m25.311s  # Real time                                                                         │
    user    0m24.606s  # CPU time                                                                                     │
    sys     0m1.030s   # Time used by the system (not important)

To run this with parallel, first we must call parallel: 

> parallel

Next, we tell parallel what tool we want to parallelize: 

> parallel fastqc

We can feed the same list as we did before: `*.fastq.gz`, but we need to inform parallel that we're giving it split input using `:::`: 

>$ parallel fastqc ::: *.fastq.gz  # This goes much faster

    $ time parallel fastqc ::: *.fastq.gz  # To see how fast it goes
    real    0m13.585s  # Half the time                                                                            │
    user    1m55.001s  # ~4x the amount of CPU time                                                                      │
    sys     0m10.868s

Parallel can be fed a list of input using a file: 

> ls *.fastq.gz > input.txt

Instead of using 3 hyphens `:::`, we use four `::::` to tell parallel the information is listed in a file. 

> parallel fastqc :::: input.txt

    $ time parallel fastqc :::: input.txt  
    real    0m13.437s  # No real difference in time                                                                            │
    user    1m51.516s  # Still about ~4x the amount of CPU time                                                                      │
    sys     0m10.765s

`parallel` can be used with most tools, but keep in mind that it multiplies the load on your available resources. Without restrictions, `parallel` will use *all* the cores available to it. You can ust the `-j` tag with parallel to restrict the number of threads running simultaneously. 

> parallel -j 2 fastqc :::: input.txt #will only run two jobs at a time

    $ time parallel -j 2 fastqc :::: input.txt
    real    0m27.268s  # No real time benefit when just running 2 threads                                                                                    │
    user    1m27.412s  # Still using much more computer resources                                                                                     │
    sys     0m7.194s

> parallel -j 4 fastqc :::: input.txt

    $ time parallel -j 4 fastqc :::: input.txt
    real    0m13.771s  # Running 4 threads, we get all of the benefit                                                                          │
    user    1m29.855s  # And we don't use as many resources                                       │
    sys     0m7.390s

Core availability on the HPC is ultimately restricted by the node and how many cores requested on the session start page. The same restrictions apply to the RAM available. Basically, if you want to maximize speed by running `parallel`, you'll need to maximize your available cores and RAM. 

### Using tmux

`tmux` is short for Terminal Multiplexer and is used to run concurrent terminal sessions *within* a single session. It's a way to "parellelize" your terminal sessions as well as organize jobs and run them in the background even after you log off the HPC. You can even run `tmux` in VS Code's terminal.

Let's start a new tmux session. 

> tmux new -s new_session

This should bring you to a fresh terminal window with a green line along the bottom. 
![pre_tmux_session](pre_tmux_session.png)
![post_tmux_session](post_tmux_session.png)

You've opened a `tmux` session and can now interact with it once after using "ctrl" + "b":

    `"`	 # Split pane horizontally
    `%`	 # Split pane vertically
    `o`	 # Switch between panes
    `c`	 # Create new window
    `n`  # Next window
    `p`  # Previous window
    `x`	 # Kill current window
    `&`	 # Close current window and exit session (saves other active windows)

We can also create new sessions inside a tmux session: 

> tmux new -s newer_session -d  # Errors without -d tag

Use "ctrl" + "b" then "d" to "detach" or exit from the `tmux` session, though it does not close any processes

If you log out of your terminal or exit `tmux` you can log back in and find your old session using

> tmux ls               # To see your old sessions
> tmux attach -t <ID#>  # <ID#> is the number you find all the way to the left in your `tmux ls` output

When you've made too many sessions and you don't need any of them use this: 

> tmux kill-session -a  # Kills all session except for the one you're currently in
> tmux kill-server      # Kills all tmux sessions


### Using Rscript: 

We're using R, so we'll need to load in an R library:

> module load bbc2/R/R-4.5.0

Rscript is most commonly used to run `.R` files, but it can be used to run small tasks in the command line without having to run a file using the `-e` tag

It can be used as a calculator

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

String commands together with `;` to get multiple results: 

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

### Using bash scripts

