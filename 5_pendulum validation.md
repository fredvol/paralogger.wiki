# intro

The idea is to validate the angle logging using a pendulum and overlaying the animation from the logger and the real video.

# First attempts 19/09/2019:

Hypothese:
* Pendulum 1m is simulation.
* Reconstruct the pendulum from an angle assuming it is a pendulum.

The data logger at 250hz are reample using Pandas resample: with interpolate(method='linear').
* resample at 25 Hz
* interpolate(method='linear')

Results:

 * <a href="https://vimeo.com/360896267">Video </a> 

[[ressources/pendulum1/resampling_25Hz.png|resampling]]

Comments
* Camera not exactly normal to  the pendulum axis.
* Resampling not working well
* Missing the pendulum attachement on the video.


Construction:
* Transparent is usefull to see the led state.
* The electronics board should no touch the styroglass , to keep then apart I used pile of nuts..



# To-Do:
 * Adjust  resampling rate
 * better pendulum system
