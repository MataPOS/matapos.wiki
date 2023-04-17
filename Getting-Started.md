# Getting Started

---

### Contents

1. Installation
   
   1. Prerequisites
      
      -[SQLlite](https://github.com/sqlite/sqlite)      
      -[Qt5](https://www.qt.io/download)   
      -[pigpio](https://github.com/joan2937/pigpio)  
      -[CMAKE](https://cmake.org/download)

      -[Zbar](https://github.com/mchehab/zbar)

   2. Installing Zbar
       ```bash
        sudo apt-get update
        sudo apt-get install libzbar-dev
       ```

2. Building
To checkout the source and create a build directory
   
   ```bash
   git clone https://github.com/MataPOS/matapos
   mkdir build
   cd build 
   ```
   To build in cmake
   ```bash
   cmake ..
   make
   ```
   To open the application
   ```bash
   ./app/matapos
   ```
3. Initial Setup


