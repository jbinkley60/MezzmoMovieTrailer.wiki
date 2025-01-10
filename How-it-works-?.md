## Mezzmo Movie Trailers Channel 2  Overview

Updated November 12, 2023

[Mezzmo](http://www.conceiva.com/products/mezzmo/default.asp) is a powerful and flexible Windows based media server that lets you stream all your media to your devices and web browsers inside your home and [outside your](http://www.mezzmo.com/wiki/doku.php?id=streaming_outside_your_home) home. Install Mezzmo onto your PC or laptop and start streaming all your files in minutes! The Mezzmo Trailer Checker is a tool designed to work with Mezzmo and the [Mezzmo Kodi addon](https://github.com/Conceiva/MezzmoKodiPlugin/wiki) to enrich your viewing experience and make it much easier to manage local movie trailers.  

![movie_trailer_channel](https://github.com/Conceiva/MovieTrailer/assets/63779136/7f819179-cd4e-4608-9b69-04e3cc875dc1)


The Mezzmo Movie Trailers Channel has two components, a client and a server application.  The client runs on a Windows PC with Python 3.x loaded and a drive mapping to the Mezzmo server where the downloaded trailer files are stored, along with the database.  The Mezzmo Movie Trailers Channel software runs as a standard [Mezzmo plugin channel](http://www.mezzmo.com/wiki/doku.php?id=adding_channels) on your Mezzmo server.  The client software gets trailer listings from the [TMDB website](https://www.themoviedb.org/?language=en-US), downloads the new trailers, updates the database and will format the trailers into the proper format in the config file.  

The server software runs under Mezzmo, reads from the database in real time and leverages Mezzmo to provide the trailer information to any Mezzmo client.  Full metadata is provided for the underlying movie.  As soon as the client downloads a new trailer and updates the server database, the trailers are made available to all clients via Mezzmo.  The client software takes care of cleaning up old trailers if the number of trailers to keep is exceeded.  

With the client software you have a full history file, statistics, database backup capabilities and more.  You can setup the client to run as a Windows task with a command line similar to:

\client software location\movie_trailers.py trailers all

This will download all new trailers.  You might want to have this run once a day, if you schedule it as a task.       

The Mezzmo Movie Trailers Channel is written in Python but the client leverages 2 very common tools to do a lot of the work.  First, the [YT-DLP](https://github.com/yt-dlp/yt-dlp) tool is used to handle the You Tube downloading of trailers and trailer format information.  Additionally the [ffmpeg](https://ffmpeg.org/) tool is used to mux audio / video streams together for 1080P trailers in the proper output format.  If you download the Mezzmo Movie Trailers Channel tested releases these files are included. You are welcome to provide your own version of these files but support will be limited if there are issues.  

Another question which often arises is that since Python, YT-DLP and ffmpeg all have Linux versions, can I run the Mezzmo Movie Trailers Channel software on Linux ?  I won't say that it isn't possible but the Mezzmo Movie Trailers Channel client is currently written to run on Microsoft Windows, like Mezzmo.  There might be a Linux tested version available in the future but it currently is not planned.        


<br>


<br>

### Screen Output & Stats

When you run the Mezzmo Movie Trailers Channel, I've tried to balance what is written to the screen vs. what is logged to the Logfile setting in the configuration file.  The logfile will contain a lot more information and I may add a debug setting / option in the future for much more information to be written to the logfile.  As well as you can expect a few more tweaks and enhancements to the logfile logging in the next few releases.

Here's a sample output of the Mezzmo Movie Trailers Channel:

![output1](https://github.com/Conceiva/MovieTrailer/assets/63779136/ac32fab4-f944-4af0-be6f-ef0d9406b427)


Here's the more detailed logfile.txt logging:


![output2](https://github.com/Conceiva/MovieTrailer/assets/63779136/37cbecf7-b7ba-4edc-ae5a-bbde3a0203d3)


Each time you run the Mezzmo Movie Trailers Channel with the trailers command, in addition to the screen output above, you will get a set of statistics for that run of the checker and for the day:

<br>

![output3](https://github.com/Conceiva/MovieTrailer/assets/63779136/e3877cf5-b511-45e8-85cd-6bb6108612c1)


<br>

Lastly, when you run the Mezzmo Movie Trailers Channel with the stats command, you can see a current sets of statistics from the trailer database.




![stats1](https://github.com/Conceiva/MovieTrailer/assets/63779136/8b439fdf-6413-400d-9907-1bc877564d42)




<br>
<br>
<br>


