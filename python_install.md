### Linux下的Python环境搭建

请用virtual environment

https://www.iram.fr/IRAMFR/GILDAS/doc/html/gildas-python-html/node36.html

======
How to build your own Python version

You can easily build your own Python binaries and libraries by following the steps below:

Retrieve the sources from the official website: http://www.python.org/download/
Unpack, compile and install Python (any version, here with Python 2.7):
cd <compilation-directory>
tar jvzf Python-2.7.tar.bz2
cd Python-2.7
./configure --enable-shared [--prefix=/your/custom/installation/path]
make
make test
make install
The -enable-shared option ensures to build both static and dynamic Python libraries. This option is mandatory for a correct behaviour of the Gildas-Python binding. The -prefix option allows you to install Python in a custom location (instead of /usr/local). This is useful in particular if you do not have administrative priviledges. Finally you should refer to section 3.1.3 if you want to enable the command line history in the Gildas-Python binding.
Make your new Python available. Fill the binary and library location in the corresponding environment variables:
export PATH=/your/custom/installation/path/bin:$PATH
export LD_LIBRARY_PATH=/your/custom/installation/path/lib:$LD_LIBRARY_PATH
You can make your custom Python the permanent default for yourself (i.e. overriding the system Python), or you can make it a transient default to be used only for Gildas compilation. This depends on your needs, see post-compilation instructions in section 3.1.6.
Check your installation:
which python
python -V
python -c "import sqlite3"
sqlite3 Python module is optional, needed only for the extension named Weeds for Class. If import sqlite3 fails, install (or ask your system administrator) sqlite3 headers on your system (system package providing sqlite3.h i.e. sqlite3-devel), and restart from step 2.
Then you are ready to install NumPy (see below).

## 两个重点，非常重要！
1. 在编译之前先yum install 一大堆，参考https://www.digitalocean.com/community/tutorials/how-to-set-up-python-2-7-6-and-3-3-3-on-centos-6-4 和
https://github.com/h2oai/h2o-2/wiki/Installing-python-2.7-on-centos-6.3.-Follow-this-sequence-exactly-for-centos-machine-only
2. ./configure --enable-shared [--prefix=/your/custom/installation/path]
