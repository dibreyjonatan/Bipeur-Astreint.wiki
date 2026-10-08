Le but ici est de récaputiler les étapes d'installation 

L'ensemble des étapes est bien résumé sur ce Tuto 
  lien : https://esp32tutorials.com/install-esp32-esp-idf-linux-ubuntu/

L'ensemble des commandes que j'ai eu à utiliser : 
### Installation 

* sudo apt update 
* sudo apt install python3.10-venv
* sudo apt-get install git wget flex bison gperf python3  cmake ninja-build ccache libffi-dev libssl-dev dfu-util libusb-1.0-0
* sudo usermod -a -G dialout $USER
* mkdir -p ~/esp\ncd ~/esp\ngit clone --recursive https://github.com/espressif/esp-idf.git
* cd esp-idf
*  ./install.sh esp32
*  . ./export.sh 
## Test avec un exemple 
* cd examples
*    ls -al
*    cd get-started
*    ls
*    pwd
*    export IDF_PATH=/home/jonatan/esp/esp-idf
*    echo $IDF_PATH
*    cd ~/esp
*    ls
*    cp -r $IDF_PATH/examples/get-started/hello_world .
*   ls
*  cd hello_world
*   idf.py build 

### Pour flasher la carte 
* idf.py -p /dev/ttyACM0 flash

*  ls /dev/ttyUSB* /dev/ttyACM* 2>/dev/null
- pour connaitre sur qu'elle port mon USB est branché 

### Pour avoir un serial Monitor ouvert
 * idf.py -p /dev/ttyACM0 monitor
