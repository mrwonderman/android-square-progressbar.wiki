## example nr. 1
![example one](https://mqxipw.bn1.livefilestore.com/y2mnyFNzBxnNni-bmybwbkofIR3OUN4gGOukklPvDTYVG9eEzoMUuvRtSb3R8LoaIKByZkALER0HSinKx47ecWclB6YGVmBURr4l3bX2bCDP5MWGVALsn9eknXhIpvBNhnM/example_1.png?psid=1)

	SquareProgressBar squareProgressBar = (SquareProgressBar) rootView.findViewById(R.id.sprogressbar);
	squareProgressBar.setImage(R.drawable.cup);
	squareProgressBar.setProgress(50);
	squareProgressBar.setHoloColor(color.holo_green_dark);
	squareProgressBar.setWidth(5);

## example nr. 2
![example two](https://mkxipw.bn1.livefilestore.com/y2mhikVJkEaaMhLsviN-xG_tLaj2HMO9KmvTvIp-fS82eGxTztZH3KRwH--zEmuYgXX_syRCrB38uz2qRui5FGyleI-AVXTHs0WS3WMwYoR_IW8Q4k73nlUhfcPukLO1oVJ/example_2.png?psid=1)

	SquareProgressBar squareProgressBar = (SquareProgressBar) rootView.findViewById(R.id.sprogressbar);
	squareProgressBar.setImage(R.drawable.cup);
	squareProgressBar.setProgress(20);
	squareProgressBar.setColor("#E5C100");
	squareProgressBar.drawOutline(true);

## example nr. 3
![example three](https://maxipw.bn1.livefilestore.com/y2mad-MquUMab3fP1eP2EbjZTzWxDS7anmaUQ-nb5fM0HQuegCjM_srFCKoit8XKO8J2dU_QHxH4yWRv5f6vp6PYdD7Sotmctl28qf9jYuFM-fFcHZUliAw22GpzhnkuQGe/example_3.png?psid=1)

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
