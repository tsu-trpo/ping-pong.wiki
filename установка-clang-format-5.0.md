добавляем 
```
#clang-5.0
deb http://apt.llvm.org/xenial/ llvm-toolchain-xenial-5.0 main
```

в `/etc/apt/sources.list`

```
 sudo apt update 
 sudo apt-get install clang-format-5.0
```

если у вас не ubuntu-16.04, смотрите `http://apt.llvm.org/`