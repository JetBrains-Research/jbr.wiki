Tracks Overlap
==============

To compare whether two track files are consistent or not you could use track overlap metric. 
Track overlap shows a percentage of regions from the first track which overlaps any region in the second track.

You could use overlap methods for tracks containing peaks data:
* BED-like tracks
* BigBed tracks
* SPAN model tracks

To calculate overlap:

* Select at least two tracks (see [Select Multiple Tracks](https://github.com/JetBrains-Research/jbr/wiki/Track-Options#select-multiple-tracks)  section)

  ![alt text](https://github.com/JetBrains-Research/jbr/wiki/images/tracks_overlap/overlap_select_tracks.jp2)
  
* Open context menu and choose `Overlap Info for 2 tracks`

  ![alt text](https://github.com/JetBrains-Research/jbr/wiki/images/tracks_overlap/overlap_cmenu.jp2)

* Result is a window with overlap Heatmap, Histogram, and BoxPlot tabs.

 ![alt text](https://github.com/JetBrains-Research/jbr/wiki/images/tracks_overlap/overlap_result.jp2)
 
Histogram and BoxPlot tabs could be useful for multiple replicates overlap distribution analysis.
   
![alt text](https://github.com/JetBrains-Research/jbr/wiki/images/tracks_overlap/multiple_histogram.png)
 
 For multiple tracks overlap consider disabling `Show track names` and `Show overlap values` checkboxes to reduce the size of the image.
 
 ![alt text](https://github.com/JetBrains-Research/jbr/wiki/images/tracks_overlap/multiple_overlap.jp2)

To save the image to PNG file or to export data to CSV file use `Save Image` and `Export Data` buttons.

Under vs Over Peak called Tracks
---------------------------------------------

Overlap helps to notice under and over peak called tracks compared to other replicates. 

![alt text](https://github.com/JetBrains-Research/jbr/wiki/images/tracks_overlap/over_under_peak_called_tracks.jp2)

* An under peak called track has fewer peaks compared to others but these peaks are consistent with other tracks. It could be due to too strict peak calling settings for the under called track or due to high background noise in data.

  ![alt text](https://github.com/JetBrains-Research/jbr/wiki/images/tracks_overlap/under_peak_calling.jp2)

  The under called track overlap other tracks pretty good but the other tracks badly overlap the under called track.

* An over peak called track has too many peaks compared to others but these peaks are consistent with other tracks. It could be due to too relaxed peak calling settings for the track or due to high background noise in data.

  ![alt text](https://github.com/JetBrains-Research/jbr/wiki/images/tracks_overlap/over_peak_calling.jp2)

  Other tracks overlap the over called track pretty good but the over called track badly overlap other tracks.




Overlap Definition
------------------

![alt text](https://github.com/JetBrains-Research/jbr/wiki/images/tracks_overlap/overlap_def.jp2)
