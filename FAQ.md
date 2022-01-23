# Frequently raised issues

## Toolkit crashes with [error] plugin-database
Symptoms: Toolkit crashes when launching start.bat; running `npm start` shows database errors:
```
2022-01-23T11:23:36.044Z [error] plugin-database: {"ok":0,"code":18,"codeName":"AuthenticationFailed","name":"MongoError"}
2022-01-23T11:23:36.188Z [info ] module-svc  : Plugin status changed: plugin=static-league, old=UNAVAILABLE, new=RUNNING
2022-01-23T11:23:36.528Z [info ] module-svc  : Plugin status changed: plugin=valorant-static, old=UNAVAILABLE, new=RUNNING
2022-01-23T11:23:36.531Z [error] plugin-database: Topology is closed, please connect
2022-01-23T11:23:36.531Z [error] plugin-database: Topology is closed, please connect
2022-01-23T11:23:36.535Z [error] plugin-database: Topology is closed, please connect
setting storageRoot to E:\tools\git\league-prod-toolkit\node_modules\leaguejs\StaticDataDefaultRoot
2022-01-23T11:23:41.544Z [warn ] lpte-svc    : Awaiting event timed out. namespace=reply, type=request-2y7t9bokkyr6a382, timeout=5000
2022-01-23T11:23:41.544Z [error] lpte-svc    : Request timed out after 5000ms. Request meta={"channelType":"REQUEST","type":"request","namespace":"database","version":1,"sender":{"name":"rcv-teams","version":"1.0.0","mode":"PLUGIN","path":"E:\\tools\\git\\league-prod-toolkit\\modules\\rcv-teams"},"reply":"request-2y7t9bokkyr6a382"}
2022-01-23T11:23:41.545Z [warn ] plugin-rcv-teams: matches could not be loaded
```
This error occurs when the database is either unavailable or credentials are not configured correctly. Please check if mongoDB is running, and if the correct credentials (default is username "root" and no password) are configured in \modules\config\config.json