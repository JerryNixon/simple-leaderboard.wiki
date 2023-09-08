On Windows, the steps for creating a new console application using the .NET SDK are largely similar to those on a Mac. Here they are:

1. Open the Command Prompt (CMD).

2. Navigate to the directory where you want to create the new console project.
   ```
   cd \path\to\directory
   ```

3. Create a new console application with the following command:
   ```
   dotnet new console -n YourProjectName
   ```
   Replace `YourProjectName` with your desired project name.

4. Change into the newly created project directory:
   ```
   cd YourProjectName
   ```

5. Build the project with:
   ```
   dotnet build
   ```

6. Run the project with:
   ```
   dotnet run
   ```

This will also generate a basic "Hello, World!" application. You can proceed to edit the `Program.cs` file to add your code.