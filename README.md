# Koovera POS downloads

Download Koovera Retail, Koovera Restaurant and the shared Windows Client from the [latest GitHub Release](https://github.com/oosei25/smartmanagerpos-site/releases/latest). For product details and setup help, visit [koovera.com](https://koovera.com/).

## Windows installers · 0.2.3

Koovera 0.2.3 for Windows x64 includes separate Servers for Retail and Restaurant and a shared Client for extra tills.

- **One computer:** Install the Server for your edition on the main shop computer. That installer includes the POS app.
- **Extra tills:** Install the shared Client on each additional Windows computer and connect it to the Server over the shop’s trusted local network.
- **Upgrading:** Run the matching Server installer over your existing installation first. Once the Server is running, update every extra till. A 0.2.3 Server requires Client 0.2.3 or newer.

Choose the matching EXE under **Assets** on the release page. The SHA-256 values below let you verify your download.

| Installer | File | Bytes | SHA-256 |
| --- | --- | ---: | --- |
| Retail Server | `Koovera-POS-Server-Setup-0.2.3.exe` | 481,619,056 | `f90e4be38d136afa64cd4ace6796f072a5572f0a922bc8c148c340dcdd6d5a62` |
| Restaurant Server | `Koovera-Restaurant-Server-Setup-0.2.3.exe` | 481,619,059 | `540276f6ed5f06c5f1ba5f89667f3f1b06ac3f508b41cb9fb89572c56b881983` |
| Shared Client | `Koovera-POS-Client-Setup-0.2.3.exe` | 83,917,249 | `57d0c1d3df8daec1cace653450ed6e532d70ecabd14d961bf0d27babb5d442f9` |

## Publishing a version

Attach the final setup files to the version’s GitHub Release and check their byte counts and SHA-256 values. Update this README and the download links on koovera.com after the files are available. Keep the repository name and past release assets available so existing download links continue to work.

## The old website

The former SmartManager POS site (smartmanagerpos.com, retired November 2026) is gone. The GitHub Pages site for this repository now only redirects visitors to [koovera.com](https://koovera.com/). The Koovera website itself is not hosted here.
