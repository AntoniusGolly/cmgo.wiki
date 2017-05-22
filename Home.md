Getting started
===============

To start a new project you will need to go through the full stack of the
main functions of this package . To do this read the instructions under
. However, if you just want a quick demo run just write into the console
and execute.

General information on the global data object
=============================================

All the data and parameters used in are stored in one variable of [type
list](http://www.r-tutor.com/r-introduction/list): the global data
object, in the following examples named . Its structure is:

The global data object then has to be and is all main functions of the
package as in

The global data object is with where will either create the object from
input files, from a previously saved user workspace or from a demo data
set. See the documentation of for detailed information on how to create
the object.

Parameters
==========

The parameters are stored in the global data object, for example . They
can always be accessed or edited directly by e.g. Alternatively, users
can load custom parameters from files previously created (e.g. to save
project settings or reproduce certain plots). Parameter files are loaded
with

See the documentation of for detailed information on how to load
parameters.

Work flow
=========

The program can be divided into three main parts which you will go
through if you start a project: (loading data and parameters),
(calculating channel metrics) and (plotting or writing results to file).
The initialization covers the loading of the parameters in and loading
of the data in . See their documentation for details. The work flow of
the data processing is shown in the plan view plots below.

*Figure 1: A visualization of the work flow of the package, a) data
input, b) polygon generation, c-e) centerline generation, f) transect
generation, g) channel width calculation.*

Channel bank points (Fig. 1a) represent the required input data for the
package. The algorithm then creates a polygon from these points (Fig.
1b) where the points are linearly interpolated to increase their spatial
resolution. The maximum distance the points have is defined by the
parameter . From these points Voronoi polygons are calculated (Fig. 1c).
Voronoi polygons around points denote the areas within which all points
are closest to that point. In Fig. 1c you can already notice a
centerline evolving in the middle of the channel polygon. Fig. 1d shows
the segments that represent the centerline filtered by the algorithm.
These centerline segments will be connected to one consistent line and
get smoothed (Fig. 1e). The degree of smoothing can be adjusted through
the parameter (defaults to the same value as ). This centerline
represents the reference of the river, for which length, local width and
slope are calculated next. Note, that the length of the centerline
depends on the smoothing in 1e). The pros and cons of the smoothing are
explained in the documentation of the function . To derive the local
channel width, transects are calculated perpendicular to portions of the
centerline (Fig. 1f). The transects are lines perpendicular to a group
of centerline points where the size of that group is defined by the
parameter . See for detailed information on how the transects are
generated. In the final step the intersections of the transects with the
banks are calculated (Fig. 1g). The distance of the centerline point to
the bank is stored sepearately for the left and the right bank. When the
transects cross the banks multiple times, the minimum distance is taken.

The described algorithm is hosted in the following functions:

Run cmgo
========

The main functions of cmgo (described in ) should be exectued in this
order:

If the generated polygon from CM.generatePolygon() has more than 10,000
vertices, the execution time can be extensive. Thus,
CM.calculateCenterline(), as the other main CM functions, has a chaching
mechanism of the data. If you call the function when the resulting data
already exists, the data will not be processed. You will have to
explicitly force the generation of the data. When you change a parameter
regarding the generation of the polygon (see CM.generatePolygon()) the
program will detect this change and will calculate the centerline
without forcing it.

Time series analyses
====================

The package cmgo can handle time series of channel geometries and offers
the opportunity to compare them. To do this, simply put the an input
file for each data set in the input directory (see ). The function will
create a data object for each file in the global data object under, , ,
, etc. All functions will iterate over the data sets automatically.

If you want to address via a variable use , where is a string of the
data set, e.g. . The order of data sets will be determined by the
filenames. So, make sure to name the files accordingly, e.g. ,. The
mapping of the filenames to data sets will be printed to the console.
Also, you can view the file names belonging to a data set with .

The channel metrics are calculated based on a centerline. Normally, for
a river plan geometry one centerline exists and this is the basis for
the metrics. However, when there are multiple time lines two options
exist. Metrics are either calculated for each channel geometry
individually. This way you have the most accurate representation of the
channel metrics for that channel observation. For example, channel width
is most accurately measured. However, different time series of
observations are difficult to compare since the basis for the
calculations – the centerlines – differ. Thus, when comparing time
series, a second approach exists where you can determine a reference
centerline for all metrics calculations. To do this set: Now, all
metrics for the different bank surveys will be calculated based on the
centerline of the data set “set1”. Use this option only if your bank
surveys differ only slightly. Otherwise, the calculated channel metrics
might not be representative (see Fig. 10).

*Figure 10: For channel geometries that differ drastically, the usage of
a reference centerline is not advised. The centerline of a data set
(blue line) is not useful for calculating the metrics of the dashed
channel geometry.*

Technical fails and how to prevent them
=======================================

All parameters are stored in the global data object (see the section
’Global data object’) under the sub-list \$par. For example, if your
global data object is named the parameter is accessible by . The
available parameters of the model are described in the documentation of
the function . Here we only describe a few cases why editing the default
parameters can be desired.

There are certain geometrical cases in which the algorithm can fail with
the default parametrization. To prevent this a wise parametrization of
the model is required. The program will inform you during runtime if the
generation of the centerline fails and will offer you ways to elaborate
the issue. The main reason for failure occurs if the resolution of
channel bank points (controlled via ) is relatively low compared to the
channel width. The following image illustrates the problem:

*Figure 2: A gap in the centerline occurs since the spacing of the bank
points was too high.*

Apparently, the centerline segments are too scraggy and do not lie
entirely within the bank polygons. Since the filter mechanism (step )
checks for segments within the polygon first, this will create a gap in
the centerline. The program will not be able to fill this gap
automatically. Thus, if you experience problems with the calculation of
the centerline consider to increase the spatial resolution of bank
points. The following example illustrates how this fixes the problem.

*Figure 3: The same location of the channel with two different bank
point spacings.*

Another problem can arise from an unsuitable settings of the span for
the calculation of the transects (step ). The transects are
perpendicular to a line that goes through the outer points of a group of
points of the centerline. This equals 3 by default (parameter ). The
following plan view plot illustrates to what misinterpretation of the
channel width can lead:

*Figure 4, left: the transects (perpendiculars to the centerline) do not
intersect with banks properly, thus channel width is overrepresented.
Right: an increased transect span fixes the problem and channel width is
now identified correctly.*

It can be seen that one of the red transects does not touch the left
bank of the channel, thus leading to an overestimated channel width at
this location. To prevent this, you can increase the span of the
transect calculation.
