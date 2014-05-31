## Default usage
Let's say, you have a normal layout and you want to display the square-progressbar right away. You can use the following code to add it to your layout.

    <net.yscs.android.square_progressbar.SquareProgressBar
        android:id="@+id/sprogressbar"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_alignParentTop="true"
        android:layout_centerHorizontal="true"
        android:paddingTop="20dp" >
    </net.yscs.android.square_progressbar.SquareProgressBar>

After this is done, you then need to set some settings to the object. So first cast it from your view:

`SquareProgressBar squareProgressBar = (SquareProgressBar) rootView.findViewById(R.id.sprogressbar);`

Then copy an image around which you want to display the progressbar into your drawable folder. Keep in mind that it shouldn't be too big.

	squareProgressBar.setImage(R.drawable.example);
	squareProgressBar.setProgress(50.0);
	squareProgressBar.setWidth(10); 

When you launch your app now, then it should look similar to this:

![default example](https://k6vhhw.bn1.livefilestore.com/y2m2Rm20XGbwJo6zWclA7Th1ZoS2Df2Qhx1Twrn58I3XNAeL41vH0ZNQFs4r4I3BJ4Ort3Kv5ucOOISc06s8F7Mrmj1YyfS_DHIx9Uz_XCEbeRr-8fWZ94MOhiWm8twyIiR/wiki_example.png?psid=1)