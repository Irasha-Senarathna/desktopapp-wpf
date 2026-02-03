# DesktopApp-WPF

A simple WPF desktop application (built with .NET 8) for customer, menu and order management including login and signup screens.

## Suggested repository name
- `desktopapp-wpf`

## Description
This solution contains a WPF app with screens for Login, SignUp, CustomerManagement, MenuManagement and OrderManagement. It targets .NET 8 and was developed for Windows.

## Prerequisites
- Windows 10/11
- .NET 8 SDK (install from https://dotnet.microsoft.com)
- Visual Studio 2022/2023 with WPF workload (optional) or use the `dotnet` CLI

## Build and run
From the repository root you can build the solution using the CLI:

1. Build the solution:

```powershell
dotnet build DesktopApp.sln
```

2. Run the app (from solution root):

```powershell
dotnet run --project DesktopApp/DesktopApp.csproj
```

Or open `DesktopApp.sln` in Visual Studio and press F5.

## What I added
- README: this file ([README.md](README.md)).
- .gitignore: Visual Studio / .NET ignores to keep repo clean ([.gitignore](.gitignore)).

## Pushing to a new GitHub repo
Two options are provided below: using the GitHub CLI (`gh`) or manually via Git and GitHub web UI. Replace `<username>` with your GitHub username and `desktopapp-wpf` with your chosen name.

### A) Using GitHub CLI (`gh`)

```powershell
git init
git add .
git commit -m "Initial commit"
gh repo create desktopapp-wpf --public --source=. --remote=origin --push
```

### B) Manual (web UI + git)

1. Locally:

```powershell
git init
git add .
git commit -m "Initial commit"
git branch -M main
```

2. On GitHub: create a new repository named `desktopapp-wpf` (do not initialize with README)

3. Link and push:

```powershell
git remote add origin https://github.com/<username>/desktopapp-wpf.git
git push -u origin main
```

## Notes
- The `bin/` and `obj/` folders and generated files are excluded by the provided `.gitignore`.
- If you want me to also create a GitHub repo for you via the API/`gh`, I can provide exact `gh` commands or a curl example (you'll need credentials).

## License
Add a license file if you plan to open source this project.

