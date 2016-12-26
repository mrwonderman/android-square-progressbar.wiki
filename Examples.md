## example nr. 1
![example one](https://mqxipw-bn1306.files.1drv.com/y3mYKNzUtDf_0SN6BMcw5oyHnEfC7qRdcltXP8jdlfXCenmTeO26YaFgLAtMn8dHYfKQ9HMl0nz2_4v575iEVznpewhdYsYdNVr4E1zBOtxLgBb7VuSAr7EpGipVghib4ZbyqX_H-6f0IOZQV2_wGsbNuf0Fufg5KnIZ5EtjB3PQeo?)

	SquareProgressBar squareProgressBar = (SquareProgressBar) rootView.findViewById(R.id.sprogressbar);
	squareProgressBar.setImage(R.drawable.cup);
	squareProgressBar.setProgress(50);
	squareProgressBar.setHoloColor(color.holo_green_dark);
	squareProgressBar.setWidth(5);

## example nr. 2
![example two](https://mkxipw-bn1306.files.1drv.com/y3mnI2HZo549NClqnFuTxCOlg9gwgJRtmMmsX4oXUA9ix3HAqT3p4dHAr4K1F-_hHLuAXkBSvZJnytOkhN3_7wxQBx6S6Gjk2igHLKVYePYA3tR7H7uLSnb9CuhIU3LMMAqjO0gmZbJpF9g1ZPSr-l4GBmo3AWlPQ6dSXYXypgGd1Q?)

	SquareProgressBar squareProgressBar = (SquareProgressBar) rootView.findViewById(R.id.sprogressbar);
	squareProgressBar.setImage(R.drawable.cup);
	squareProgressBar.setProgress(20);
	squareProgressBar.setColor("#E5C100");
	squareProgressBar.drawOutline(true);

## example nr. 3
![example three](https://maxipw-bn1306.files.1drv.com/y3mgPGphholh5dslAvx0FE_gnyKPihJxZzSohAaWIj8Xz4Oab7aGvy-pd5q3oo4N6NN8HzHouUHx2n2AzzmsVMHt4qwQ_gZCza42tcro7uklMjko8W3B7Czxss5yYURxEg2_l7Y4SoutYFaPINQ1hjFpw86ao7EggvG3swSuOWzKtM?)

	SquareProgressBar squareProgressBar = (SquareProgressBar) rootView.findViewById(R.id.sprogressbar);
	squareProgressBar.setImage(R.drawable.cup);
	squareProgressBar.setProgress(75);
	squareProgressBar.setColorRGB(111, 111, 89);
	squareProgressBar.setOpacity(true, true);
	squareProgressBar.showProgress(true);
	PercentStyle percentStyle = new PercentStyle(Align.CENTER, 270, true);
	percentStyle.setTextColor(Color.rgb(111, 111, 89));
	squareProgressBar.setPercentStyle(percentStyle);

## example nr. 4
![example four](https://oau5pq-bn1306.files.1drv.com/y2pFpBsGD4qEIE6QCOSlzdgLbQ9G0JDPi4rLnPDmS-AxzK3VtTPNdjzqQEhGCttMjAC_5ZyrFzfCl2hU3FqNks-blSMwT-f_M2ZKJI4IcLztX-8IJH5lUPHUTVUkWfxHW_EA5k8rPY_nZeSxCGw0pQ0fA/crimbo.png?psid=1)

	SquareProgressBar squareProgressBar = (SquareProgressBar) view.findViewById(R.id.sprogressbar);
        
	Bitmap bmp = Bitmap.createBitmap(250, 250, Bitmap.Config.ARGB_8888);
	Canvas canvas = new Canvas(bmp);
	Paint paint = new Paint();
	paint.setTextSize(60);
	paint.setTextAlign(Paint.Align.CENTER);
	paint.setColor(Color.parseColor("#D11111"));
	canvas.drawText("Crimbo!",125,155, paint);
	squareProgressBar.setImageBitmap(bmp);

	squareProgressBar.setHoloColor(android.R.color.holo_green_light);
	squareProgressBar.setProgress(32);
	squareProgressBar.setWidth(8);
	squareProgressBar.setOpacity(false);
