# Hydra-405 (Legacy 2021 Project)

![Python](https://img.shields.io/badge/Python-3.9-3776AB?style=flat-square&logo=python&logoColor=white)
![GUI](https://img.shields.io/badge/GUI-PyQt5-41CD52?style=flat-square&logo=qt&logoColor=white)
![Status](https://img.shields.io/badge/Status-Legacy_(2021)-6B7280?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-00FF88?style=flat-square)

> **Legacy Project Note:** Built in January 2021 as an early Python/PyQt5 desktop GUI learning project. Preserved for historical reference; third-party scraper dependencies (`subsceneAPI`, `tpblite`) may no longer be maintained.

A Linux desktop GUI built with **PyQt5** to search media metadata, pair subtitle lookups, and invoke `webtorrent-cli` for torrent downloads.

---

## Project Structure

```text
Hydra-405/
├── hydra-405.py   # Main PyQt5 application and download logic
├── UI.ui          # Qt Designer interface layout
├── terminal.py    # Disk usage / directory size helper
├── movies         # Metadata scratch file
└── qouts          # Quote list displayed in UI
```

---

## Historical Prerequisites

- Linux (Python 3.9+)
- Python packages: `PyQt5`, `tpblite`, `subsceneAPI`
- Node.js / `npm` with [`webtorrent-cli`](https://github.com/webtorrent/webtorrent-cli)

```bash
python3 hydra-405.py
```

## License

This project is licensed under the [MIT License](LICENSE).
