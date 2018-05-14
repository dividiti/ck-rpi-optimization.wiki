&#91; [[Home|Home]] &#93;

# Installing CK

The minimal installation requires:

* Python 2.7 or 3.3+ (limitation is mainly due to unitests)
* Git command line client.

You can install CK in your local user space simply as following:

```
$ git clone https://github.com/ctuning/ck ck-master
$ export PATH=$PWD/ck-master/bin:$PATH
$ export PYTHONPATH=$PWD/ck-master:$PYTHONPATH

```

or via pip with sudo (in such case you don't need to set up environment variable yourself):

```
$ sudo pip install ck
```

# Obtaining this repository and all dependencies via CK

```
 $ ck pull repo --url=https://github.com/dividiti/ck-rpi-collaborative-optimization
```

# Advanced usage

## Installing LLVM via CK
We didn't manage to install clang 3.9 since default Jessy distribution
has an older libc. However, you can install clang 3.8.1 via CK:
```
 $ ck install package:lib-ncurses-6.0-root
 $ ck install package:compiler-llvm-3.8.1-linux-download
```

See extra troubleshooting notes [here](https://github.com/SamAinsworth/reproduce-cgo2017-paper).

## Installing GCC 6.2.0 (beta)
You can try to recompile GCC from sources for your RPi3 via CK:
```
 $ ck pull repo:ck-dev-compilers
 $ ck install package:compiler-gcc-any-src-linux --env.PARALLEL_BUILDS=1
```
You can select 6.2.0 or any other version when asked by CK.
It is a beta version so glitches are possible - please report them to the authors

There are some alternatives way to install CK (by updated Linux distro). 
See assorted notes: [1](https://solarianprogrammer.com/2016/06/24/raspberry-pi-raspbian-install-gcc-compile-cpp-14-and-cpp-17-programs),
[2](https://solarianprogrammer.com/2016/06/29/raspberry-pi-raspbian-compiling-gcc-6),
[3](https://www.raspberrypi.org/forums/viewtopic.php?f=33&t=146222)

# Troubleshooting

## Frequent hangs and restarts 

During automatic tuning Collective Knowledge Framework will be exploring 
multiple optimization choices from large and non-linear spaces, 
compile and run applications, and exchange statistics with the Collective Knowledge Server
([see this paper](https://www.researchgate.net/publication/279068937_Collective_Mind_Part_II_Towards_Performance-_and_Cost-Aware_Software_Engineering_as_a_Natural_Science) for more details).
If you experience frequnt hangs and restarting during these intense tasks,
you may need an external, high quality power supply.
