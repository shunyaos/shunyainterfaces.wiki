Shunya Interfaces uses CMake for compiling the library. 

To compile use these steps.

### Step 1: Clone the project

```sh
# Clone the project, Skip this step if you have cloned the project already.
git clone https://github.com/shunyaos/shunyainterfaces.git
cd shunyainterfaces
```

### Step 2: Configure and Build
```sh
# Create a build directory
mkdir build
cd build 
# Configure 
cmake ../
# Build 
make 
```
### Step 3: Install Shunya Interfaces
```sh 
# Install Shunya Interfaces
sudo make install 
```