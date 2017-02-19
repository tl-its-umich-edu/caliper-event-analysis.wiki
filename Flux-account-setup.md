## Create Flux account

One need to [create free Flux account](http://arc-ts.umich.edu/flux/using-flux/establishing-a-flux-allocation-and-creating-a-user-account/)

Free Flux account does not have a Flux allocation.  If you will only be using Data Science Platform (HDFS,
Hadoop, Spark, Pig, Hive, etc.) you do not need a Flux allocation, but you will need to request to be added to a Hadoop
queue instead.  Otherwise, you will need to purchase a Flux allocation in order to run jobs on Flux.  To find out about
purchasing a Flux allocation, please see the information in the red box at
http://arc-ts.umich.edu/systems-and-services/flux/

## Login into Flux Account

Type: ssh -l uniqname flux-login.arc-ts.umich.edu [replacing your uniqname in the command]

## Set right Python environment

Following text is taken from arc-ts support email:

Please run the command

`which python`

If the command above returns /usr/bin/python then you are using the operating system version of Python, which is not
suitable for scientific computing or research.  We have several versions of Python installed which come with large
numbers of Python packages already installed (including pip and matplotlib).  You can get a list of these versions of
Python by running the command "module avail python".  You can then use the "module load" command to select the version
you want.  I recommend using Anaconda Python -- we have versions of Anaconda Python available for both Python 2.x and
Python 3.x.  For example,

`[markmont@flux-build2 ~]$ module avail python`

Rebuilding cache, please wait ... (written to file) done.

------------------------- /sw/arcts/centos7/modulefiles --------------------------
   python-dev/3.5.2    python-epd/7.6-1

-------------------------- /sw/lsa/centos7/modulefiles ---------------------------
   python-anaconda-arc-connect/latest        python-anaconda3/latest
   python-anaconda2/latest                   python-anaconda3/201607 (D)
   python-anaconda2/201607            (D)

-------------------------- /sw/med/centos7/modulefiles ---------------------------
   biopython/1.60 (D)

  Where:
   D:  Default Module`

Use "module spider" to find all possible modules.
Use "module keyword key1 key2 ..." to search for all possible modules matching
any of the "keys".

`[markmont@flux-build2 ~]$ module load python-anaconda2/latest`

`[markmont@flux-build2 ~]$ python`

Python 2.7.12 |Anaconda custom (64-bit)| (default, Jul  2 2016, 17:42:40)
[GCC 4.4.7 20120313 (Red Hat 4.4.7-1)] on linux2
Type "help", "copyright", "credits" or "license" for more information.
Anaconda is brought to you by Continuum Analytics.
Please check out: http://continuum.io/thanks and https://anaconda.org
>>> import matplotlib.dates as mdates
>>>

If you need a Python package that is not already installed as a part of Anaconda Python, you can either ask us to
install it for you centrally, or you can install it yourself by running the command

`pip install name_of_package --user`

...where you should replace name_of_package above with the name of the Python package that you want to install.  The
"--user" option tells pip to install the package in your Flux home directory, rather than centrally for all users of the
cluster.

For more information about the "module" command, please see
http://arc-ts.umich.edu/document/managing-software-with-lmod/

For more information about using Python on Flux, please see
http://arc-ts.umich.edu/software/python/

## On Display setting

`RuntimeError: Invalid DISPLAY variable`

The error message says that the DISPLAY environment variable is not valid.  This is in the context of trying to create a
QT application object.  As you know, QT is a GUI toolkit for X Windows and other graphical environments.

When you connected to the Flux login node, did you enable X forwarding?  If not, do so and you should then be able to
start graphical applications.  How you do so will depend on whether you are connect via SSH or PuTTY, as well as which
operating system your local computer is running.  If you would like instructions for how to connect with X forwarding
enabled, please let me know what operating system your computer is running.

Please note that due to limitations in X Windows itself, responsiveness of GUI applications that use X forwarding may be
poor -- and, if you are connected through the U-M VPN, performance may be bad enough to be unacceptable.  For better
performance, I recommend using VNC instead (see http://arc-ts.umich.edu/arc-connect/ ), but in order to use VNC you will
need to purchase a Flux allocation.  You will also need to purchase a Flux allocation if you will be doing any computing
on Flux, as the login nodes are only for managing data, software, and jobs.

Please let me know if you have any questions.