CupCake.Server.exe can also be run from a computer that does not support a GUI. The .NET version requirement of CupCake.Server is also lower (v4.0 instead of v4.5). If you want to run CupCake on windows XP or on mono, you can use command line arguments to start CupCake without the need of its GUI.

#Arguments
- **settings:** The location of a settings file (in xml)
- **debug:** Makes CupCake.Server load files from the debug folder.
- **localonly:** Allow connections only from the current machine.
- **standalone:** Do not connect to a client. Do not request login data. Do not close if the Client connection is closed.
- **autoconnect:** Do not request login data and automatically connect. (This still requires a client to be running, is ignored if standalone is set)
- **envpath:** Internal use only.
- **d/dir:** Adds a directory to the loading list.
- **port:** Sets the port CupCake.Server should listen on.
- **pin:** Sets the pin code required to connect. If its empty, no code will be required.
- **e/email:** Sets the email address.
- **p/pass/password:** Sets the password.
- **w/world:** Sets the world ID.
- **db/dbtype:** Sets the database type. None or MySQL or SQLite
- **cs/connectionstring/connectionsstr/connstr:** Set the database connection string.