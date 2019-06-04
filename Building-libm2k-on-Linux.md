# Dependencies:

**Install git, cmake, swig and python**

    sudo apt-get install git cmake g++ swig python3-dev python3-setuptools

**Build and install libiio**

[libiio Wiki Page - build instructions](https://wiki.analog.com/resources/eval/user-guides/ad-fmcdaq2-ebz/software/linux/applications/libiio#download_libiio)

**Build steps**

    git clone https://gitlab.analog.com/Platformation/libm2k.git
    cd libm2k
    mkdir build
    cd build
    cmake -DENABLE_EXCEPTIONS=TRUE ../
    make
    sudo make install