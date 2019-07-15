# Dependencies:

**Install git, cmake, swig and python**

    brew install git cmake g++ swig python3

**Download and install libiio**

[libiio releases - github page]( https://github.com/analogdevicesinc/libiio/releases )


# libm2k

    git clone https://github.com/analogdevicesinc/libm2k.git
    cd libm2k
    mkdir build
    cd build
    cmake -DENABLE_EXCEPTIONS=TRUE ../
    make
    sudo make install