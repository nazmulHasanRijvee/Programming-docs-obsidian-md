No! You do NOT need to keep **pgAdmin** open for PostgreSQL to work.

These are two separate things:

- PostgreSQL Server: The actual database engine. It runs as a Windows background service.
    
- **pgAdmin** 4: Just a GUI client that lets you manage and interact with the database.
    

Think of **pgAdmin** as a control panel, not the database itself.

### What happens when you close pgAdmin?

|Action|PostgreSQL Server|
|---|---|
|Close pgAdmin|Still running|
|Close IntelliJ IDEA|Still running|
|Restart your laptop|Starts automatically if configured to do so|
|Stop PostgreSQL Windows service|Stops|

### How to check whether PostgreSQL is running

Open PowerShell:

```
Get-Service *postgres*
```

You should see something like:

```
Status    Name
------    ----
Running   postgresql-x64-18
```

You can also start or stop it manually:

```
# Set the startup type to Manual first
Set-Service -Name postgresql-x64-18 -StartupType Manual

# Start
Start-Service postgresql-x64-18

# Stop
Stop-Service postgresql-x64-18
```

### My recommendation

Keep PostgreSQL configured to start automatically with Windows.

You can check this through:

1. Press `Win + R`.
    
2. Type `services.msc`.
    
3. Find `postgresql-x64-18`.
    
4. Open Properties.
    
5. Set Startup type to Automatic.
    

That's it. You can close pgAdmin, close IntelliJ, and your PostgreSQL server will continue running in the background.