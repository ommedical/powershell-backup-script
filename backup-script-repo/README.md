# PowerShell Backup Script with Version Control

A simple PowerShell script that creates timestamped backups of files with automatic version incrementing.

## Features

- ✅ Automatic timestamp (YYYYMMDD_HHMMSS format)
- ✅ Auto-incrementing version numbers (01, 02, 03...)
- ✅ Prevents overwriting original file
- ✅ Works with any file type

## Usage

```powershell
# Backup with default file (data_engine.py)
.\backup_with_version.ps1

# Backup specific file
.\backup_with_version.ps1 -file "market_data.db"

# Backup another script
.\backup_with_version.ps1 -file "myscript.ps1"
