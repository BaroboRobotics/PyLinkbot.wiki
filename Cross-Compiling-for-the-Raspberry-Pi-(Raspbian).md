First, clone the PyLinkbot repository.

    git clone https://github.com/BaroboRobotics/PyLinkbot.git
    cd PyLinkbot

Next,you will need to pull the "/usr" directory off of a freshly installed/updated Raspbian installation on a working Raspberry Pi. Put the contents into a directory called "local-rpi". 

Create the RPi root path environment variable for later use

    export RPI_ROOT_PATH=$PWD/local-rpi

Next, get the cross-compile tools:

    git clone https://github.com/raspberrypi/tools rpi-tools
    export RPI_TOOLS_ROOT=$PWD/rpi-tools

Get Boost 1.57.0

    wget http://downloads.sourceforge.net/project/boost/boost/1.57.0/boost_1_57_0.tar.bz2
    tar xjf boost_1_57_0.tar.bz2

Set up boost's cross-compile user configuration. 

    echo "using gcc : arm : arm-linux-gnueabihf-g++" > $HOME/user-config.jam
    echo "          : <cflags>-fPIC" >> $HOME/user-config.jam
    echo "            <cflags>-DPy_UNICODE_WIDE" >> $HOME/user-config.jam
    echo "            <cxxflags>-fPIC" >> $HOME/user-config.jam
    echo "            <cxxflags>-DPy_UNICODE_WIDE" >> $HOME/user-config.jam
    echo "          ;" >> $HOME/user-config.jam
    echo "" >> $HOME/user-config.jam
    echo "using python : 3.2" >> $HOME/user-config.jam
    echo "             : $RPI_ROOT_PATH/bin/python" >> $HOME/user-config.jam
    echo "             : $RPI_ROOT_PATH/include/python3.2m" >> $HOME/user-config.jam
    echo "             : $RPI_ROOT_PATH/lib ;" >> $HOME/user-config.jam

Compile Boost for Raspberry Pi

    cd boost_1_57_0
    ./b2 --toolset=gcc-arm --with-log --with-filesystem --with-thread --with-program_options --with-system --with-date_time --with-python 
    cp stage/lib/* $RPI_ROOT_PATH/lib
    export BOOST_ROOT=$PWD
    cd ..

Compile the Linkbot package

    python3 setup.py build
    python3 setup.py bdist_egg -p linux-armv6l
