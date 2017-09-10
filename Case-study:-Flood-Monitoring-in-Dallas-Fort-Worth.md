# Flood monitoring in Dallas--Fort Worth: the case for increased spatiotemporal resolution of stage measurements

The Dallas--Fort Worth case study has shown that increased spatiotemporal resolution of stream stage measurements can improve our understanding of urban flash flooding. A preliminary look at the data shows that the sensor node stage readings do not always match up with the nearest gage-based precipitation measurements. Sensor nodes often show a stage response when no rainfall input was measured, or vice-versa. Moreover, sensor nodes that are located relatively close to each other often show differing responses. This raises the question of whether the sensor nodes are capturing responses at previously unrealized resolutions, or whether they are simply reporting erroneous readings. To resolve this question, we delineate the catchments associated with each sensor node location, then generate spatially-explicit precipitation estimates for each catchment using NEXRAD radar-based precipitation estimates. This analysis is performed for two storm events in the summer of 2016. It is found that the sensor node response matches closely with the spatially-explicit radar rainfall estimate, meaning that stage response varies widely even in closely co-located sites. This highlights the need for high-resolution measurements of stream stage response.

## Current rain gages fail to capture the whole picture

When comparing sensor node measurements with observed precipitation (as measured by the nearest NWS airport gage), it can be seen that stage response exhibits patterns that differ markedly from the measured rainfall input. 

The following plots show the stage response of deployed sensor nodes with respect to storm events on 5/30, 6/11, 7/4 and 8/18 of 2016. Within each plot, the upper subplot shows the hourly precipitation (measured at the nearest NWS gage), while the bottom subplot shows the depth response for a selection of sensor nodes. From these plots, it can readily be seen that sensor data do not always match up with the corresponding precipitation data. Sensor nodes often detect a change in stage when no rainfall input was observed, while some sensor nodes report differing responses to the same rain event--even when they are located close together.

### Gage response, 2016-05-30

<img src="https://s3.us-east-2.amazonaws.com/open-storm-wiki/img/case_study_dfw/dfw_gages_20160530.png" width="600">

### Gage response 2016-06-11

<img src="https://s3.us-east-2.amazonaws.com/open-storm-wiki/img/case_study_dfw/dfw_gages_20160611.png" width="600">

### Gage response 2016-07-04

<img src="https://s3.us-east-2.amazonaws.com/open-storm-wiki/img/case_study_dfw/dfw_gages_20160704.png" width="600">

### Gage response 2016-08-18

<img src="https://s3.us-east-2.amazonaws.com/open-storm-wiki/img/case_study_dfw/dfw_gages_20160818.png" width="600">

## Obtaining spatially-explicit precipitation estimates

To test whether or not the sensor nodes are actually resolving stream stage at previously undetected resolutions, we generate spatially-explicit estimates of catchment-scale rainfall for each sensor node over two storm events. Catchments are first delineated for five different sensor nodes. Next, estimates of rainfall field intensity are obtained using NEXRAD-III radar products. These rainfall field estimates are joined to the delineated catchments for two storm events---one on 6/11/2016 and one on 7/4/2016.

<img src="https://s3.us-east-2.amazonaws.com/open-storm-wiki/img/case_study_dfw/catchment_dfw000.png" width="600">

<img src="https://s3.us-east-2.amazonaws.com/open-storm-wiki/img/case_study_dfw/catchment_dfw002.png" width="600">

<img src="https://s3.us-east-2.amazonaws.com/open-storm-wiki/img/case_study_dfw/catchment_dfw005.png" width="600">

<img src="https://s3.us-east-2.amazonaws.com/open-storm-wiki/img/case_study_dfw/catchment_dfw006.png" width="600">

<img src="https://s3.us-east-2.amazonaws.com/open-storm-wiki/img/case_study_dfw/catchment_dfw009.png" width="600">

<img src="https://s3.us-east-2.amazonaws.com/open-storm-wiki/img/case_study_dfw/dfw_catchments.png" width="600">


## Sensor nodes detect spatiotemporal patterns in rainfall that would otherwise not be observed

Sensor node stage readings match closely with spatially-explicit rainfall field estimates. The plots below show the estimated rainfall along with the stage response for each sensor node. The top plots show the total rainfall over the catchment in dark blue (as given by the radar data), along with a moving average of the rainfall in light blue (which simulates the runoff response). The bottom plot shows the depth detected by the sensor node. It can be seen that the depth matches with the rainfall input much better than with the initial gage-based measurement.

### Storm event on 2016-06-11

#### DFW002

<img src="https://s3.us-east-2.amazonaws.com/open-storm-wiki/img/case_study_dfw/dfw002_20160611.png" width="600">

#### DFW005

<img src="https://s3.us-east-2.amazonaws.com/open-storm-wiki/img/case_study_dfw/dfw005_20160611.png" width="600">

#### DFW006

<img src="https://s3.us-east-2.amazonaws.com/open-storm-wiki/img/case_study_dfw/dfw006_20160611.png" width="600">

#### DFW009

<img src="https://s3.us-east-2.amazonaws.com/open-storm-wiki/img/case_study_dfw/dfw009_20160611.png" width="600">

### Storm event on 2016-06-11

#### DFW000

<img src="https://s3.us-east-2.amazonaws.com/open-storm-wiki/img/case_study_dfw/dfw000_20160704.png" width="600">

#### DFW002

<img src="https://s3.us-east-2.amazonaws.com/open-storm-wiki/img/case_study_dfw/dfw002_20160704.png" width="600">

#### DFW005

<img src="https://s3.us-east-2.amazonaws.com/open-storm-wiki/img/case_study_dfw/dfw005_20160704.png" width="600">

#### DFW006

<img src="https://s3.us-east-2.amazonaws.com/open-storm-wiki/img/case_study_dfw/dfw006_20160704.png" width="600">

#### DFW009

<img src="https://s3.us-east-2.amazonaws.com/open-storm-wiki/img/case_study_dfw/dfw009_20160704.png" width="600">

