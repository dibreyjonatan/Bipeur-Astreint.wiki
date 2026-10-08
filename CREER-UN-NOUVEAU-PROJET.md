## Commandes à utiliser 
- cd esp
- idf.py create-project blink (nom du projet )
 - source ~/esp/esp-idf/export.sh

 - cd blink
 -  idf.py set-target esp32
 - idf.py build
 - code .
 
-  ls /dev/ttyUSB* /dev/ttyACM* 2>/dev/null
- export PORT=/dev/ttyACM0
-  idf.py -p $PORT flash
 
## Pour executer 
- idf.py -p $PORT flash