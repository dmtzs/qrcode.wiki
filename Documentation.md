# Official documentation of the project
This is the official documentation of the project in order to know what you need to do for understand more the project and the technologies used.

## Exe file
For the creation of the exe file execute the next command in windows only:
```
pyinstaller --noconfirm --onefile --windowed --icon "./assets/qrIma.ico" --name "QRCode" --add-data "C:/Users/Diego/Documents/github projects/qrcode/assets;assets/" "./tkqrcode.py"
```