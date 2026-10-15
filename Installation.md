Installing the program has 2 steps: installation and setup:

## Installing The Program

To download the new version head over to [Releases](https://github.com/egkrypt/ArcForge/releases).
After that, extract the zip file into the folder you want at the location you want by clicking this button.

<img width="747" height="199" alt="step1" src="https://github.com/user-attachments/assets/c205d817-af26-4ac5-a055-d28d55e41104" />

Then, go inside the folder by double clicking it.

## Setting Up

To setup the program and get python, python libraries, and everything else ready.
You can either open the Setup ArcForge.ps1 or run this command in powershell

`param([switch]$Recognition,[switch]$Cuda,[switch]$Inferno,[switch]$BuildFrontend)
$ErrorActionPreference = 'Stop'
$arcRoot = $PSScriptRoot
. (Join-Path $arcRoot 'tools\python_runtime.ps1')
$arcPython = Get-ArcForgePython -Root $arcRoot
$arcVenv = Join-Path $arcRoot '.venv'
if (-not (Test-Path -LiteralPath (Join-Path $arcVenv 'Scripts\python.exe'))) {
    & $arcPython -m venv $arcVenv
    if ($LASTEXITCODE -ne 0) { throw 'Could not create the app-local Python environment.' }
}
$arcPython = Join-Path $arcVenv 'Scripts\python.exe'
& $arcPython -m pip install -r (Join-Path $arcRoot 'requirements-server.txt')
if ($LASTEXITCODE -ne 0) { throw 'Server dependency installation failed.' }
if ($Inferno) {
    & $arcPython -m pip install -r (Join-Path $arcRoot 'requirements-inferno.txt')
    if ($LASTEXITCODE -ne 0) { throw 'InfernoSaber TensorFlow dependency installation failed.' }
}
if ($Recognition -or $Cuda) {
    & $arcPython -m pip install -r (Join-Path $arcRoot 'requirements-recognition.txt')
    if ($LASTEXITCODE -ne 0) { throw 'Recognition dependency installation failed.' }
    if ($Cuda) {
        & $arcPython -m pip install -r (Join-Path $arcRoot 'requirements-gpu.txt')
        if ($LASTEXITCODE -ne 0) { throw 'CUDA dependency installation failed; CPU mode remains available.' }
    }
}
if ($BuildFrontend) {
    Push-Location (Join-Path $arcRoot 'frontend')
    try {
        & npm.cmd ci
        if ($LASTEXITCODE -ne 0) { throw 'Frontend dependency installation failed.' }
        & npm.cmd run build
        if ($LASTEXITCODE -ne 0) { throw 'Frontend build failed.' }
    } finally { Pop-Location }
}
Write-Host 'ArcForge is ready. Launch ArcForge.cmd opens the local app. Install optional recognition weights inside ArcAudio when needed.'
`


then to run it in commands also

`@echo off
powershell.exe -NoProfile -ExecutionPolicy Bypass -File "%~dp0Launch ArcForge.ps1"
if errorlevel 1 pause
`


the ArcForge.ps1 file is
`$ErrorActionPreference = 'Stop'
$arcRoot = $PSScriptRoot
$arcUrl = 'http://127.0.0.1:8769'
. (Join-Path $arcRoot 'tools\python_runtime.ps1')
$arcPython = Get-ArcForgePython -Root $arcRoot
$arcReady = $false
try {
    $arcStatus = Invoke-RestMethod "$arcUrl/api/status" -TimeoutSec 2
    if ($arcStatus.name -ne 'ArcForge') { throw 'Port 8769 belongs to another application.' }
    $arcReady = $true
} catch {
    if ($_.Exception.Message -like '*belongs to another*') { throw }
}
if (-not $arcReady) {
    $arcProcess = Start-Process -FilePath $arcPython -ArgumentList '-X','utf8','server.py' -WorkingDirectory $arcRoot -WindowStyle Hidden -RedirectStandardOutput (Join-Path $arcRoot 'server.out.log') -RedirectStandardError (Join-Path $arcRoot 'server.err.log') -PassThru
    $arcProcess.Id | Set-Content -LiteralPath (Join-Path $arcRoot 'server.pid')
    for ($arcAttempt = 0; $arcAttempt -lt 50; $arcAttempt++) {
        Start-Sleep -Milliseconds 200
        try {
            $arcStatus = Invoke-RestMethod "$arcUrl/api/status" -TimeoutSec 2
            if ($arcStatus.name -eq 'ArcForge') { $arcReady = $true; break }
        } catch { }
    }
    if (-not $arcReady) { throw "ArcForge did not start. See server.err.log in $arcRoot." }
}
Start-Process $arcUrl
`

It will launch the python and html apps then open them in a new web page.

If you don't want to run commands you can just click these 2 files, and it would do the same thing install dependencies then launch it and open it in web.

<img width="614" height="719" alt="image_2026-10-15_191214111" src="https://github.com/user-attachments/assets/15591c00-c9f8-4bf8-89fb-361ee19959ce" />


