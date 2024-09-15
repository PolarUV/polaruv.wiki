# RPI OS installation
1. Прошить карту памяти образом Raspberry Pi OS (x64) Lite
2. Включить RPi, дождаться запуска и подключиться к ней по SSH
3. Открыть настройки платы `sudo raspi-config` и включить интерфейсы `SPI`, `I2C` и `Serial`
4. Открыть файл настройки сетевого интерфейса `sudo nano /etc/network/interfaces` и настроить статический IP-адрес

       auto eth0
       iface eth0 inet static
            address 192.168.1.25
            gateway 192.168.1.1
            netmask 255.255.255.0