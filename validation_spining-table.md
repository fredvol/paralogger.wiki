the idea is to have a table rotating , where the logger is fixed flat.

* For slow rotation it will  help to validate the yaw data.

* With higher rpm  it wiil help to validate the stability of the Level-horizontal under G

# Protocol #
The sensor is attach  to a bar ( the distance to denter of rotation can be changed), rotating the speed is variable
Then we recontruct the rotation using the "pitch" mesurement of the device.
and overlay the reconstruction with the reality.

Sometime the bar disapear and the data are 'Nan', it is due to some drop-out of th SD card.

## Spining table construction ##

###  Dimension ###

*  RPM = sqrt(G-Force / (0.00001118 x Rotor Radius [cm]))

*  G-Force = 0.00001118 x Rotor Radius [cm] x (RPM)²

Some calculator online:

[http://www.calctool.org/CALC/phys/newtonian/centrifugal](http://www.calctool.org/CALC/phys/newtonian/centrifugal)

[http://drycake.com/calculator/gforce.php](http://drycake.com/calculator/gforce.php)

[https://druckerdiagnostics.com/g-force-calculator/](https://druckerdiagnostics.com/g-force-calculator/)



## Test 29/09/2019 : slow speed ##
With a speed slow.
To not go full speed , I switch on/off the power , which bring a randomness in the rotation speed.

Comments
* SDLOG_PROFILE= 83 
* log at 250 hz , downsample at 125Hz

* <a href="https://vimeo.com/363171689">Video spining table , speed : slow </a>

 [![Slow_speed](ressources/2019_09_heli1/Screenshot_vimeo_run_slow.png)](https://vimeo.com/363171689 "Video spining table , speed : slow")

 __** The yaw Angle mesurement looks ok **__

* <a href="https://review.px4.io/plot_app?log=b469450c-b9a0-41b6-a2f5-0f8ef7ec8ca2"> PX4 review link for the log of attempt 3 : https://review.px4.io/plot_app?log=b469450c-b9a0-41b6-a2f5-0f8ef7ec8ca2</a> 


## Test 04/10/2019 : Fast Rotation ##
Try with fast rotation
Clearly above a certain speed the result are not good , the virtual horizon level  is lost .
Looks like it's more depend of the rotation speed tahn the G force (appear around 70 rpm ( rotation per minute)) 

I added more info , on the simulation:
[[ressources/2019_10_heli2/legend_graph.png|legend_graph]]

### Test at 34cm  radius ###

The radius is 34cm ( from center of rotation , to the middle of the pixracer):
[[ressources/2019_10_heli2/Radius_long_fast_speed.jpg|radius_long_fast_speed]]

Comments
* SDLOG_PROFILE= 83 
* log at 250 hz , downsample at 125Hz

Graphs:
The output curves
[[ressources/2019-10_heli2/plot_log_27_2019_10_4.png|Graph_long_fast]]

Video results:
* <a href="https://vimeo.com/364611485">Video spining table , speed : fast , dist : long </a>

 [![fast_speed_long](ressources/2019_10_heli2/Screenshot vimeo_long.png)](https://vimeo.com/364611485 "Video spining table , speed : fast , dist : long")
 
 [![Slow_speed](ressources/2019_09_heli1/Screenshot_vimeo_run_slow.png)](https://vimeo.com/363171689 "Video spining table , speed : slow")

* <a href="https://review.px4.io/plot_app?log=7b9e4b07-5d78-48df-a80f-ef5f4f15778b"> PX4 review link for the log 34cm radius_ fast : https://review.px4.io/plot_app?log=7b9e4b07-5d78-48df-a80f-ef5f4f15778b</a>


### Test at 16.5cm  radius ###

The radius is cm ( from center of rotation , to the middle of the pixracer):
[[ressources/2019-10_heli2/Radius_short_fast_speed.jpg|radius_short_fast_speed]]

Graphs:
The output curves
[[ressources/2019-10_heli2/plot_log_29_2019_10_4.png|Graph_long_fast]]

Comments
* SDLOG_PROFILE= 83 
* log at 250 hz , downsample at 125Hz


Video results:
 * <a href="https://vimeo.com/364615252">Video spining table , speed : fast , dist : short </a>

 [![fast_speed_long](ressources/2019_10_heli2/Screenshot _vimeo_fast_short.png)](https://vimeo.com/364615252 "Video spining table , speed : fast , dist : long")

* <a href="https://review.px4.io/plot_app?log=84d77822-1b3d-4cb0-a40e-c9dd4629042f">  PX4 review link for the log 16.5cm radius_ fast : https://review.px4.io/plot_app?log=84d77822-1b3d-4cb0-a40e-c9dd4629042f</a> 


# To-Do: #
 * understand the missing point
 * Trying full speed