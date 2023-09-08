# Installing SQL in a Container & Accessing SQL for Developers

## Prerequisites
- Windows 10+
- Docker Desktop
- `winget`

## Installing Docker via Winget
1. Open admin Command Prompt.
2. Run `winget install --id Docker.DockerDesktop -e`.

## Spinning Up SQL Server
1. Open Terminal.
2. Pull SQL Server: `docker pull mcr.microsoft.com/mssql/server`.
3. Run instance: `docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=<Password>" -p 1433:1433 --name sql_container -d mcr.microsoft.com/mssql/server`.

## Verifying Setup
- List containers: `docker ps`.

## Accessing SQL Server
1. **SSMS:** Use `localhost,1433` & `sa`.
2. **VS Code:** Install 'SQL Server (mssql)' extension.
3. **Command Line:** `sqlcmd -S localhost,1433 -U sa -P <Password>`.
4. **From App:** Connection string: `Server=localhost,1433;Database=master;User Id=sa;Password=<Password>`.

There you go. Quick SQL setup & access for developers, in a nutshell.