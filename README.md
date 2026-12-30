# AeroServer for Windows

[Download the latest Windows x64 installer](https://github.com/ErIMRANALAM/AeroServer-Releases/releases/latest)

Open the latest release, expand **Assets** and download the file ending in `x64-setup.exe`. Run setup under your Windows user account. For a first installation, compare the SHA-256 hash against the release checksum.

```powershell
Get-FileHash .\AeroServer_*_x64-setup.exe -Algorithm SHA256
```

## Local development

Choose Nginx or Apache in Settings. Both require ports 80 and 443. Stop any conflicting web server before starting the stack. Under Sites, choose a project, assign PHP and approve the Windows prompt to map its local domain. Enable HTTPS only if you want to trust the local mkcert authority.

## Updates

Starting with 0.1.3, AeroServer checks this repository when it opens. Use **Settings → Software updates** to check again and install a newer release. Save your work first. The app verifies the installer signature before stopping managed services. Earlier versions need a manual upgrade.

The checksum, signature and `latest.json` are for verification and the updater. The installer does not have a Windows Authenticode publisher signature. This repository contains release assets only. GitHub's automatic source archives contain this repository's documentation.

## Bundled components

See the licenses and notices in the installed runtimes directory. Upstream projects include [Nginx](https://nginx.org/), [Apache HTTP Server](https://httpd.apache.org/), [PHP](https://www.php.net/), [MySQL](https://github.com/mysql/mysql-server/tree/mysql-8.4.7), [MariaDB](https://github.com/MariaDB/server/tree/mariadb-11.4.9), [Apache Tomcat](https://tomcat.apache.org/), [Eclipse Temurin](https://adoptium.net/), [mkcert](https://github.com/FiloSottile/mkcert) and [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/).
