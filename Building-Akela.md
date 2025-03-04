## LLVM Unix

```
git clone https://github.com/llvm/llvm-project
cd llvm-project
cmake -S llvm -B build-release -DCMAKE_BUILD_TYPE=Release -DLLVM_ENABLE_ASSERTIONS=ON -G Ninja
ninja -C build-release check-llvm
```