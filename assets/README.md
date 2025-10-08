Place media files used by the site in this folder.

To use the waste management background image for the site, move or copy:

  waste_management.jpg

from the project root (waste-segregation/) into this `assets/` folder. After placing the image here, the background CSS will use `assets/waste_management.jpg` automatically.

On Windows PowerShell you can run in the project folder:

  Move-Item .\waste_management.jpg .\assets\

Or copy instead of move:

  Copy-Item .\waste_management.jpg .\assets\
