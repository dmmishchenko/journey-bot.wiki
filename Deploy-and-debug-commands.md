basic commands examples:
```
build:
    dotnet build
clean:
    dotnet clean
restore:
    dotnet restore
watch:
    dotnet watch --project src/Main/Main.csproj run
start:
    dotnet run --project src/Main/Main.csproj
```

to debug: 
in .vscode directory set 

`"configurations": [`
        `{`
            `"name": ".NET Core Launch (web)",`
            `"type": "coreclr",`
            `"request": "launch",`
            `"preLaunchTask": "build",`
            `"program": "${workspaceFolder}/bin/Debug/7.0/JourneyBot.Web>",`
            `"args": [],`
            `"cwd": "${workspaceFolder}",`
            `"stopAtEntry": false,`
            `"serverReadyAction": {`
                `"action": "openExternally",`
                `"pattern": "\\bNow listening on:\\s+(https?://\\S+)"`
            `},`
            `"env": {`
                `"ASPNETCORE_ENVIRONMENT": "Development"`
            `},`
            `"sourceFileMap": {`
                `"/Views": "${workspaceFolder}/Views"`
            `}`
        `},`
        `{`
            `"name": ".NET Core Attach",`
            `"type": "coreclr",`
            `"request": "attach"`
        `}`
    `]`

for console and web debug processes

for project operations:
`dotnet new classlib -o <name of folder> -n <name of project>`
then `dotnet sln add <foldername>/<project name with extension>`

add migration: `dotnet ef migrations add <name of migration> -p <name of project> -c <name of context> -s <name of startup project>`
update database: `dotnet ef database update -c <name of context> -s <name of startup project>`
