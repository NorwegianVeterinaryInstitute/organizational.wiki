# Ariba

[Ariba](https://github.com/sanger-pathogens/ariba) is installed as an anaconda environment package on the nn9305k project.

What is needed to run:

1. Ensure that you have conda in your path:

    > $ echo $PATH

    This command should show a long line with directories in it, one of these should be 
    /work/projects/nn9305k/src/anaconda3/bin

    If not, re-copy the bash_login file into your existing .bash_login file (as described in the first time user 
    documentation), log out and log in again. An alternative is to do the following:

    > $ export PATH=/work/projects/nn9305k/src/anaconda3/bin:$PATH

     Note, this will only activate conda for the terminal you are in.

2. Load necessary modules via `module load`

    These are cd-hit, mummer and bowtie2. At the moment, bowtie2 has to be loaded last of the three in
    order to work.

3. Activate the ariba environment:

    > $ source activate ariba

   To test, you should be able to do 
   
   > $ ariba -h
   
   and not get an error message.

After that, you should be able to use ariba.