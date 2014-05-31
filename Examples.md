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