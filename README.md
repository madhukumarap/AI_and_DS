# Python Virtual Environment

This project uses a Python virtual environment named `.venv`.

## Create the virtual environment

From the project directory, run:

```powershell
python -m venv .venv
```

## Activate the virtual environment

### PowerShell

```powershell
.\.venv\Scripts\Activate.ps1
```

If PowerShell prevents script execution, run this once:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

Then activate the environment again.

### Command Prompt

```cmd
.venv\Scripts\activate.bat
```

## Verify activation

```powershell
python --version
```

The virtual environment is active when your terminal prompt begins with `(.venv)`.

## Deactivate

```powershell
deactivate
```
