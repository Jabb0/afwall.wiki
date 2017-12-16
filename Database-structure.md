Currently AFWall+ uses the SharedPreferences to store the app block settings.
We want to migrate the database structure to a SQLite database in order to extend the apps functionality in the future.

The database can be divided in two sets:
First: The firewall settings like Apps to block and so on
Second: The App settings of AFWall

The main focus is on the firewall settings:
- App information (name, id)
- Restriction for the app itself (block/allow on: Wlan only, thethering, mobile data etc.)
- Restriction on app level (ip/domain, port, protocol, block/allow)
