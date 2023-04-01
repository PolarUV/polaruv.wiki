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
    
       sudo pip3 install "conan==1.69.0"

8. Открыть файл настройки сетевого интерфейса `sudo nano /etc/network/interfaces` и настроить статический IP-адрес

       auto eth0
       iface eth0 inet static
            address 192.168.1.25
            natmask 255.255.255.0

9. Установить необходимые библиотеки

       sudo apt install libegl-dev libx11-dev libx11-xcb-dev libfontenc-dev libice-dev libsm-dev libxau-dev libxaw7-dev libxcomposite-dev libxcursor-dev libxdamage-dev libxdmcp-dev libxext-dev libxfixes-dev libxi-dev libxinerama-dev libxkbfile-dev libxmu-dev libxmuu-dev libxpm-dev libxrandr-dev libxrender-dev libxres-dev libxss-dev libxt-dev libxtst-dev libxv-dev libxvmc-dev libxxf86vm-dev xtrans-dev libxcb-render0-dev libxcb-render-util0-dev libxcb-xkb-dev libxcb-icccm4-dev libxcb-image0-dev libxcb-keysyms1-dev libxcb-randr0-dev libxcb-shape0-dev libxcb-sync-dev libxcb-xfixes0-dev libxcb-xinerama0-dev xkb-data libxcb-dri3-dev uuid-dev libxcb-util0-dev libwayland-bin -y

# Настройка драйверов для периферии

1. обновить до последнего ядра
    
       sudo rpi-update

2. Открыть файл конфигурации

       sudo nano /boot/config.txt

3. Добавить строчку для датчика глубины MS5837

       dtoverlay=i2c-sensor,ms5837

4. Добавить строчку для метеодатчика BME280

       dtoverlay=i2c-sensor,bme280,addr=0x77

5. Добавить строчку для датчика ориентации BNO055

       dtoverlay=i2c-sensor,bno055

6. Добавить строчку для АЦП ADS1115

       dtoverlay=ads1115,cha_enable,chb_enable,cha_cfg=0,chb_cfg=3