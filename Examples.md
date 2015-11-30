There are two possible ways to handle data from OGN with this framework.
- Run the ogn.gateway to store all beacons in a database.
  Your own program then connects to this database.
- Implement your own gateway by using ogn.gateway with a custom callback function.
  Each time a beacon is received, this function gets called and you can process the incoming data directly.

## Use a custom callback
This example prints some text each time an Aircraft- or ReceiverBeacon is received.

```
#!/usr/bin/env python3

from ogn.model.receiver_beacon import ReceiverBeacon
from ogn.model.aircraft_beacon import AircraftBeacon
from ogn.gateway.client import ognGateway


def process_beacon(beacon):
    if type(beacon) is AircraftBeacon:
        print('Received aircraft beacon from {}'.format(beacon.name))
    elif type(beacon) is ReceiverBeacon:
        print('Received receiver beacon from {}'.format(beacon.name))


if __name__ == '__main__':
    gateway = ognGateway(aprs_user='N0CALL')
    gateway.connect()

    try:
        gateway.run(callback=process_beacon, autoreconnect=True)
    except KeyboardInterrupt:
        print('\nStop ogn gateway')

    gateway.disconnect()
```

## Use the database
This example connects with the default database from ogn-python and
shows the sum of received messages per receiver in the last hour.
To create the database and receive the beacons,
follow the instructions for
- [installation and setup](https://github.com/glidernet/ogn-python#installation-and-setup) and
- [running the aprs client](https://github.com/glidernet/ogn-python#running-the-aprs-client-and-task-server).

```
from datetime import datetime, timedelta
 
from sqlalchemy import create_engine, func
from sqlalchemy.orm import sessionmaker
 
from ogn.model import AircraftBeacon
 
# prepare db
engine = create_engine('sqlite:///beacons.db')
Session = sessionmaker(bind=engine)
session = Session()
 
def show_last_hour():
    query = session.query(AircraftBeacon.receiver_name, func.count(AircraftBeacon.id)) \
        .filter(AircraftBeacon.timestamp > (datetime.utcnow() - timedelta(hours=1))) \
        .group_by(AircraftBeacon.receiver_name) \
        .order_by(AircraftBeacon.receiver_name)
 
    for [receiver_name, message_count] in query.all():
        print("{0:9s}: {1:5d}".format(receiver_name, message_count))
 
if __name__ == '__main__':
    show_last_hour()
```