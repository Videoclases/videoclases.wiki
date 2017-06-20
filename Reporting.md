# Week [2017/06/12 to 2017/06/18]

## Adding filter videos 👍 , first version

* Added random collaborative filter to API.
* Moved site buho.dcc.uchile.cl to videoclases.teachingislearning.cl.
* Updated website to new  version.
* Added comments to students evaluations.
* Updated and added test with new model of quality API.
* Updated django version (1.8 to 1.11), not completed yet.
<p style="page-break-before: always"></p>

# Week [2017/06/05 to 2017/06/11]

## Updating view student's evaluation of videoclase
* Added url to get same response than before but using API.
* Added count of number of evaluations done and minimal required.
* Added security in url API.
* Fixing problem that not updating video in some evaluations.
<p style="page-break-before: always"></p>

# Week [2017/05/29 to 2017/06/02]

## New django module added.
New module named quality_control added to create new views and urls of API. (easy to change later)

## Creating model to apply quality control of videos.
 * Model QualityControl: New set of QualityItem for list of homeworks. 
 * Model QualityItem: Match between model of VideoClase and QualityScore. 
 * Model QualityScore: Score to match for a evaluation in a specific criteria of evaluation.
![Model Quality control](https://github.com/Videoclases/videoclases/blob/feature/video_control/wiki/20170605_model_api_quality.png)

## Basic view to create, edit and delete models of quality control.
First view based in django admin model.