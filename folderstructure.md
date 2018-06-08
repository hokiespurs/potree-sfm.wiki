The github repository does not have the ortho tiles or the pointcloud data.

## SERVER FOLDER STRUCTURE
```
|-- http://research.engr.oregonstate.edu/lidar/pointcloud/*DATANAME*
    |-- index.html
    |-- assets
    |   |-- cameras.js
    |   |-- cloud.js
    |   |-- sources.json
    |   |-- 01_IMAGES
    |   |   |-- all undistorted images
    |   |-- 02_THUMBNAILS
    |   |   |-- all thumbnail images
    |   |-- 03_POSES
    |   |   |-- opk.txt
    |   |-- 04_POINTCLOUD
    |   |   |-- data.las
    |   |-- 05_POTREEDATA
    |       |-- potree organized data structure
    |-- css
    |   |-- main.css
    |-- doc
    |   |-- img
    |-- js
    |   |-- potreepointcloud.js
    |   |-- sfmcameras.js
    |-- libs
        |-- all javascript and css libraries
```

## DEVELOPMENT FOLDER STRUCTURE
```
|-- githubname
    |-- index.html
    |-- assets
    |   |-- cameras.js
    |   |-- cloud.js
    |   |-- sources.json
    |-- css
    |   |-- main.css
    |-- doc
    |   |-- img
    |-- js
    |   |-- potreepointcloud.js
    |   |-- sfmcameras.js
    |-- libs
        |-- all javascript and css library dependencies
```