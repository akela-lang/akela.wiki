## Unix
First build LLVM.
```
git clone https://github.com/llvm/llvm-project
cd llvm-project
cmake -S llvm -B build-release -DCMAKE_BUILD_TYPE=Release -DLLVM_ENABLE_ASSERTIONS=ON -G Ninja
ninja -C build-release check-llvm
```

## Windows
First build LLVM.
```
git clone https://github.com/llvm/llvm-project
cd llvm-project
cmake -S llvm -B build-release -G "Visual Studio 17 2022" -DCMAKE_BUILD_TYPE=Release -DLLVM_ENABLE_ASSERTIONS=ON -DLLVM_ENABLE_PROJECTS=clang
```
Build the resulting solution in directory, build-release, with Visual Studio.