# Welcome to the LLVM (e)Z80 wiki!

## Download Latest Nightly Build

* Windows Release
  - [ez80-clang.exe](https://jacobly.com/artifact?repo=llvm-project&branch=z80&file=ez80-clang.exe-windows-latestRelease)
  - [ez80-link.exe](https://jacobly.com/artifact?repo=llvm-project&branch=z80&file=ez80-link.exe-windows-latestRelease)
* MacOS Release
  - [ez80-clang](https://jacobly.com/artifact?repo=llvm-project&branch=z80&file=ez80-clang-macos-latestRelease)
  - [ez80-link](https://jacobly.com/artifact?repo=llvm-project&branch=z80&file=ez80-link-macos-latestRelease)
* Linux Release
  - [ez80-clang](https://jacobly.com/artifact?repo=llvm-project&branch=z80&file=ez80-clang-ubuntu-latestRelease)
  - [ez80-link](https://jacobly.com/artifact?repo=llvm-project&branch=z80&file=ez80-link-ubuntu-latestRelease)

## Build From Scratch

    git clone -b z80 --depth 1 https://github.com/jacobly0/llvm-project.git
    mkdir llvm-project/build
    cd llvm-project/build
    cmake ../llvm -DCMAKE_BUILD_TYPE=Release -DLLVM_ENABLE_PROJECTS=clang -DLLVM_TARGETS_TO_BUILD= -DLLVM_EXPERIMENTAL_TARGETS_TO_BUILD=Z80
    cmake --build . --target clang
    ln -s $PWD/bin/clang ~/bin/ez80-clang

## Build For Contributers

    git clone -b z80 https://github.com/jacobly0/llvm-project.git
    mkdir llvm-project/build
    cd llvm-project/build
    cmake ../llvm -GNinja -DCMAKE_BUILD_TYPE=Debug -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++ -DLLVM_ENABLE_PROJECTS=clang -DLLVM_EXPERIMENTAL_TARGETS_TO_BUILD=Z80 -DBUILD_SHARED_LIBS=ON
    cmake --build .
    ln -s $PWD/bin/llc ~/bin/ez80-llc
    ln -s $PWD/bin/opt ~/bin/ez80-opt
    ln -s $PWD/bin/clang ~/bin/ez80-clang

For more info see the upstream LLVM [Getting Started Guide](http://llvm.org/docs/GettingStarted.html) and [CMake Guide](http://llvm.org/docs/CMake.html).