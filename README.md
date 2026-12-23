# Text File Splitter

Windows desktop utility for splitting UTF-8 text files into configurable line-count chunks. Blank lines and lines beginning with `#` (after leading whitespace) are excluded. Results are saved in `hosts_chunks/`.

Built with Python and CustomTkinter.

## Run

```sh
pip install customtkinter Pillow
python main.py
```

## Build (Windows)

```bat
pip install pyinstaller
build.bat
```

The executable is generated at `dist/TextFileSplitter.exe`. Run `clean.bat` to remove generated build files.

## Tests

```sh
python -m unittest test_splitter
```
