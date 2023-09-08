To create a new console application on a Mac using the .NET SDK, you'll need to have the .NET SDK installed. If it's not installed, you can download it from the [official .NET website](https://dotnet.microsoft.com/download).

Here are the command-line steps:

1. Open the Terminal.

2. Navigate to the directory where you want to create the new console project.
   ```
   cd /path/to/directory
   ```

3. Run the following command to create a new console application:
   ```
   dotnet new console -n YourProjectName
   ```
   Replace `YourProjectName` with the name you want to give to your project.

4. Change into the new project directory that was created:
   ```
   cd YourProjectName
   ```

5. To build the project, use:
   ```
   dotnet build
   ```

6. To run the project, use:
   ```
   dotnet run
   ```

This will generate a "Hello, World!" console application in C#. You can start adding your code to the `Program.cs` file.