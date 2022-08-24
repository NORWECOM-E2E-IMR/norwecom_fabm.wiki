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

mkdir -p ~/build/gotm
cd ~/build/gotm
cmake <GOTMDIR>
make install
```