These processing steps are required to get the data into the correct format.  There are definitely some hard coded items in the data index.html and js files, which will need to be changed.

## Processing Steps
1) If images have duplicate names, rename them using the following script in the console
```python
chunk = PhotoScan.app.document.chunk
i=0
for camera in chunk.cameras:
   camera.label='Undist_' + str(i).zfill(4) + '.JPG'
   i=i+1
```
2) File -> Export -> Undistort Photos
- Undistort images to 01_IMAGES.  
- if renamed images, replace `{filename}.{ext}` with `{camera}` in the GUI 
3) File -> Export -> Cameras as `omega phi kappa` into `03_POSES/opk.txt'
4) Tools -> Camera Calibration -> Calibrated -> Saveas -> `03_POSES/camcal.xml`
5) Shrink Image to make thumbnail, and resize the image so its a power of 2
- in Matlab, navigate to `01_IMAGES`, then run `shrinkImages.m`
- optionally, change the `SMALLSIZE` and `BIGSIZE` depending on preference
6) Convert OPK into RPY and save as javascript file 
- I was pressed for time, and writing this in Matlab was easier than reading the opk.txt and camcal.xml in javascript
- edit constants, then run `convertOPK2RPY.m`
```matlab
FNAME = 'G:\www_lidar\pointcloud\divicarina\assets\03_POSES\opk.txt';
IMAGELOCATION = 'http://research.engr.oregonstate.edu/lidar/pointcloud/divicarina/assets/';
FOCAL = 3093.95123;
IMAGEDIM = [4000 3000];
```
7) Edit index.html to change title, attribution, logos, and info
8) Process Data with PotreeConverter into 05_POTREEDATA
9) Edit `cloud.js` so the full filepath is in there
### Before
```js
{
    "version": "1.7",
    "octreeDir": "data",
    "projection": "+proj=utm +zone=20 +ellps=GRS80 +datum=NAD83 +units=m +no_defs",
    "points": 26829344,
...
```
### After
```js
    {
    "version": "1.7",
    "octreeDir": "http://research.engr.oregonstate.edu/lidar/pointcloud/solarpanels/assets/05_POTREEDATA/pointclouds/index/data",
    "projection": "+proj=utm +zone=20 +ellps=GRS80 +datum=NAD83 +units=m +no_defs",
    "points": 26829344,
...
```
10) Add a file `.htaccess` to the `assets` folder
```
CheckSpelling Off
Header set Access-Control-Allow-Origin "*"
```