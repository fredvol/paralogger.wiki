the idea is to have a table rotating , where the logger is fixed flat.

* For slow rotation it will  help to validate the yaw data.

* With higher rpm  it wiil help to validate the stability of the Level-horizontal under G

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

 * <a href="https://vimeo.com/363120540">Video spining table , speed : slow </a>

 __** The yaw Angle mesurement looks ok **__

* <a href="https://review.px4.io/plot_app?log=b469450c-b9a0-41b6-a2f5-0f8ef7ec8ca2"> PX44 review link for the log of attempt 3 : https://review.px4.io/plot_app?log=b469450c-b9a0-41b6-a2f5-0f8ef7ec8ca2</a> 


# To-Do: #
 * understand the missing point
 * Trying full speed