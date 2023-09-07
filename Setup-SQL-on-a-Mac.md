Setting up SQL Server on a developer's Mac in a container involves a few steps. Here's a concise guide:

## 1. **Install Docker**

If you haven't already, install Docker on your Mac. You can download it from the official Docker website.

## 2. **Pull SQL Server Docker Image**

Open your terminal and pull the SQL Server Docker image from Microsoft's repository by running:

   ```
   docker pull mcr.microsoft.com/mssql/server
   ```

## 3. **Create a Container**

Create a Docker container for SQL Server with the following command:

   ```
   docker run -e 'ACCEPT_EULA=Y' -e 'SA_PASSWORD=YourPasswordHere' -p 1433:1433 --name sql_server_container -d mcr.microsoft.com/mssql/server
   ```

   Replace 'YourPasswordHere' with a strong password of your choice.

## 4. **Check Container Status**

Ensure your container is running by running:

   ```
   docker ps -a
   ```

   You should see the 'sql_server_container' listed with a status of 'Up.'

## 5. **Connect to SQL Server**

You can connect to a SQL Server tool like Azure Data Studio or any SQL client by specifying the server as `localhost` and the port as `1433`. Use the SA username and the password you set earlier.

That's it! You now have SQL Server running in a container on your Mac. You can start developing and working with SQL Server databases in your development environment.