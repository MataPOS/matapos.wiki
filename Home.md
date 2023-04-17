# Welcome to the MataPOS wiki!

MataPOS is a project started as part of a school project.
The goal being to create a low-cost Point-of-Sale system for use in developing countries.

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

   # Install Dependencies

* Install pigpio
  
  ```bash
  sudo apt-get install libpigpio-dev
  ```

* Install Qt
  
  ```bash
  sudo apt-get install qtdeclarative5-dev-tools
  sudo apt-get install libqwt-qt5-dev
  ```

* Install OpenCV
  
  ```bash
  sudo apt install libopencv-dev
  ```

* Install ZBar on your system which is used to read barcodes/qr codes
  
  ```bash
  sudo apt-get install libzbar-dev libzbar0
  ```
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



