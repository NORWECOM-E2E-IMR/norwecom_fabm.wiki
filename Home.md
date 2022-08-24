Welcome to the norwecom_fabm wiki!

# Compiling

```bash
mkdir debug
cd debug
cmake -DCMAKE_BUILD_TYPE=Debug ..
```

# Compile GOTM

```bash
git clone https://github.com/gotm-model/code.git gotm
cd gotm
git submodule update --init --recursive
```

Since NORWECOM is not included in the official GOTM-FABM repository, we will have to add it manually. 

```
cd gotm/extern/fabm/src
nano CMakeLists.txt
```
In `CMakeLists` add `imr` to the list of `DEFAULT_INSTITUTES`. Comments out the other institutions with `#` for faster compilation. Save and close file.

Then we will symlink the source code to GOTM-FABM:

```
cd models
ln -s <FABM_DIR>/src/models/imr/ imr
```

We can now compile GOTM with NORWECOM FABM:

```
mkdir -p ~/build/gotm
cd ~/build/gotm
cmake <GOTMDIR>
make install
```