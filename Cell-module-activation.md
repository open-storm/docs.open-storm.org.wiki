The following Python code will initialize a client to read and write from the modem:

```
import serial
from time import sleep

# Computer-specific USB serial port
port = "/dev/tty.usbserial-FTHKS3FQ"

modem_port = serial.Serial()
modem_port.baudrate = 115200
modem_port.port = port
modem_port.timeout = 2 #increase timeout in case of bad reception
modem_port.open()

def modem_write(command):
    modem_port.write(command.encode() + "\r".encode())

def send_at_command(command,timeout=2):
    modem_port.timeout = timeout
    modem_write(command)
    sleep(1)
    response = modem_port.read(3000).decode('ascii').strip()
    print(response)
    return response
```

When cell modules are first powered on, they will likely need to perform hands-free activation and update firmware. When reading output over serial, wait for the following sequence to appear (assuming that Sprint is being used as the carrier):

```
#900        # DM Client ready

#904        # Hands-free activation (HFA) started

#914        # HFA Done - HFA success

#905        # Preferred Roaming List (PRL) Download - Session started

#909        # PRL Done - PRL success

#907        # FUMO - Firmware DM session started or started again until no more updates are available

#916        # FUMO - Firmware done, no firmware update

#900        # DM Client ready
```

Using a Python interactive session, the output should look as follows:

```
In [2]: send_at_command('')

Out[2]: ''

In [3]: send_at_command('')
#900

#904

#914

#905
Out[3]: '#900\r\n\r\n#904\r\n\r\n#914\r\n\r\n#905'

In [4]: send_at_command('')
#909

#907

#916

#900
Out[4]: '#909\r\n\r\n#907\r\n\r\n#916\r\n\x00\r\n#900'
```
