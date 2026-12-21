# File Forensics

File forensics means examining a file to learn what it really is and what it may be hiding.

## 1. Identify the file type

A file's extension can be wrong. Its first bytes (the **magic number**) show the real type.

| Command | Description |
|---------|-------------|
| `file suspect_file` | Detect the real file type |
| `xxd suspect_file \| head -2` | View the first bytes in hex |
| `hexedit suspect_file` | Open the file in a hex editor |

## 2. Read metadata

Photos often store the date, camera and location they were taken.

| Command | Description |
|---------|-------------|
| `exiftool image.jpeg` | Show all metadata |
| `exiftool -DateTimeOriginal -GPSPosition seized_photo.jpg` | Show capture time and location |
| `exiftool -c "%.6f" -GPSPosition seized_photo.jpg` | Show coordinates in decimal format |

## 3. Find hidden data

| Command | Description |
|---------|-------------|
| `strings captured_image.jpg` | Print readable text inside the file |
| `binwalk captured_image.jpg` | Detect files embedded inside another file |
| `unzip captured_image.jpg` | Extract a ZIP archive hidden in the file |
| `unzip -P thepassword captured_image.jpg` | Extract using a known password |
