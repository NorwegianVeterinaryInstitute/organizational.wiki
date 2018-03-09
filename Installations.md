# Notes on how to install shit

## ariba v 2.11.1

Last installed: 2018-03-09

From history
<pre>
 1003  2018-03-09T13:18:42 module load cd-hit
 1004  2018-03-09T13:18:45 module load mummer
 1005  2018-03-09T13:18:50 module load bowtie2
 1006  2018-03-09T13:19:01 conda create -n ariba211
 1007  2018-03-09T13:19:25 source activate ariba211
 1008  2018-03-09T13:20:07 pip install ariba
</pre>

Note, had to do `conda update libgcc` because I got this error message when running ariba:

<pre>
Successfully installed ariba-2.11.1
(ariba211) [karinlag@abel ~]$ ariba -h
Traceback (most recent call last):
  File "/work/projects/nn9305k/src/anaconda3/bin/ariba", line 3, in <module>
    import ariba
  File "/work/projects/nn9305k/src/anaconda3/lib/python3.6/site-packages/ariba/__init__.py", line 56, in <module>
    from ariba import *
  File "/work/projects/nn9305k/src/anaconda3/lib/python3.6/site-packages/ariba/assembly.py", line 6, in <module>
    import fermilite_ariba
ImportError: /work/projects/nn9305k/src/anaconda3/lib/python3.6/site-packages/fermilite_ariba.cpython-36m-x86_64-linux-gnu.so: undefined symbol: _ZNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEE9_M_createERmm

</pre>