# Build and run hhvm on ubuntu-16.04_ppc64le
1. System: ubuntu-16.04.2 LTS (Xenial Xerus)
2. Follow instructions here: <https://github.com/PPC64/hhvm/wiki/Install-on-Ubuntu-system-16.04#build-from-source>. Some notes:
   * Although we can install `ocaml` packages using `sudo apt-get install ocaml` on ubuntu-16.04, this pre-built `ocaml` package will cause hhvm build error. We still need to build `ocaml` from source
   * When building `ocaml` from source, we need to use version `4.03`. Otherwise hhvm build will fail.
     ```
     git branch -b 4.05 origin/4.03
     ```
   * By default hhvm install path will be `/usr/local/bin/`. To change another path:
     ```
     cmake -DCMAKE_INSTALL_PREFIX=<My Install Path> 
     ```
