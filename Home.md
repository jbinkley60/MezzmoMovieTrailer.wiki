# Welcome to the Mezzmo Movie Trailers Channel 2 wiki!

## A new client / server version of the Mezzmo Movie Trailers Channel

**This Wiki page is still under construction.  Please check back often for the latest updates**

### Overview

[Mezzmo Windows](http://www.conceiva.com/products/mezzmo/default.asp) is a powerful and flexible media server that lets you stream all your media (videos, music and photos) to your devices and web inside your home and outside your home. Install it onto your PC or laptop and start streaming all your files in minutes!  

The Mezzmo Movie Trailers Channel 2 is newer version of the original server based Mezzmo Move Trailers Channel plugin.  This new version is database driven, is much faster, provides for local high quality trailer downloads and many other unique features.  The client can run in a scheduled batch mode, to download new trailers and update the trailer database,  making this totally hands free.   

[Mezzmo channels](http://www.mezzmo.com/wiki/doku.php?id=adding_channels) are server side solutions which can provide extended functionality to all Mezzmo clients without adding any software or making any changes to the clients.  These include Kodi, Roku, Android and other Mezzmo clients.  

This new version of the Mezzmo Movie Trailers channel, like the original version, is powered by [The Movie Database](https://www.themoviedb.org) (TMDB).  It will download, via the client, high quality trailers for the 4 major TMDB movie categories:

[Now Playing](https://www.themoviedb.org/movie/now-playing) <br>
[Upcoming](https://www.themoviedb.org/movie/upcoming) <br>
[Popular](https://www.themoviedb.org/movie) <br>
[Top Rated](https://www.themoviedb.org/movie/top-rated) <br>


You might be wondering what makes this different than other trailer solutions ?  This is a server driven solution which provides an unparalleled level of automation and doesn't requires touching each client to install and maintain software.  When accessing the Mezzmo Movie Trailers Channel via a Kodi client running the [Mezzmo Kodi Addon](https://github.com/Conceiva/MezzmoKodiPlugin/wiki), you can even launch directly into playing a Mezzmo Movie Trailers channel movie directly from the context menu.  The Mezzmo Kodi addon searches your Kodi database and presents a Play From Mezzmo option if the movie is in your library.     


***

### What's New ?

Updated November 11, 2024, 2024

- **v2.0.7 Bug fix and error handling improvement <br>**
Improved exception handling reporting to make troubleshooting easier <br>
Fixed bug where TMDB trailer titles with nonprintable characters could cause an exception error and trailer fetching to end prematurely. <br>


- **v2.0.6 Bug fix and feature update <br>**
Fixed new fetch counter limit bug where limit could be reached incorrectly  <br>
Updated client code to support Windows 64 exe format  <br>
Added Windows x64 release format for client along with native Python <br>


- **v2.0.5 Bug fix and feature update <br>**
Updated yt-dlp.exe to eliminate warning messages  <br>
Added automatic yt-dlp.exe update checking/updating to the latest version  <br>
Added automatic deletion of artwork, along with trailer files, when maximum number of trailers to keep is reached.  Previously just the trailer files were automatically deleted.  <br>
Added automatic logfile pruning to keep it from growing beyond 16,000 lines.  <br>
Fixed bug where trailers were being deleted when they were below the maximum amount to keep per category  <br>
Added setting to limit the maximum number of new trailers per category to fetch per run  <br>

- **v2.0.4 Bug fixes <br>**
Fixed API key issue causing 401 errors from TMDB <br>
Updated yt-dlp.exe to a new version to fix other You Tube errors <br>
Updated format parsing to handle newer You Tube formats <br>

- **v2.0.3 Improved automation update <br>**
Added feature to trim database history table to 1000 lines and the logfile to 15000 lines automatically getting to 100% completely maintenance free running when running as a scheduled task <br>
Modified the total fetch counter to be for the last 30 days to align to the automatic pruning of the history table <br>

- **v2.0.2 Bug fix and performance update <br>**
Improved speed and significant reduction in TMDB API calls by changing the method / order for determining existing trailers in the database <br>
Fixed a bug which was causing some trailers to be incorrectly deleted when checking the trailer limits and then rediscovered <br>
Improved statistics shown at the end of a trailer check run <br>
Increased configuration option for trailers to keep from 50 to 100 per category <br>
Fixed bug where trailer artwork files were not being deleted during limit check trailer removals <br>

- **v2.0.1 Bug fix and feature update <br>**
Additional code cleanup - client and server <br>
Fixed issue where the last 2 characters were being chopped off for the last actor, genre and director <br>
Bug fix for no trailers being displayed when logging is enabled due to path change for v2.0.0 <br>
Added producers and writers to trailer information - client and server <br>
Added check for movie titles which have unprintable / stdout characters in Python <br>
Added video as default value for category if improper setting value entered - server <br>
Added setting to fetch up to 40 trailers per category per run vs. 20 previously - client <br>
Read [How to Upgrade](https://github.com/Conceiva/MovieTrailer/blob/main/How%20to%20Upgrade.txt) for upgrade instructions <br>



***


### Features

* Get current TMDB movie trailer information for Now Playing, Upcoming, Popular and Top rated movies
* Download movie trailers for local playback through your Mezzmo server
* User selectable feature of 480P, 720P or 1080P quality trailers (if available, otherwise best quality available)
* Automatically move trailers to designated location (i.e. NAS, local disk etc.)
* Option for how many movies to keep for each category (1-100) or unlimited
* Option to set output trailer output format to mp4 or mkv 
* Full detailed logfile
* Full Mezzmo Movie Trailers Channel statistics
* Check and remove orphaned movie trailer files 
* CSV export of trailer information and checker history 
* Command line backups of Mezzmo Trailer Channel database
* User ability to clear trailer information by movie category 
* Client software now available in both native Python and Windows x64 exe formats - **New**

<br>
<br>
<br>

Powered by TMDB


![tmdb](https://github.com/Conceiva/MovieTrailer/assets/63779136/1f65376d-2a70-4337-a0c7-a4899164b0a8)
