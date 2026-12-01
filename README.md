# Library Database App

## Install

On Windows, install the Python packages:

```powershell
py -m pip install -r requirements.txt
```

SQLite is the default backend and uses `library.db` beside `app.py`:

```powershell
py app.py
```

## Use Microsoft SQL Server

Install Microsoft ODBC Driver 18 for SQL Server. The app creates the configured
database (`Sql_server` by default) and its `dbo.books` and
`dbo.app_settings` tables when they do not exist. The Windows account running
the app needs permission to create databases and tables, and to read/update/
delete records.

In PowerShell, configure the connection and start the app:

```powershell
$env:LIBRARY_DB_BACKEND = "sqlserver"
$env:LIBRARY_SQLSERVER_SERVER = "localhost"
$env:LIBRARY_SQLSERVER_DATABASE = "Sql_server"
py app.py
```

The app uses Windows integrated authentication. Override
`LIBRARY_SQLSERVER_DRIVER` if a different installed ODBC driver is required.
`LIBRARY_SQLSERVER_TRUST_CERTIFICATE` defaults to `no`; only set it to `yes`
for a trusted local development server with a self-signed certificate.
An existing `dbo.books` table with a different schema is not migrated; use a
new database name or remove that table before starting the app.

To return to SQLite, clear or change `LIBRARY_DB_BACKEND`:

```powershell
$env:LIBRARY_DB_BACKEND = "sqlite"
py app.py
```
