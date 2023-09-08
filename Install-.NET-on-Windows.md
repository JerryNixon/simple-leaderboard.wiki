To install .NET SDK on Windows using `winget`, you'll need to open the Command Prompt or PowerShell as an administrator and run the following command:

```
winget install --id Microsoft.dotnet -e
```

This will fetch the latest .NET SDK package and install it. After installation, you can verify it by running:

```
dotnet --version
```

This should display the installed version of the .NET SDK.