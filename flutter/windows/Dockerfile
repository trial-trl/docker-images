# escape=`
# Flutter for Windows desktop builds: Flutter, Visual Studio Build Tools (Desktop development with C++:
# MSVC x64, Windows SDK and CMake), Git and NuGet. No Node: the projects generate their code on Linux and
# send the generated tree to the build (see README.md).
#
# Base: servercore of the Windows Server LTSC that matches the host build for process isolation
# (ltsc2025 = 26100, Windows 11 24H2; ltsc2022 = 20348). On any other host build (Windows 11 23H2, 25H2,
# 26H2...) the container runs with Hyper-V isolation, which accepts a base older than the host.
ARG BASE_IMAGE=mcr.microsoft.com/windows/servercore
ARG BASE_TAG=ltsc2025
FROM ${BASE_IMAGE}:${BASE_TAG}

# 18 = Visual Studio 2026 (Flutter maps it to the "Visual Studio 18 2026" generator; 17 = 2022)
ARG VS_VERSION=18
ARG VS_CHANNEL=stable
ARG WINDOWS_SDK=Microsoft.VisualStudio.Component.Windows11SDK.26100
ARG FLUTTER_VERSION=3.44.9
ARG MINGIT_VERSION=2.56.1
ARG MINGIT_TAG=v2.56.1.windows.1
ARG MINGIT_SHA256=4a92850b6e917da4fd010669b614b55dccf5b0ec333a534cc4be4700dfefdafd
ARG NUGET_VERSION=6.0.0
ARG NUGET_SHA256=04eb6c4fe4213907e2773e1be1bbbd730e9a655a3c9c58387ce8d4a714a5b9e1

USER ContainerAdministrator
SHELL ["cmd", "/S", "/C"]

# Visual Studio Build Tools, only what `flutter build windows` asks for (flutter doctor): the C++ x64
# toolset, the Windows SDK and the C++ CMake tools. No ATL nor MFC: no plugin of the apps needs them.
# 3010 = installed, reboot pending (a container does not need it).
ADD https://aka.ms/vs/${VS_VERSION}/${VS_CHANNEL}/vs_buildtools.exe C:\TEMP\vs_buildtools.exe
RUN (start /w C:\TEMP\vs_buildtools.exe --quiet --wait --norestart --nocache `
        --installPath "%ProgramFiles(x86)%\Microsoft Visual Studio\BuildTools" `
        --add Microsoft.VisualStudio.Workload.VCTools `
        --add Microsoft.VisualStudio.Component.VC.Tools.x86.x64 `
        --add Microsoft.VisualStudio.Component.VC.CMake.Project `
        --add %WINDOWS_SDK% `
        || IF "%ERRORLEVEL%"=="3010" EXIT 0) `
    && del /q C:\TEMP\vs_buildtools.exe

# PowerShell from here; strings in single quotes: the command line of a RUN drops the double quotes
SHELL ["powershell", "-NoLogo", "-NoProfile", "-Command", "$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]

# long paths (the pub cache and the CMake build trees go deep)
RUN Set-ItemProperty -Path HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem -Name LongPathsEnabled -Value 1

# Git (MinGit, the Git for Windows build for tools), checked against the checksum of the release
RUN $url = 'https://github.com/git-for-windows/git/releases/download/' + $env:MINGIT_TAG + '/MinGit-' + $env:MINGIT_VERSION + '-64-bit.zip'; `
    Invoke-WebRequest -UseBasicParsing -Uri $url -OutFile C:\mingit.zip; `
    if ((Get-FileHash -Algorithm SHA256 C:\mingit.zip).Hash -ne $env:MINGIT_SHA256) { throw 'MinGit checksum mismatch' }; `
    Expand-Archive C:\mingit.zip -DestinationPath C:\git; `
    Remove-Item C:\mingit.zip

# NuGet CLI (WinRT plugins, like geolocator_windows, run `nuget install` at configure time)
RUN New-Item -ItemType Directory -Force C:\tools | Out-Null; `
    $url = 'https://dist.nuget.org/win-x86-commandline/v' + $env:NUGET_VERSION + '/nuget.exe'; `
    Invoke-WebRequest -UseBasicParsing -Uri $url -OutFile C:\tools\nuget.exe; `
    if ((Get-FileHash -Algorithm SHA256 C:\tools\nuget.exe).Hash -ne $env:NUGET_SHA256) { throw 'nuget.exe checksum mismatch' }

RUN $path = [Environment]::GetEnvironmentVariable('Path', 'Machine'); `
    [Environment]::SetEnvironmentVariable('Path', 'C:\flutter\bin;C:\git\cmd;C:\tools;' + $path, 'Machine')

# Flutter at the tag of the version
RUN C:\git\cmd\git.exe config --system core.longpaths true; `
    C:\git\cmd\git.exe config --system --add safe.directory '*'; `
    C:\git\cmd\git.exe clone --depth 1 --branch $env:FLUTTER_VERSION https://github.com/flutter/flutter.git C:\flutter; `
    if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }

# the Dart SDK and the Windows desktop artifacts, downloaded once here; `flutter doctor` only reports
RUN flutter config --no-analytics --no-cli-animations --enable-windows-desktop; `
    flutter precache --windows --no-android --no-ios --no-web --no-linux --no-macos --no-fuchsia; `
    if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; `
    dart --disable-analytics; `
    flutter doctor -v; `
    exit 0

ENV FLUTTER_VERSION=${FLUTTER_VERSION}
