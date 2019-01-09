# How to get access

Apply here:
[https://www.metacenter.no/user/application/form/notur/](https://www.metacenter.no/user/application/form/notur/)

Use Feide user names if you have it. If not: create your own 7-8 letter username from your first and last name. Karin wants to be able to tell who is who, that is not doable from VI usernames.

 * Organization is Veterinærinstituttet.
 * Project is NN9305K	
 * Resource is Abel.	
 
Your account will be approved by the USIT people and also me within a day or two. You will then have to set your password. Use the instructions in the link below to do that. NOTE: do not reuse either UiO or Vetinst passwords for your Abel account!

* [How to set your password](https://www.sigma2.no/changepassword)

After that, send email to Karin, so that she can get you on the internal email list for abel users.

Note, by getting a user account, you are agreeing to follow the IT regulations at the UiO, since Abel belongs to them. Please read these thoroughly:

[https://www.uio.no/om/regelverk/it/it-reglement.html](https://www.uio.no/om/regelverk/it/it-reglement.html)
  
# How to access abel

## Windows:

Download and install the putty program. 
[www.putty.org](http://www.putty.org/)
You can find a user manual for how to connect here:
[http://support.suso.com/supki/SSH_Tutorial_for_Windows](http://support.suso.com/supki/SSH_Tutorial_for_Windows)

## Mac and Linux:

'username' below is your abel username. 

Use a terminal, and the command `ssh username@abel.uio.no`
 
# Our work areas

We have two main work areas:

`/projects/nn9305k`: This is the main data area. All project data should be located here. 

`/work/projects/nn9305k`: This is where common resources, such as programs and common databases should live.

# On first time login

Please follow instructions in the main work area: `/work/projects/nn9305k/samplefiles/new_user.txt` file.

# NEWS and README file

Please read the `README` file in the work area: `/work/projects/nn9305k/` regularly. Also, NEWS will be posted in the `NEWS` file. Check that one out regularly too.

#### Configuring shortcuts commands to work and project folders

in your *"home-home"*:`usit/abel/u1/username` : ls -a' you should see a file: `.bash_login`

You can add shortcuts to those paths using `alias`command. Open `.bash_login`and type your commands **right before** the `umask ...` line. Ex.
```
alias cdproj='cd /projects/nn9305k' 
alias cdwork='cd /work/projects/nn9305k' 
```
To activate type: `source ~/.bash_login` - or logout and in again. Check if commands do the work: if they send you to the correct path `pwd`

# Raw data 

All **raw data** should go into the projects folder called datasets: `/projects/nn9305k/datasets` .

Under that, you will find a set of directories, one for each type of sequencing. 

First: 
> - [ ] Put your tar file in the appropriate directory, and 

> - [ ] lock it (*setting user permissions*) as described below. Then, 

> - [ ] unpack it, so that you have an unpacked directory next to it (*keep both files in your directory*). Then, 

> - [ ] log your data as described in the `DataRegistry.txt` file. **Please fill this one out.**

Second,
> - [ ] fill out a `work/projects/nn9305/samplefiles/README_datafile`

> - [ ] rename it to your `samplename_Date*(YYYYMMDD)*_README`, and 

> - [ ] store it next to your raw data file `/projects/nn9305k/datasets/"data_type"`. 

> NB: `data_type` is either `metagenomics`, `transcriptomics` or `wgs`. 

# Keeping raw data safe 

It is often desirable to ensure that nobody can even by accident overwrite or delete raw data. To ensure that raw data is write protected, do the following:

`chmod 444 name_of_file`

on all data files, that will ensure that you can’t accidentally delete them (by setting appropriate user [permissions])

> Reminder: looking at data permissions: `ls -l` . Reading permissions: `type` `user` `group `  `all `.
   > - 1 character: `type`:  `d` directory. `-` file.
   > - 3 characters: of each`user` (you), group (other members of group defined) , all (everyone else). 
   > - `r` read, `w` write, `x` execute `-` no permission


#  How things should be organized

For things that you expect that only you will use, use the projects home directory you created with your username.

For projects that several people will access, create them in the top directory of the project, i.e. directly under nn9305k.

Note: all common directories should have a README file in them, describing the purpose of the project, and who has access.
For this you can find a template README file in the samplefiles directory. 

Recommended directories for projects are:

* `analysis`: all analysis should go here
* `scripts`: R scripts, python scripts etc should go here
* `tmp`: this is the play directory. NOTE: this directory may be emptied without warning iff we have space issues
* `logs`: log files go here

# Log files

Humans are terrible at remembering what they have done. It is thus highly recommended that you write down what you have done and why; please, also include your reasoning for decisions, those can often be hard to chase up later.

Log files go in the log directory. I recommend you create one per day, and that you name the file like this:

**year_month_date_username.txt**

For instance, for karinlag it could be **2016_02_22_karinlag.txt**

# Editor

There are several editors available, however, the simplest one to use is probably nano. Type in nano on the command line, and you will see it in the terminal window.
  
# How to transfer files

Filezilla is a program that can be used on both on Windows and Mac. This program gives drag-and-drag transfer of files. Please remember, transfer can take a bit of time. 

Note: please register data in the data registry once transferred. 
You can also look at [Transferring data Abel page] and at the [Bioinformatic course] setup page, also to check if you files transferred correctly.

# Software

We have two ways of using software, either through conda, or through modules.

## Conda

To see what we have installed via conda, check out `conda env list`. This software can be activated either with a `conda activate name` or `source activate name`, depending on the package.

## Modules

* Look at list of modules: `module avail`
* Use specific module: `module load module_name` (name as listed above)

There are also some software in

`/work/projects/nn9305k/bin`

but those should be considered secondary.

# Queuing system 

You can run small programs directly on the command line, however, for anything that is expected to take a bit of time, you need to use the queuing system. This system is called **SLURM**. To use this system, what you need is basically to have a wrapper around your command. This wrapper contains options to the queuing system that explains to it how much resources the user expects the program to use. 

You can find an example file for this in the `samplefiles` directory in the projects area. 

You can also get more information and help on it from UiO:

[https://www.uio.no/english/services/it/research/hpc/abel/help/user-guide/queue-system.html](https://www.uio.no/english/services/it/research/hpc/abel/help/user-guide/queue-system.html)

[Transferring data Abel page]:https://www.uio.no/english/services/it/research/hpc/abel/help/user-guide/data.html#toc7
[Bioinformatic course]:https://github.com/evezeyl/BioinfTraining/blob/master/working_with_hpc.md
[permissions]:http://swcarpentry.github.io/shell-extras/04-permissions/