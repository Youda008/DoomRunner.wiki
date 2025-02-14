This pages describes which one of the released binary executables should you choose and why.

### TL,DR
If you're on Windows 10 or newer **AND** you have a 64-bit CPU architecture → take **recent**.\
If you're on Windows 8 or older **OR** you have a 32-bit CPU architecture → take **legacy**.\
That means if you're on 64-bit Windows 7, you have to use the 32-bit version, the 64-bit one will probably not work, but you can try it.


## Long answer

The software world is moving forward, and so must Doom Runner.

### 32-bit vs 64-bit

Over 20 years has passed already, since the first 64-bit CPU was released to the wide public (2003). Shortly after that, all operating systems implemented support for them, and nowdays you can hardly find an application that doesn't have a 64-bit version.
Windows 11 (released 2021) no longer has a version for 32-bit CPUs, Ubuntu dropped support of 32-bit CPUs in 2019, and the [Msys2](https://www.msys2.org/) environment (which i use for building Doom Runner on Windows) removed its 32-bit version in November 2024.

Despite that there is still a considerable portion of people (~6% according to my download statistics) who still use 32-bit OS and refuse to upgrade.
I am still able to produce 32-bit executables using a historical (unmaintained and out of date) version of Msys2 and Qt5 package, and that version works on both 32-bit and 64-bit Windows. But eventually even this will have to go.

So, prefer 64-bit Doom Runner whenever possible, and use 32-bit Doom Runner only for 32-bit Windows. But please, please, i urge you, upgrade to a 64-bit CPU and OS. There are many options, even if you cannot afford a brand new computer.

### MSVCRT vs UCRT

When a C or C++ application is made, it requires so called "runtime", which is essentially a set of libraries (files with .dll extension) that provide some basic common functionality for those applications.

There are two variants of the C standard library on Microsoft Windows.

1. **Microsoft Visual C++ Runtime** (MSVCRT) is available by default on all Windows versions, but due to backwards compatibility issues is stuck in the past and is missing some features.
1. **Universal C Runtime** (UCRT) is a newer version used by Microsoft Visual Studio by default. It is included as part of the Windows 10 or later, and automatically updated using Windows Update. For older Windows versions, it has to be provided with the application or manually installed into the system.

### Qt 5 vs Qt 6

To be written.

### Legacy vs Recent (all the above together)

To be written.
