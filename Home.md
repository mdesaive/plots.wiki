l# Installation #
## Enable Sysstat Data Collection ##

    aptitude install sysstat
Enable data collection in /etc/default/sysstat
## Install Gnuplot ##

    aptitude install gnuplot

## Install Plot Tool ##

    git clone https://github.com/mdesaive/plots.git

## Edit Scripts ##

The scripts are currently not very nice and reusable. (Sorry) You have to heavyly adapt the application to your needs.

### Edit create-plots.sh ###

### Create Folder for each Host to be Monitored ###

### Edit .pl Files for each Host Directory ###

### Copy sysstat Files from Hosts ###

Copy sysstat files into ./plots/<host>/sysstat-files

### Create Plots ###

./plots/create-plots.sh

You will then (hopefully) find the graphs in ./plots/diagrams

# Automate Creation of Graphs #

TODO

# Ideas #

## Use gperf ##

    pip install matplotlib
    pip install gperf

Leads to errors:

    $ python ../lib/python2.7/site-packages/gperf/gperf.py -i hera/results/sa02.csv -o diagrams-02/

    rows count: 1

    Traceback (most recent call last):
      File "../lib/python2.7/site-packages/gperf/gperf.py", line 242, in <module>
        main()
      File "../lib/python2.7/site-packages/gperf/gperf.py", line 238, in main
        graph.process()
      File "../lib/python2.7/site-packages/gperf/gperf.py", line 67, in process
        self.generate()
      File "../lib/python2.7/site-packages/gperf/gperf.py", line 109, in generate
        if self.header[3] in self.sub_categories:
    IndexError: string index out of range


## Use Gnuplot-py for Python 3 ##

    pip install numpy
    
    git clone https://github.com/oblalex/gnuplot.py-py3k.git
    cd gnuplot.py-py3k/
    python setup.py install
    python demo.py


## Use Gnuplot-py for Python 2 ##
    wget http://downloads.sourceforge.net/project/gnuplot-py/Gnuplot-py/1.8/gnuplot-py-1.8.tar.gz
    tar -xzvf gnuplot-py-1.8.tar.gz
    cd gnuplot-py-1.8
    python setup.py install

