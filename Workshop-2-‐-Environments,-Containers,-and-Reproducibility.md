## Introduction

If you’d like to review last week’s session (command-line tips & tricks), view the wiki pages for Workshop [1A](https://github.com/vari-bbc/bioinfo_workshop_2025/wiki/Workshop-1A-%E2%80%90-Advanced-Tool-Tips-and-Tricks) and [1B](https://github.com/vari-bbc/bioinfo_workshop_2025/wiki/Workshop-1B%E2%80%90-Command%E2%80%90line-tips-and-tricks).

The first half of Workshop 2 is centered around the following situational framing:
- You’d like to use a specific (command-line) bioinformatics tool… how do you get (download? install? load?) this software so that you can use it?

> [!NOTE]
> Get started by opening up an OnDemand VS Code session. Go to [ondemand.vai.zone](http://ondemand.vai.zone), and click the “VS Code” icon. Use your home directory (`/home/firstname.lastname`). Make sure you can access the terminal at the bottom of your VS Code window. We’ll use this throughout the workshop.


## Environments

An **environment** is the context your software runs in – the combination of all the tools, libraries, and settings available at that moment. Two different environments might have different versions of the same software (e.g., Python 3.8 vs. 3.11), or different tools installed.

### Why Environments Matter

1. **Reproducibility**: Just as reproducibility is important for scientific experiments, you also want to ensure that your computational analysis or workflow will run the same way in the future, or on someone else’s machine. Keeping track of your environment ensures results can be exactly reproduced.
    
2. **Isolation**: Different projects may need different tools or software versions. Isolating environments prevents conflicts (e.g., one project uses R 4.3, another needs 4.5).
    
3. **Portability**: A well-defined environment can be recreated elsewhere – on your laptop, on VAI’s HPC, or in the cloud.
    

Every environment defines *where* your software tools live and how they’re found – which brings us to the `$PATH` variable and the `which` command.

### Understanding PATH and Finding Commands

When you run software on the command-line (e.g., on VAI’s HPC), your computer needs to know *where* to find the program you’re asking it to run. This is controlled by something called your PATH – a special environment variable in Linux that lists all the directories the system searches through when you type a command. For example, when you type `ls`, Linux looks through each directory listed in your PATH to find a program called `ls`.

If it can’t find it, you’ll see an error message like this:
`-bash: ls: command not found`

You can use the `which` command to see where a command is located on your system. (usage: use which followed by the command you’re using – e.g., `which ls`).

> [!NOTE]
> Recall the `ls` command covered in the last workshop. Type `which ls` in your terminal. What full path do you see for this command?

> [!NOTE]
> Find the paths for the following commands: `pwd`, `mkdir`, and `non_existent_command`. What do you see? What happens when the command doesn’t exist?

Some common ways to create and/or easily modify environments include environmental modules, conda, and docker/singularity – we’ll cover each of these below.

## Linux Environment Modules

We do have software that’s already installed on the HPC for usage by anyone at VAI. The BBC makes a lot of bioinformatics-related tools available via “modules”. All of the BBC’s modules have the prefix “bbc2”

What are linux modules? – a mechanism for loading a software for a given task.

Quick command list:

| description | command |
| --- | --- |
| list available modules  | `module avail` |
| list your currently loaded modules | `module list` |
| load a module | `module load modulenamehere` |
| unload a module | `module unload modulenamehere` |
| unload all modules | `module purge` |
| list available modules that start with a specific prefix  | `module avail bbc2/sam` |
| how to use the software for a given module | after loading, look at any instructions that print to screen. also try using `command --help` or `man command` |

The BBC has some additional information about our environmental modules at VAI on [our SharePoint page](https://vanandelinstitute.sharepoint.com/sites/BBC/SitePages/BBC-Software-on-HP.aspx).
<img width="1440" height="789" alt="Screenshot_2025-10-02_at_12 18 39_PM" src="https://github.com/user-attachments/assets/c29fd9b1-252b-4f15-88bf-996bea6b5182" />

> [!NOTE]
> How many python modules does the BBC have? 
(And what command(s) did you use to find this?)

> [!NOTE]
> Load the Clair3 module. Run the example command given. 
Rate how difficult this experience was on a scale of 1 (easy) to 5 (extremely difficult).


> [!TIP]
> What if there’s a software/tool I want to use and it’s not available as a module on VAI’s HPC? A few options are shown below…

1. [Request the BBC](https://varibbc.atlassian.net/servicedesk/customer/portal/1/group/1/create/14) to install the software and create a module (usually a quick process)! – usable by anyone at VAI
    
<img width="1440" height="787" alt="Screenshot_2025-10-02_at_12 21 16_PM" src="https://github.com/user-attachments/assets/4065f48f-e4fc-4f67-a385-6f35bed834fd" />
<img width="1440" height="787" alt="Screenshot_2025-10-02_at_12 21 31_PM" src="https://github.com/user-attachments/assets/2bd52aa6-ce98-4155-a9e6-6f6d5b1ce871" />

2. conda – usually personal for your user
3. docker/singularity – usable by whoever can access the file
4. get from github – usable by whoever can access the file

> [!IMPORTANT]
> Key take-away: The BBC has numerous bioinformatics software installed on the HPC using easy-to-use environmental modules.

---

### conda

Conda is an open source package management system and environment management system for installing multiple versions of software packages and their dependencies and switching easily between them.

The key feature we’ll highlight here is environment management: creating isolated virtual environments that keep different projects and their specific software versions separate. 

- if Project A requires python 3.13.7, while Project B requires python 2.7.18 – trying to install them both while having specific dependencies for each one gets tricky and leads to conflicts.
- With conda, you can create an isolated environment for Project A with python 3.13.7 and all the other packages you need, and create a separate environment for Project B. Because these multiple environments are isolated and independent of each other, simply activate the environment you need for the project you’re working on, and deactivate it when you’re done.

Conda has easy-to-follow installation instructions [here](https://www.anaconda.com/docs/getting-started/miniconda/install) (I’d recommend using miniconda via the command-line on the HPC).

<img width="2696" height="2966" alt="Screenshot_2025-10-08_at_10 52 12_AM" src="https://github.com/user-attachments/assets/4699b51c-55f4-4abf-b885-5dcbdfe553d6" />

However, a few tips and disclaimers about using conda at VAI:

- **Don’t install in your home directory**. If you choose to install for your user on the HPC, please install into somewhere your lab’s folder (e.g., something like `/varidata/research/projects/labname/yourname/tools/miniconda/`) – i.e., do NOT install into your home directory (i.e., `~` or `/home/yourusername/`). Because of space constraints for users’ home directories on VAI’s HPC, your conda will likely use up all available space, and lead to other issues down the road. Avoid this from the start by installing into somewhere in your lab’s folder.
- **BBC support for conda may be limited.** Troubleshooting conda environments is notoriously difficult and finicky, so if you choose to use conda, the BBC may not be able to help. As a general recommendation, keep the tools needed for different analyses / analysis steps in isolated conda environments (i.e., not all in your base environment or one mega-environment) – in large environments, conflicts can be difficult to resolve.
- **Use alternatives**. We generally recommend module files instead: will be fast (compiled for HPC) (reminder: you can request additional softwares/modules to be added)

## Docker + Singularity on VAI’s HPC

What is a Docker container / containerization?

- Docker is a platform that uses containerization technology to create, deploy, and run applications in isolated environments called containers.
- Containers are lightweight, portable, and self-sufficient units that include everything needed to run a piece of software, including the code, runtime, libraries, and system tools.
- Docker containers can run on any computer that has Docker installed, making it easy to share and deploy applications *consistently* across different environments.

There are a lot of bioinformatics tools that are containerized and available via [Docker Hub](https://hub.docker.com/). However, Docker itself requires permissions that most users at VAI don’t have for security reasons. Instead, Singularity is commonly used on HPC systems as it allows users to run containers without needing these permissions.

To use a Docker container on our HPC, you can convert it to a Singularity image using the `singularity pull` command. For example:
`singularity pull docker://repository/image:tag`

- Once you have the Singularity image, you can run it using:
    
    ```bash
    singularity exec image.sif command
    ```
    
    You can then use the Singularity image just like you would use a Docker container.
    
- check out [singularity’s documentation](https://sylabs.io/docs/) for more info, specifically how to [download pre-built images](https://docs.sylabs.io/guides/4.1/user-guide/quick_start.html#download-pre-built-images) and [interact with images](https://docs.sylabs.io/guides/4.1/user-guide/quick_start.html#interacting-with-images)

You’ll notice that a few of the BBC’s modules are actually just singularity containers… test out an example of this by loading the Clair3 module again.

> [!NOTE]
> Start by unloading the Clair3 module (because it was previously loaded in this workshop) using `module unload ______`.  
> Load in the module and take a close look at the example usage.  
> Now, load the DeepVariant module, and look at the example usage.  
> What similarities do you notice about these?


## Version control (Git/GitHub)

*how we track and share our reproducible work*

1. Why Version Control?
    - Git is like “track changes” for code and data files
    - It records what changed, when, and by whom — and GitHub lets you share that history or collaborate.
    - no need for `analysis_v1.R`, `analysis_v2.R,` `analysis_final.R`, `analysis_final_working.R`... etc.

1. The Core Ideas
    
    
    | Concept | What it means | Analogy |
    | --- | --- | --- |
    | **Repository (repo)** | A folder tracked by Git | A project binder |
    | **Commit** | A snapshot of changes | A saved version |
    | **Branch** | A line of development | A “draft” or experiment |
    | **Remote** | A copy of the repo on GitHub | Cloud backup |
    
    Most workflows involve a **local repo** on your laptop (or the HPC) and a **remote** copy on GitHub.
    
2. Basic Git Workflow
    
    Note that we won’t actually run this together – but it’s here as a reference if you ever need it. 
    
    1. **Clone a repository** (download someone else’s project or your own):
        
        ```bash
        git clone https://github.com/<user>/<repo>.git
        cd <repo>
        ```
        
        You now have a full local copy.
        
    2. **Check status:**
        
        ```bash
        git status
        ```
        
        See what’s changed.
        
    3. **Track and commit changes:**
        
        ```bash
        git add <filename>
        git commit -m "Describe what changed"
        ```
        
    
    1. **View history or differences:**
        
        ```bash
        git log
        git diff
        ```
        
    
    1. **Sync with GitHub:**
        
        ```bash
        git push  # upload changes to the GitHub website
        git pull  # download all updates from others (who have pushed to GitHub)
        ```
        

  This keeps code and notebooks synchronized across the HPC, your own computer, and between your collaborators.

1. Using Releases/Tags
    - GitHub **releases** are snapshots of a repo at a specific tag (e.g., “v1.0”).
    - Useful for papers, analyses, or reproducible workflows — you can cite a specific version.
    - Interactive demo:
        - Go to the [minimap2](https://github.com/lh3/minimap2) repo – this is a tool for aligning reads to a reference
        - Visit the “Releases” tab of the repo → show versions
        - Can download the code for a specific release (zip/tar)

> [!NOTE]
> Look at the dates of the most recent releases -- how recent is the latest release?

> [!NOTE]
> What types of information is included in the description for each release? 

> [!IMPORTANT]
> Key take-away: Version control helps you reproduce past results and collaborate safely.

## Reproducibility within R

### Starting an RStudio OnDemand Session

**What is OnDemand?** A way to access HPC resources and “apps” through any normal web browser (chrome, safari, firefox, edge, etc.) – no ssh’ing or complicated tunneling required.

- see also: more info on OnDemand [here](https://vanandelinstitute.sharepoint.com/sites/SC/SitePages/HPC-OnDemand.aspx)
    
<img width="1440" height="789" alt="Screenshot_2025-10-02_at_12 27 21_PM" src="https://github.com/user-attachments/assets/68e63ae9-a94a-42eb-9ac5-073b2d0578e3" />

One of our available HPC OnDemand apps: RStudio – what we’ll use briefly in this next section. RStudio lets us see the ideas of environments and version control in action.

Open RStudio OnDemand:

1. Go to [http://ondemand.vai.zone/](http://ondemand.vai.zone/)
2. Select “RStudio Server” to start an RStudio job
3. Job options
    - RStudio Version (latest version: `2024-12-1-563`)
    - R version (for this workshop, use R 4.5.0)
    - Partition (use `workshop` today, in the future, normally use `short` for jobs up to 1 week)
    - Runtime - hours (for this, choose 2)
    - Basic vs. Advanced Options – we’ll only use the Basic options, but feel free to use Advanced Options for special use cases (multiple sessions being used at once, etc.)
4. When job is ready, the status will change from “Starting” (in blue) to “Running” (in green). 
    1. Click the “Connect to RStudio Server” button at the bottom
5. Quick orientation
    1. should look familiar if you attended Hannah’s workshop or if you’ve worked with this on your own before!
    2. Four panes:
        - **Source editor** – where scripts and R Markdown files live
        - **Console** – where commands run
        - **Environment/History** – lists variables, datasets, etc.
        - **Files/Plots/Packages/Help** – manage your workspace and outputs
    3. In RStudio, you can create things like plots, process your data, create summarized results tables. But – this isn’t the focus of this workshop.

### R Projects

> [!IMPORTANT]
> R Projects create self-contained, reproducible working environments

- **What is an R Project?**
    - A folder that RStudio treats as a self-contained workspace.
    - Sets that folder as the default working directory automatically.
    - Keeps code, data, outputs, and environment info together.
- **Why use R Projects?**
    - Keeps work organized by project – improving reproducibility and making it easier to share work with others.
    - Ensures *relative paths* always work — no more needing to specify absolute/full paths, or even `setwd` yourself. You can use references to `data/file.txt` and `outputs/output.txt`, etc., instead of `"/varidata/research/projects/yourlab/yourname/yourproject/..."` .
    - Easy to move/share projects; they “just work” on another system, or in a different folder.

### Creating an R Project (interactive demo)

1. In RStudio:
    
    **File → New Project → New Directory** (or **Existing Directory** if your project/analysis folder already exists)
    
2. Choose:
    - New Project (first option)
    - Name your folder (`my-analysis`)
    - Project Directory location (open the folder view, click the “…” on the right side, type in `~` to place the project in your home directory)
3. Check **“Create a git repository”** box. This step is optional, but we’ll use it to connect to our earlier section on version control! 
4. (Optional)  check **“Use renv with this project”** – We *won’t* use this in this workshop, but `renv` is a way to create reproducible environments for your R projects. Read more about it [here](https://rstudio.github.io/renv/articles/renv.html)!
    
<img width="549" height="393" alt="Screenshot_2025-10-21_at_12 30 14_PM" src="https://github.com/user-attachments/assets/6b5aca98-6a44-41f7-a5de-90e15f406b7d" />

5. When this is complete, RStudio:
    - creates a `.Rproj` file
    - takes you to your project workspace – you can see your current project name on the top right side, next to the blue cube. (note that if you have multiple projects, you can switch between them here!)

> [!NOTE]
> Test whether RStudio automatically changed your working directory for you. Type in `getwd()` in your console to see your working directory – where are you working right now?

6. Connect to Git/GitHub
    - Because we clicked “Create a git repository” box, a new repo was made for us.
    - Click the “Git” Tab at the top of your “Environment/History/Connections/Git/Tutorial” Pane
    - Click “Diff” within the “Git” tab.

> [!NOTE]
> What do you see in the window that pops up when you click “Diff”?  
> What happens when you check the box that says “Staged”?  
> How would you add and commit your my-analysis.Rproj file to be tracked by Git? 


> [!IMPORTANT]
> When you use an R Project that’s under Git version control, you’re combining two key reproducibility layers:  
>   - Environment organization (R Project)   
>   - Code tracking and collaboration (GitHub)

Read more about R Projects, [here](https://r4ds.hadley.nz/workflow-scripts.html#rstudio-projects)!

---

## Addendum

a little note: part of the benefit of the BBC is the personnel here. When it comes to your computing needs, you have great resources at your disposal – google, forums, even LLMs – but don’t forget that when you’ve hit dead-ends, you can also reach out to the experts who work in your same building. If you have a specific issue you can’t figure out, [create a Jira issue](https://varibbc.atlassian.net/servicedesk/customer/portal/1/group/1) or come talk to us – odds are that we’ve either experienced something similar or can point you to other resources. We’re happy to help, and can get you on the right track.

<img width="2784" height="3054" alt="Screenshot_2025-10-08_at_4 48 46_PM" src="https://github.com/user-attachments/assets/26142c97-a6d9-4161-a1fa-9eedd5b48fb6" />



---

## Key Points

By this point in the workshop, you:

- can load and unload software via the VAI’s/BBC’s environmental modules
- are familiar with the concept and benefits of environments, and have the resources to install conda if you personally choose to use it
- know why & how we use singularity on VAI’s HPC to run Docker containers
- have a resource guiding you through general workflow of Git, and know about GitHub Releases for specific versions of software
- can launch an RStudio job, and create an R Project (with Git!) to organize your reproducible analysis
- know how to reach out to the BBC (for software/module installs, or for other general requests)

In the [next half of the workshop](https://github.com/vari-bbc/bioinfo_workshop_2025/wiki/Workshop-2B-%E2%80%90-Jupyter-Notebook), you’ll use Jupyter notebooks to run Python interactively on the HPC. 
