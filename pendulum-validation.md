# intro

The idea is to validate the angle logging using a pendulum and overlaying the animation from the logger and the real video.

# First attempts 19/09/2019:

Hypothese:
* Pendulum 1m is simulation.
* Reconstruct the pendulum from an angle assuming it is a pendulum.

Logger parameters:
* SDLOG_PROFILE = 16  (default + estimator replay+ high rate ) 

The data logger at 250hz are reample using Pandas resample: with interpolate(method='linear').
* resample at 25 Hz
* interpolate(method='linear')

I use kdenlive for the overlay

Results:

 * <a href="https://vimeo.com/360896267">Video </a> 

[[ressources/pendulum1/resampling_25Hz.png|resampling]]

Comments
* Camera not exactly normal to  the pendulum axis.
* Resampling not working well
* Missing the pendulum attachement on the video.

# Second attempts 25/09/2019:
Based on the data and video than the first one.

code:
* resample(time_gap).last()  , last  instead of interpolate

result:
Better sync of the two, we can observe jitter around the perfect point. 
We can also detect some roll movement , especially at the start.

**I validate the syncro**

 * <a href="https://vimeo.com/362405823">Video </a> 

 Note by displaying the points, I noticed that some part are missing in the original log ( this why interpolate was not working)

[[ressources/pendulum1/resampling_25Hz_last_1.png|resampling_last_1]]

[[ressources/pendulum1/resampling_25Hz_last_2.png|resampling_last_2]]

# Ressources:#

*  * <a href="https://review.px4.io/plot_app?log=115d59c2-5ffb-4938-895c-ed789f14170c"> PX44 review link for the log : https://review.px4.io/plot_app?log=115d59c2-5ffb-4938-895c-ed789f14170c</a> 

# To-Do:
 * better pendulum system
 * understand the missing point
 * trying with lower log rate, or other log mode.
