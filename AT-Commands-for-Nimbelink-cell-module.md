```python
import serial
from time import sleep

# Computer-specific USB serial port
port = "/dev/tty.usbserial-AI04J7F1"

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

# If cgdcont not set:
# send_at_command('AT+CGDCONT=3,"IPV4V6","VZWINTERNET"')

username = "REDACTED"
password = "REDACTED"
database = "REDACTED"

# Check registration
creg = send_at_command('AT+CEREG?')

sleep(1)

# Activate PDP context
sica = send_at_command('AT^SICA=1,3')

# Set socket params
sissstate = send_at_command('AT^SISS=0,"srvType","Socket"')
sissstate = send_at_command('AT^SISS=0,"conId",3')
sissstate = \
send_at_command('AT^SISS=0,"address","socktcp://data.open-storm.org:8086"')

sleep(1)

# Open socket
open_socket = send_at_command('AT^SISO=0')

write_string =  (   "GET "
                    "/query?db={0}&u={1}&p={2}"
                    "&pretty=true&q=SELECT%20last%28value%29%20from%20sleeptimer"
                    "%20where%20node_id='GGB006' "
                    "HTTP/1.1\r\nHost: data.open-storm.org:8086\r\nConnection: "
                    "Close\r\n\r\n".format(database, username, password))

sleep(1)

# Write request to socket
write_socket = send_at_command('AT^SISW=0,{0}'.format(len(write_string)))

sleep(4)

write_message = send_at_command(write_string)

sleep(4)

# Read response
read_socket = send_at_command('AT^SISR=0,1000')

sleep(1)

# Close socket
close_socket = send_at_command('AT^SISC=0')

sleep(1)

# Shutdown modem
poweroff = send_at_command('AT^SMSO')
```

```
## -- End pasted text --

AT+CEREG?
+CEREG: 0,1

OK
AT^SICA=1,3
OK
AT^SISS=0,"srvType","Socket"
OK
AT^SISS=0,"conId",3
OK
AT^SISS=0,"address","socktcp://data.open-storm.org:8086"
OK
AT^SISO=0
OK

^SISW: 0,1
AT^SISW=0,214
^SISW: 0,214,0
GET /query?db=REDACTED&u=REDACTED&p=REDACTED&pretty=true&q=SELECT%20last%28value%29%20from%20sleeptimer%20where%20node_id='GGB006' HTTP/1.1
Host: data.open-storm.org:8086
Connection: Close


OK

^SISW: 0,1

^SISR: 0,1
AT^SISR=0,1000
^SISR: 0,707
HTTP/1.1 200 OK
Connection: close
Content-Type: application/json
Request-Id: 33c139f2-33a1-11e8-b617-000000000000
X-Influxdb-Version: 1.0.0
Date: Thu, 29 Mar 2018 22:33:28 GMT
Transfer-Encoding: chunked

1e3
{
    "results": [
        {
            "series": [
                {
                    "name": "sleeptimer",
                    "columns": [
                        "time",
                        "last"
                    ],
                    "values": [
                        [
                            "2017-08-31T00:49:34.523496294Z",
                            2300
                        ]
                    ]
                }
            ]
        }
    ]
}

0


OK

^SIS: 0,0,48,"Remote peer has closed the connection"

^SISR: 0,2
AT^SISC=0
OK
AT^SMSO
^SMSO: MS OFF

OK

^SHUTDOWN
```