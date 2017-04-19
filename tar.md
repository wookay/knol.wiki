```
~/head$ git clone git@github.com:llvm-mirror/llvm.git

~/head$ mv llvm llvm-5.0.0

~/head$ tar cvJf llvm-5.0.0.src.tar.xz --exclude='**/.git/*' llvm-5.0.0

~/head$ cd julia/deps/srccache/

~/head/julia/deps/srccache$ mv ~/head/llvm-5.0.0.src.tar.xz .

~/head/julia/deps/srccache$ tar xvJf llvm-5.0.0.src.tar.xz
```