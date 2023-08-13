# RPI OS installation
1. Прошить карту памяти образом Raspberry Pi OS (x64) Lite
2. Включить RPi, дождаться запуска и подключиться к ней по SSH
3. Открыть настройки платы `sudo raspi-config` и включить интерфейсы `SPI`, `I2C` и `Serial`
4. Открыть файл источников пакетного менеджера `sudo nano /etc/apt/sources.list` и добавить строчку

       deb http://deb.debian.org/debian bullseye-backports main contrib non-free

5. Обновить пакеты

       sudo apt update && sudo apt -t bullseye-backports upgrade -y

6. Установить необходимые пакеты
   
       sudo apt -t bullseye-backports install make cmake gcc g++ rsync gdb python3 python3-pip build-essential git screenfetch htop -y

7. Установить Conan
    
       sudo pip3 install "conan==1.59"

8. Открыть файл настройки сетевого интерфейса `sudo nano /etc/network/interfaces` и настроить статический IP-адрес

       auto eth0
       iface eth0 inet static
            address 192.168.1.25
            natmask 255.255.255.0

# Настройка драйверов для периферии

1. Открыть файл конфигурации

       sudo nano /boot/config.txt

2. Добавить строчку для датчика глубины MS5837

       dtoverlay=i2c-sensor,ms5837

3. Добавить строчку для метеодатчика BME280

       dtoverlay=i2c-sensor,bme280,addr=0x77

4. Добавить строчку для датчика ориентации BNO055

       dtoverlay=i2c-sensor,bno055

5. Добавить строчку для АЦП ADS1115

       dtoverlay=ads1115,cha_enable,chb_enable,cha_cfg=0,chb_cfg=3