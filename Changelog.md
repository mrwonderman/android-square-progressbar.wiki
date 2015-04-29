## version 1.5.0
### library (squareprogressbar)
* new structure of the library (everything is still there!)
* now works with gradle
* new package name ch.halcyon.squareprogressbar

### example application (exampleapp)
* now works with gradle
* new package name ch.halcyon.squareprogressbar

## version 1.4.0
### library (android-square-progressbar)
* set the text color of the percent text (_PercentStyle.setTextColor(Color.BLACK)_)
* set a custom text instead of the percent-sign (**%**) (_PercentStyle.setCustomText(".-")_)
* possibility to automatically remove the progressbar when the progress hits 100 (_setClearOnHundred(true)_)
* invert the opacity effect, so it either disappears or appears when the progress increases. To keep the old behaviour just set the second parameter to false. (_setOpacity(true, boolean false)_).
* option to set the scale type on the image #14 (_setImageScaleType(ScaleType.CENTER)_)

### example application (android-square-progressbar-example)
* new image, operahuset in oslo
* layout fixes and enhancements
* choose a custom color with an RGB-Chooser-Dialog
* greyscale is now a choosable style

### others
* added a gradle fork to the readme file: #13 