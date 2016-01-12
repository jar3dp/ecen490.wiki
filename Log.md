## 8 January 2016
* CJ JR JP PZ
* Brainstormed initial strategies for robots.
* We will create a goalie skill, and a mid fielder skill.
* The initial implementation of the goalie skill is complete, although it needs some fine-tuning.

## 9 January 2016
* JR
* Set up computer
  * Installed Sublime Text 3, MATLAB package, and All Autocomplete package
  * Installed Google Chrome
* ODROID
  * Downloaded and extracted [ODROID .img file](http://odroid.com/dokuwiki/doku.php?id=en:odroid_flashing_tools)
  * Ran command `sudo dd if=~/Desktop/ubuntu-15.04-robotics-odroid-xu4-20150911.img of=/dev/disk/by-label/ODROID bs=1M conv=fsync` which flashes the image to the micro-SD card. [Instructions](http://odroid.com/dokuwiki/doku.php?id=en:odroid_flashing_tools)
  * Ran `sync` command multiple times (as instructed in above guide)
* Added Resources to Google Drive (divided by the four major roles). If you ever see a file that could be helpful to any role, put it there. 

## 12 January 2016
* JP
* Studied past years simulations
* Implemented a mid-field skill
* Implemented a strategy that dynamically switches one robot between a goalie and midfielder depending on the x position of the ball.