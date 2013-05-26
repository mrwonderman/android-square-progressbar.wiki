# General idea
The idea came when I needed a way to display a progressbar in a clever way in my quiz app. There I have a square image and some text below it. But no more space for a progressbar. So the best way would be a progressbar around the image.

## How to use it?
    final SquareProgressBar sProgressBar = (SquareProgressBar) findViewById(R.id.subi1);
    sProgressBar.setImage(R.drawable.house);
    sProgressBar.setProgress(25);
    sProgressBar.setColor(getApplicationContext().getResources().getColor(android.R.color.holo_blue_dark));

## Examples
Some examples:

![rectangular image](https://googledrive.com/host/0BwESwPCuXtw7eExwSFVLQkR2TTg/one.png)
![rectangular image](https://googledrive.com/host/0BwESwPCuXtw7eExwSFVLQkR2TTg/two.png)

## Customizable
The color of the progressbar can be set easy. See http://developer.android.com/design/style/color.html

# Roadmap
![roadmap](https://googledrive.com/host/0BwESwPCuXtw7eExwSFVLQkR2TTg/roadmapsquare.png)