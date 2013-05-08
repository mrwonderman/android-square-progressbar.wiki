# General idea
The idea came when I needed a way to display a progressbar in a clever way in my quiz app. There I have a square image and some text below it. But no more space for a progressbar. So the best way would be a progressbar around the image.

## How to use it?
    final SquareProgressBar sProgressBar = (SquareProgressBar) findViewById(R.id.subi1);
    sProgressBar.setImage(R.drawable.house);
    sProgressBar.setProgress(25);
    sProgressBar.setColor(getApplicationContext().getResources().getColor(android.R.color.holo_blue_dark));

## Examples
Some examples:

![rectangular image](https://googledrive.com/host/0BwESwPCuXtw7eExwSFVLQkR2TTg/half.png)

![rectangular image](https://googledrive.com/host/0BwESwPCuXtw7eExwSFVLQkR2TTg/quater.png)

## Square image
So this is what I want to look like when it's finished:

![square image](https://googledrive.com/host/0BwESwPCuXtw7eExwSFVLQkR2TTg/2013-05-05%2011.41.54.png)

## Rectangular image
This should work for rectangular images too:

![rectangular image](https://googledrive.com/host/0BwESwPCuXtw7eExwSFVLQkR2TTg/2013-05-05%2011.42.11.png)

## Customizable
The color of the progressbar can be set easy. See http://developer.android.com/design/style/color.html