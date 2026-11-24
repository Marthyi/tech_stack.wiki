
https://www.cpubenchmark.net/cpu-list/

```
@echo off
setlocal EnableDelayedExpansion
title Informations PC

set "SERIAL=ERREUR"
set "MANUFACTURER=ERREUR"
set "MODEL=ERREUR"
set "RAM=ERREUR"
set "CPU=ERREUR"
set "CORES=ERREUR"
set "THREADS=ERREUR"
set "INFO_FILE=%TEMP%\machine-info.txt"

for /f "delims=" %%A in ('powershell -NoProfile -Command "try { (Get-CimInstance Win32_BIOS -ErrorAction Stop).SerialNumber } catch { exit 1 }" 2^>nul') do set "SERIAL=%%A"
for /f "delims=" %%A in ('powershell -NoProfile -Command "try { (Get-CimInstance Win32_ComputerSystem -ErrorAction Stop).Manufacturer } catch { exit 1 }" 2^>nul') do set "MANUFACTURER=%%A"
for /f "delims=" %%A in ('powershell -NoProfile -Command "try { (Get-CimInstance Win32_ComputerSystem -ErrorAction Stop).Model } catch { exit 1 }" 2^>nul') do set "MODEL=%%A"
for /f "delims=" %%A in ('powershell -NoProfile -Command "try { [math]::Round((Get-CimInstance Win32_ComputerSystem -ErrorAction Stop).TotalPhysicalMemory / 1GB) } catch { exit 1 }" 2^>nul') do set "RAM=%%A"
for /f "delims=" %%A in ('powershell -NoProfile -Command "try { $cpu = Get-CimInstance Win32_Processor -ErrorAction Stop | Select-Object -First 1; $cpu.Name } catch { exit 1 }" 2^>nul') do set "CPU=%%A"
for /f "delims=" %%A in ('powershell -NoProfile -Command "try { $cpu = Get-CimInstance Win32_Processor -ErrorAction Stop | Select-Object -First 1; $cpu.NumberOfCores } catch { exit 1 }" 2^>nul') do set "CORES=%%A"
for /f "delims=" %%A in ('powershell -NoProfile -Command "try { $cpu = Get-CimInstance Win32_Processor -ErrorAction Stop | Select-Object -First 1; $cpu.NumberOfLogicalProcessors } catch { exit 1 }" 2^>nul') do set "THREADS=%%A"

echo ================================
echo     Informations de la machine
echo ================================
echo.
echo Nom du laptop : !COMPUTERNAME!
echo Constructeur : !MANUFACTURER!
echo Modele : !MODEL!
echo Numero de serie : !SERIAL!
echo RAM : !RAM! Go
echo CPU : !CPU!
echo Coeurs : !CORES!
echo Processeurs logiques : !THREADS!
echo.

> "!INFO_FILE!" (
echo Nom du laptop : !COMPUTERNAME!
echo Constructeur : !MANUFACTURER!
echo Modele : !MODEL!
echo Numero de serie : !SERIAL!
echo RAM : !RAM! Go
echo CPU : !CPU!
echo Coeurs : !CORES!
echo Processeurs logiques : !THREADS!
)

clip < "!INFO_FILE!"
del "!INFO_FILE!" 2>nul

echo Informations copiees dans le presse-papiers.
echo.
pause
endlocal
exit /b 0
```