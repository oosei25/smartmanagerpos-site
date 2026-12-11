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
| Retail Server | `Koovera-POS-Server-Setup-0.2.3.exe` | 482,042,003 | `261a7b3ebd92f1c0c233e280c3a3c915b69a2fad9bca0686940734709a8055b7` |
| Restaurant Server | `Koovera-Restaurant-Server-Setup-0.2.3.exe` | 482,042,054 | `9a9d6e5645216aaaef31ee706f726b122f59e92fbf2ae30351487143b18bddec` |
| Shared Client | `Koovera-POS-Client-Setup-0.2.3.exe` | 83,906,732 | `ba3fabd48dfe995d852ffb0be792bba3cdebfe9c3e64a97ac8053c4eeef8e46a` |

## Publishing a version

Attach the final setup files to the version’s GitHub Release and check their byte counts and SHA-256 values. Update this README and the download links on koovera.com after the files are available. Keep the repository name, release tags and past release assets available so existing download links continue to work: a download link contains its release's tag.

## The old website

The former SmartManager POS site (smartmanagerpos.com, retired November 2026) is gone. The GitHub Pages site for this repository now only redirects visitors to [koovera.com](https://koovera.com/). The Koovera website itself is not hosted here.
