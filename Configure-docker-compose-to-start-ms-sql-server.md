To start MsSql in docker create .yml file like this:
``` version: '3.5'

services:

  MsSqlServer:
    image: mcr.microsoft.com/mssql/server
    container_name: MsSqlServer
    hostname: MsSqlServer
    networks:
      - fishing_store

networks:
  NETWORK_NAME:
    name: NETWORK_NAME_NETWORK

```
As the next step configure overrides for your environment. For exampe, local overrides would seemed next:
```version: '3.5'

services:

  MsSqlServer:
    environment:
      - SA_PASSWORD=YOUR_PASSWORD
      - ACCEPT_EULA=Y
    volumes:
      - type: bind
        source: (path to your source: )C:\sql\data\system
        target: /var/opt/mssql/data
      - type: bind
        source: C:\sql\data\user
        target: /var/opt/sqlserver
    ports:
      (list of used ports)
      - "11111:11111"
```