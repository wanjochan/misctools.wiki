# build

with bytecode snapshot support...

```
python build.py --snapshot-exec=ON --snapshot-save=ON --jerry-cmdline-snapshot=ON --clean
ls -al ../build/bin/
../build/bin/jerry-snapshot generate ../tests/hello.js -o hello.bc
../build/bin/jerry --exec-snapshot hello.bc
```

# TODO

* build jerry-silent
* add jerry-plus syntax of SAO/JIT/c/etc.
* support arch.bin output... with .bc
* test with binary/bc modules
* test import/export