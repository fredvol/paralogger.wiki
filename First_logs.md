#Logs
## Frist logs

Here the first  trial of log.
Using :
[https://review.px4.io](https://review.px4.io)

**Normal log**
[https://review.px4.io/plot_app?log=8218a36b-ef34-478e-a547-a9eff67db302](https://review.px4.io/plot_app?log=8218a36b-ef34-478e-a547-a9eff67db302)

_Notes:_
* sdlog_profile = 19 = Default set + Estimator replay (EKF2) + High rate
* 40.6 Mb for 7min55s = 0.085 Mb/s = 5.1Mb/min


**High rate log**

[https://review.px4.io/plot_app?log=99809462-fe79-4bcb-9fb8-9fef33a93747](https://review.px4.io/plot_app?log=99809462-fe79-4bcb-9fb8-9fef33a93747)


_Notes:_
* sdlog_profile = 19 = Default set + Estimator replay (EKF2) + High rate
* 34.2 Mb for 5min35s = 0.101 Mb/s =6.1 Mb/min
* the heading was not correct  ( instrument in my hand)

## SDLOG_PROFILE study
Trying to have a better view on the different sdlog_profile:

|Profile|   binary_value | Debit[mb/s]  |plain_text                                                                      |
|----   |      ----      |   ----       |   ----                                                                         |
|   1   |   00000001     |   0.012      |Default set                                                                     |
|  17   |   00010001     |   0.0809     |Default set + High rate                                                         |
|  19   |   00010011     |   0.102      |Default set + Estimator replay (EKF2) + High rate                               |
|  81   |   01010001     |   0.0862     |Default set + High rate + Sensor comparison                                     |
|  97   |   01100001     |   0.0167     |Default set + Debug + Sensor comparison                                         |
| 113   |   01110001     |   0.0861     |Default set + High rate + Debug + Sensor comparison                             |
| 115   |   01110011     |   0.0953     |Default set + Estimator replay (EKF2) + High rate + Debug + Sensor comparison   |

_Notes:_
* Stange that the profile #19 has more 'debit' than profile #115 as it is profile #19 + other stuffs (and frenquency are not lower !).

**Frequency ( Hz) of log data depending of the sdlog_profile:**

| Data \ Profile             | 1     | 17     | 19     | 81     | 97   | 113     | 115   |
| -----------                | ---   | ---    | ---    | ---    | ---  | ---     | ---   |                        
|actuator_controls_0         |  9.91 | 237.85 | 235.94 | 239.45 |  9.82 | 239.26 | 236.46|
|actuator_outputs            |  9.91 | 237.79 | 235.88 | 239.42 |  9.82 | 239.25 | 236.42|
|battery_status              |  2.01 |   1.93 |   1.90 |   1.96 |  1.99 |   1.93 |   1.90|
|cpuload                     |  1.01 |   0.97 |   0.97 |   0.98 |  1.01 |   0.97 |   0.97|
|ekf2_innovations            |  4.93 |   4.72 |   4.69 |   4.74 |  4.89 |   4.72 |   4.70|
|ekf2_timestamps             |   NaN |    NaN | 235.83 |    NaN |   NaN |    NaN | 236.38|
|estimator_status            |  4.93 |   4.72 |   4.69 |   4.73 |  4.89 |   4.72 |   4.71|
|home_position               |  0.02 |   0.03 |    NaN |   0.06 |  0.05 |   0.08 |   0.04|
|position_setpoint_triplet   |  0.01 |   0.01 |    NaN |   0.01 |  0.01 |   0.01 |   0.00|
|rate_ctrl_status            | 31.89 | 237.79 | 235.89 | 239.44 | 31.61 | 239.25 | 236.43|
|sensor_accel                |   NaN |    NaN |    NaN |   9.53 |  9.82 |   9.54 |   9.42|
|sensor_baro                 |   NaN |    NaN |    NaN |   9.54 |  9.82 |   9.53 |   9.42|
|sensor_combined             |  9.91 | 237.77 | 235.85 | 239.41 |  9.82 | 239.23 | 236.40|
|sensor_gyro                 |   NaN |    NaN |    NaN |   9.54 |  9.82 |   9.54 |   9.41|
|sensor_mag                  |   NaN |    NaN |    NaN |   9.54 |  9.82 |   9.53 |   9.41|
|sensor_preflight            |  4.98 |   4.76 |   4.72 |   4.79 |  4.92 |   4.76 |   4.73|
|sensor_selection            |   NaN |    NaN |   0.01 |    NaN |   NaN |    NaN |   0.00|
|system_power                |  2.01 |   1.93 |   1.90 |   1.96 |  1.99 |   1.93 |   1.91|
|telemetry_status            |  2.19 |   2.18 |   1.93 |   2.13 |  2.01 |   2.13 |   1.98|
|vehicle_air_data            |  4.98 |   4.76 |  59.81 |   4.79 |  4.92 |   4.75 |  60.06|
|vehicle_attitude            | 30.11 | 224.21 | 218.26 | 222.39 | 30.06 | 223.82 | 228.53|
|vehicle_attitude_setpoint   |  8.71 |  14.39 | 218.25 |  17.64 |  5.70 |  13.88 |  16.85|
|vehicle_global_position     |  0.35 |   2.81 |    NaN |   3.10 |  1.84 |   2.99 |   3.78|
|vehicle_gps_position        |  4.94 |   4.68 |   4.68 |   4.75 |  3.90 |   4.75 |   4.52|
|vehicle_land_detected       |  1.00 |   0.96 |   0.96 |   0.96 |  1.00 |   0.99 |   0.96|
|vehicle_local_position      |  9.36 |   8.94 |   8.73 |   8.89 |  9.34 |   8.92 |   9.11|
|vehicle_magnetometer        |  4.98 |   4.78 |  63.21 |   4.79 |  4.92 |   4.76 |  63.37|
|vehicle_rates_setpoint      | 30.07 | 224.13 | 218.17 | 222.28 | 30.05 | 223.75 | 228.48|
|vehicle_status              |  1.03 |   1.20 |   0.97 |   1.09 |  1.02 |   1.19 |   1.05|
|vehicle_status_flags        |  1.03 |   1.20 |   0.97 |   1.10 |  1.02 |   1.21 |   1.05|



**Message_size (in bytes) of log data depending of the sdlog_profile:**

| Data \ Profile             | 1     | 17  | 19  | 81  | 97  | 113 | 115|
| -----------                | ---   | --- | --- | --- | --- | --- | ---|     
|actuator_controls_0         |   48  | 48  | 48  | 48  | 48  | 48  | 48|
|actuator_outputs            |   76  | 76  | 76  | 76  | 76  | 76  | 76|
|battery_status              |   83  | 83  | 83  | 83  | 83  | 83  | 83|
|cpuload                     |   16  | 16  | 16  | 16  | 16  | 16  | 16|
|ekf2_innovations            |  164  |164  |164  |164  |164  |164  |164|
|ekf2_timestamps             |  NaN  |NaN  | 22  |NaN  |NaN  |NaN  | 22|
|estimator_status            |  268  |268  |268  |268  |268  |268  |268|
|home_position               |   47  | 47  |NaN  | 47  | 47  | 47  | 47|
|position_setpoint_triplet   |  320  |320  |NaN  |320  |320  |320  |320|
|rate_ctrl_status            |   36  | 36  | 36  | 36  | 36  | 36  | 36|
|sensor_accel                |  NaN  |NaN  | NaN | 62  | 62  | 62  | 62|
|sensor_baro                 |  NaN  |NaN  | NaN | 28  | 28  | 28  | 28|
|sensor_combined             |   44  | 44  | 44  | 44  | 44  | 44  | 44|
|sensor_gyro                 |  NaN  |NaN  | NaN | 62  | 62  | 62  | 62|
|sensor_mag                  |  NaN  |NaN  | NaN | 47  | 47  | 47  | 47|
|sensor_preflight            |   20  | 20  | 20  | 20  | 20  | 20  | 20|
|sensor_selection            |  NaN  |NaN  | 24  |NaN  |NaN  |NaN  | 24|
|system_power                |   23  | 23  | 23  | 23  | 23  | 23  | 23|
|telemetry_status            |   47  | 47  | 47  | 47  | 47  | 47  | 47|
|vehicle_air_data            |   24  | 24  | 24  | 24  | 24  | 24  | 24|
|vehicle_attitude            |   53  | 53  | 53  | 53  | 53  | 53  | 53|
|vehicle_attitude_setpoint   |   58  | 58  | 58  | 58  | 58  | 58  | 58|
|vehicle_global_position     |   68  | 68  |NaN  | 68  | 68  | 68  | 68|
|vehicle_gps_position        |   99  | 99  | 99  | 99  | 99  | 99  | 99|
|vehicle_land_detected       |   17  | 17  | 17  | 17  | 17  | 17  | 17|
|vehicle_local_position      |  155  |155  |155  |155  |155  |155  |155|
|vehicle_magnetometer        |   20  | 20  | 20  | 20  | 20  | 20  | 20|
|vehicle_rates_setpoint      |   32  | 32  | 32  | 32  | 32  | 32  | 32|
|vehicle_status              |   52  | 52  | 52  | 52  | 52  | 52  | 52|
|vehicle_status_flags        |   38  | 38  | 38  | 38  | 38  | 38  | 38|