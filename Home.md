# Welcome to the dal wiki!

## Notices

This library is tested running on the DJI onboard SDK 3.9 version.
Only A3 implementation is done. M100, M210 and M600 implementation are not done.

The Python part has been tested using Anaconda virtual environment with Python 3.7

## Dependencies

* [DJI Onboard SDK](https://github.com/dji-sdk/Onboard-SDK) - The DJI Onboard SDK allows you to connect your own Onboard Computer to a supported DJI vehicle or flight controller using a serial port (TTL UART).

```
   git clone https://github.com/dji-sdk/Onboard-SDK.git
   cd Onboard-SDK
   git checkout 3.9
   mkdir build && cd build
   cmake ..
   make
   sudo make install
```

* [Eigen](http://eigen.tuxfamily.org/index.php?title=Main_Page) - Eigen is a C++ template library for linear algebra: matrices, vectors, numerical solvers, and related algorithms.

* [pidpp](https://github.com/Bardo91/pidpp) - PID++: Cross-platform c++ compatible PID implementation.

```
   git clone https://github.com/Bardo91/pidpp
   cd pidpp
   mkdir build && cd build
   cmake ..
   make
   sudo make install
```

## Documentation

Please visit [here](http://manuoso.github.io/dal/) for documentation.