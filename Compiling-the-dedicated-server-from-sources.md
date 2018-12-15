#### Basic prerequirements:
- **Ubuntu** - `sudo apt-get install git cmake pkg-config`
- **macOS** - `brew install cmake`

## Compiling the launcher
#### Prerequirements
- **Ubuntu** - you'll need to `sudo dpkg --add-architecture i386`, then install the required packages: `sudo apt-get install g++-multilib `

#### Build instructions
```
git clone --recursive https://github.com/minecraft-linux/mcpelauncher-manifest.git mcpelauncher && cd mcpelauncher
mkdir -p build && cd build
cmake -DBUILD_CLIENT=OFF ..
make -j12
```

You can update the sources using `git pull && git submodule update`