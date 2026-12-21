---
title: Скрипт отчиски пользоватльских данных из аккаунтов лаунчеров
order: 2
---

```
@echo on
setlocal EnableDelayedExpansion

:: Check for administrative privileges
net session >nul 2>&1
if %errorlevel% NEQ 0 (
    echo This script requires administrative privileges. Please run as Administrator.
    pause
    exit /b
)

set "Version=0.4.1"
title Cleanup Utility - %Version%

:: Log file in the root of the system drive (e.g. C:\cleanup.log)
set "LogFile=%systemdrive%\cleanup.log"
if exist "%LogFile%" del /f /q "%LogFile%"

echo Cleanup Utility
echo Deleting user accounts and settings...
call :WriteLog "Cleanup Utility started"
call :WriteLog "Script execution started"

:: --- Stop processes (including Innova.Launcher) ---
for %%P in (chrome EpicGamesLauncher EpicWebHelper EpicOnlineServicesHost EOSOverlayRenderer-Win64-Shipping EADesktop EABackgroundService FACEIT GameCenter discord Battle.net Steam steamwebhelper lgc wgc Innova.Launcher) do (
    taskkill /F /IM "%%P.exe" >nul 2>&1
    if errorlevel 1 (
         echo Error stopping process [%%P].
         call :WriteLog "Error stopping process [%%P]."
    ) else (
         echo Process [%%P] stopped.
         call :WriteLog "Process [%%P] stopped."
    )
)

net stop "Steam Client Service" >nul 2>&1
if errorlevel 1 (
    echo Error stopping service 'Steam Client Service'.
    call :WriteLog "Error stopping service 'Steam Client Service'."
) else (
    echo Service 'Steam Client Service' stopped.
    call :WriteLog "Service 'Steam Client Service' stopped."
)

:: --- Clean Steam credentials ---
set "SteamPath="
for /f "tokens=2,*" %%A in ('reg query "HKLM\SOFTWARE\Wow6432Node\Valve\Steam" /v InstallPath 2^>nul ^| find "REG_SZ"') do set "SteamPath=%%B"
if defined SteamPath (
    if exist "!SteamPath!\config\loginusers.vdf" (
        del /f /q "!SteamPath!\config\loginusers.vdf" >nul 2>&1
        if errorlevel 1 (
            echo Error deleting Steam credentials.
            call :WriteLog "Error deleting Steam credentials."
        ) else (
            echo Steam credentials deleted.
            call :WriteLog "Steam credentials deleted."
        )
    ) else (
        echo Steam credentials not found.
        call :WriteLog "Steam credentials not found."
    )
) else (
    echo Steam not found.
    call :WriteLog "Steam not found."
)

timeout /t 1 /nobreak >nul

:: --- Epic Games cleanup ---
call :EpicCleanup

timeout /t 1 /nobreak >nul

:: --- Delete application credentials (4Game and registry modification included) ---
set "Cred0=%localappdata%\Electronic Arts\EA Desktop\cookie.ini"
set "Cred1=%localappdata%\GameCenter\GameCenter.ini"
set "Cred2=%localappdata%\Steam\*"
set "Cred3=%appdata%\Lesta\GameCenter\user_info.xml"
set "Cred4=%appdata%\Wargaming.net\GameCenter\user_info.xml"
set "Cred5=%appdata%\Battle.net\*.config"
set "Cred6=%localappdata%\Google\Chrome\User Data\*"
set "Cred7=%appdata%\discord\*"
set "Cred8=%appdata%\FACEIT\*"
set "Cred9=REG:HKEY_CURRENT_USER\SOFTWARE\FACEIT\FACEIT Client,token"
set "Cred10=%localappdata%\Innova\4game_cis\CEF\global\Local Storage\leveldb"
set "Cred11=C:\ProgramData\Innova\4game_cis\accounts-live.db"

for /L %%i in (0,1,11) do (
    if %%i EQU 1 (
         echo Processing custom GameCenter cleanup...
         call :WriteLog "Processing custom GameCenter cleanup for Cred1."
         if exist "%localappdata%\GameCenter\GameCenter.ini" (
             pushd "%localappdata%\GameCenter"
             type GameCenter.ini | findstr /i /v "<MyComUserLogin> <MyComUserMagic2> <MyComUserMagic4> <MyComUserUid> <CurrentUserName> <CurrentUserNick>" > temp.txt
             del /f /q GameCenter.ini >nul 2>&1
             rename temp.txt GameCenter.ini >nul 2>&1
             if errorlevel 1 (
                  echo Error processing GameCenter.ini.
                  call :WriteLog "Error processing GameCenter.ini in Cred1."
             ) else (
                  echo Custom GameCenter.ini processed.
                  call :WriteLog "Custom GameCenter.ini processed in Cred1."
             )
             popd
         ) else (
             echo Data not found: GameCenter.ini
             call :WriteLog "Data not found: GameCenter.ini"
         )
    ) else (
         call set "CurrentCred=%%Cred%%i%%"
         if "!CurrentCred:~0,4!"=="REG:" (
             set "regData=!CurrentCred:~4!"
             for /f "tokens=1,2 delims=," %%A in ("!regData!") do (
                 set "regKey=%%A"
                 set "regValue=%%B"
             )
             reg delete "!regKey!" /v !regValue! /f >nul 2>&1
             if !ERRORLEVEL! EQU 0 (
                 echo Registry entry for !regValue! deleted.
                 call :WriteLog "Registry entry for !regValue! deleted."
             ) else (
                 echo Registry entry for !regValue! not found or error occurred.
                 call :WriteLog "Registry entry for !regValue! not found or error occurred."
             )
         ) else if "!CurrentCred:~-2!"=="\*" (
             call :WipeDir "!CurrentCred:~0,-2!"
         ) else if exist "!CurrentCred!\" (
             rmdir /s /q "!CurrentCred!" >nul 2>&1
             if errorlevel 1 (
                 echo Error removing directory "!CurrentCred!".
                 call :WriteLog "Error removing directory '!CurrentCred!'."
             ) else (
                 echo Directory !CurrentCred! deleted.
                 call :WriteLog "Directory !CurrentCred! deleted."
             )
         ) else if exist "!CurrentCred!" (
             del /f /q "!CurrentCred!" >nul 2>&1
             if errorlevel 1 (
                 echo Error deleting file "!CurrentCred!".
                 call :WriteLog "Error deleting file '!CurrentCred!'."
             ) else (
                 echo Data at !CurrentCred! deleted.
                 call :WriteLog "Data at !CurrentCred! deleted."
             )
         ) else (
             echo Data not found: !CurrentCred!
             call :WriteLog "Data not found: !CurrentCred!"
         )
    )
)

timeout /t 1 /nobreak >nul

:: --- Clean system folders ---
set "Sys0=%localappdata%\Temp"
set "Sys1=%localappdata%\CrashDumps"
set "Sys2=%userprofile%\Downloads"
set "Sys3=%userprofile%\Pictures"
set "Sys4=%userprofile%\Videos"
set "Sys5=%userprofile%\Music"

for /L %%i in (0,1,5) do (
    call set "CurrentPath=%%Sys%%i%%"
    if exist "!CurrentPath!" (
        del /f /q "!CurrentPath!\*" >nul 2>&1
        for /d %%D in ("!CurrentPath!\*") do (
            rmdir /s /q "%%D" >nul 2>&1
            if errorlevel 1 (
                echo Error removing subdirectory "%%D" in folder "!CurrentPath!".
                call :WriteLog "Error removing subdirectory '%%D' in folder '!CurrentPath!'."
            )
        )
        echo
```
