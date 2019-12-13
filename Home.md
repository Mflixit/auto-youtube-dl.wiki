I want youtube-dl to automaticly download videos to my emby (or plex) server. Like Sonarr for TV and Radarr for Movies, Tuberr will automaticly download videos from youtube.

Why? Why pay money to host content that youtube streams for free? To remove ads and to share youtube videos that I like with people I know, and to wacth my favorite channels new videos without having to leave the emby app.

youtube-dl is command line, and Sonarr and Radarr have GUIs. To achive a gui we use youtube's native website and feautres.

youtube-dl is directed to download videos fromm channels that we are "subscribed", so adding a show to the server is as easy as subscribing to the chanenl on any youtube interface that we are logged into. Indivual videos outside of channels are downloaded by youtube-dl after adding them to a playist from the youtube website gui.

We want youtube-dl to download a channels previous videos (up to a limit) and moniter for new videos. It can run anytime youtube sends a notification, or on a shcdule throught the day.



youtube-dl can do all of the above natively excelpt for a few features. We need to programaticly get a list of subscribed channels from a named user. youtube-dl does not have this feature, so we use wget and bash.

youtube-dl CAN get channel name from a url by outputing json and jq'ing .uploader
youtube-dl CAN get video information without downloading anytime
youtube-dl DOES download into a temp dir before putting the video according to ooutput template
youtube-dl CAN put files it downlaods or creates into whichever ddirectory we want

youtube-dl CANNOT retrieve a list of subscribed channels when given a named user.

