Welcome to the How-to-install-ROOT-CERN-in-Ubuntu wiki!

1 ROOT should be downloaded:
##    http://www.linuxdiyf.com/linux/26689.html    ##
>>git clone http://root.cern.ch/git/root.git 
or  you can download .tar.gz manually

2 prepare the install environment:
there are a lot of how-to-install-root and they always give commander-codes in html, most of them don't change line properly, thus only part of code could be executed. The right page is followed:

[https://root.cern.ch/build-prerequisites#ubuntu](https://root.cern.ch/build-prerequisites#ubuntu)

Use `sudo apt-get install _package_ `or use the graphical "Synaptic Package Manager" program.

Required packages:

``sudo apt-get install git dpkg-dev cmake g++ gcc binutils libx11-dev libxpm-dev \``
``libxft-dev libxext-dev``
Optional packages:

``sudo apt-get install gfortran libssl-dev libpcre3-dev \``
``xlibmesa-glu-dev libglew1.5-dev libftgl-dev \``
``libmysqlclient-dev libfftw3-dev libcfitsio-dev \``
``graphviz-dev libavahi-compat-libdnssd-dev \``
``libldap2-dev python-dev libxml2-dev libkrb5-dev \``
``libgsl0-dev libqt4-dev``

