# Flutter para Windows (desktop)

Imagem `mlsm/flutter:windows-<flutter>-vs<ano do VS>-<base>`, para compilar apps Flutter Windows num
contêiner Windows. A geração de código (build_runner, cliente de API, i18n, ícones) roda no Linux: a imagem
não tem Node, Yarn nem Java.

Tag atual: **`mlsm/flutter:windows-3.44.9-vs2026-ltsc2025`**.

Conteúdo:

- base [`mcr.microsoft.com/windows/servercore:ltsc2025`](https://mcr.microsoft.com/product/windows/servercore/about)
  (build 26100), escolhida por `ARG BASE_TAG` (`ltsc2022` = 20348);
- [Visual Studio Build Tools 2026](https://aka.ms/vs/18/stable/vs_buildtools.exe) (`ARG VS_VERSION=18`) com o
  que o `flutter doctor` pede para Windows: `VCTools`, `VC.Tools.x86.x64` (MSVC x64), `VC.CMake.Project`
  (CMake) e o Windows 11 SDK 26100 (`ARG WINDOWS_SDK`). Sem ATL/MFC: nenhum plugin dos apps usa;
- [MinGit 2.56.1](https://github.com/git-for-windows/git/releases/tag/v2.56.1.windows.1), com SHA-256;
- [NuGet CLI 6.0.0](https://dist.nuget.org/win-x86-commandline/v6.0.0/nuget.exe), com SHA-256 (plugins WinRT,
  como o `geolocator_windows`, rodam `nuget install` no configure);
- Flutter **3.44.9** (`ARG FLUTTER_VERSION`, o do `.fvmrc` do app do PDV) em `C:\flutter`, com os artefatos
  de Windows já baixados (`flutter precache --windows`) e o desktop Windows habilitado.

## Isolação

Contêiner Windows com isolação `process` só roda quando a base tem o **mesmo build** do host. A base
`ltsc2025` (26100) casa com o Windows 11 24H2; no 23H2 (22621/22631), 25H2 (26200) e **26H2** (a máquina
de desenvolvimento) a imagem roda com isolação **`hyperv`** (Windows Pro, Enterprise ou Education, recurso
`Microsoft-Hyper-V`), que aceita base mais antiga que o host. O `setup-windows-docker.ps1` do app do PDV
(`trial-pdv/app`, `scripts/windows/`) escolhe a isolação e deixa o motor com ela como padrão; na hyperv,
dê memória ao build (`--memory 8g`) e disco ao contêiner (`storage-opts size=120GB` no motor), porque o
padrão (20 GB) não cabe as Build Tools.

## Construir e publicar

Não dá para construir a partir do Linux nem do Docker Linux: precisa de um motor de contêineres Windows. No
Dev Container do PDV, depois do setup do motor (contexto `windows`):

```sh
cd flutter/windows
docker --context windows build --isolation hyperv --memory 8g \
    -t mlsm/flutter:windows-3.44.9-vs2026-ltsc2025 .
docker --context windows run --rm --isolation hyperv mlsm/flutter:windows-3.44.9-vs2026-ltsc2025 \
    powershell -Command "flutter --version; git --version; nuget help | Select-Object -First 1"
docker login
docker --context windows push mlsm/flutter:windows-3.44.9-vs2026-ltsc2025
```

A instalação das Build Tools leva de 20 a 40 minutos e a imagem fica com 15 a 20 GB. Antes de publicar,
rode o build do app com ela (`yarn build windows` no PDV). Para a base `ltsc2022`:
`--build-arg BASE_TAG=ltsc2022` e a tag terminando em `-ltsc2022`. Para o Visual Studio 2022:
`--build-arg VS_VERSION=17 --build-arg VS_CHANNEL=release` e `-vs2022` na tag.

A tag antiga (`windows-16node`, Flutter 3.7.1 com Node 16) continua publicada.
