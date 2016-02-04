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





