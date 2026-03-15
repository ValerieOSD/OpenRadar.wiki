VARIABLE - DESCRIPTION

All variables need to be inbetween these brackets: {CallSign}<br>
Input: " {FuelWeight}lbs | {Health}hp "<br>
Output: " 19200.4lbs | 100hp "<br>

AOA - Angle of Attack<br>
AOS - Angle of Slip<br>
Altitude - Altitude<br>
CAS - Calibrated Airspeed<br>
CallSign - Callsign<br>
Coalition - Coalition / Team<br>
Color - Color<br>
FuelWeight - Fuel Weight<br>
Group - Group<br>
Heading - Heading<br>
Health - Health<br>
IAS - Indicated Airspeed<br>
LateralGForce - Lateral G-Force<br>
Latitude - Latitude<br>
LockedTarget - Locked Target<br>
LockedTarget1 - Locked Target 1<br>
LockedTarget2 - Locked Target 2<br>
LockedTarget3 - Locked Target 3<br>
LockedTarget4 - Locked Target 4<br>
LockedTarget5 - Locked Target 5<br>
LockedTarget6 - Locked Target 6<br>
LockedTarget7 - Locked Target 7<br>
LockedTarget8 - Locked Target 8<br>
LockedTarget9 - Locked Target 9<br>
Longitude - Longitude<br>
LongitudinalGForce - Longitudinal G-Force<br>
Mach - Mach Number<br>
Name - Name<br>
Pilot - Pilot<br>
Pitch - Pitch Angle<br>
Roll - Roll Angle<br>
Type - Object Type<br>
U - X Coordinate<br>
V - Z Coordinate<br>
VerticalGForce - Vertical G-Force<br>
Yaw - Yaw Angle<br>
altitude_1000ft - Altitude (1000 ft increments)<br>
altitude_100ft - Altitude (100 ft increments)<br>
altitude_ft - Altitude (Feet)<br>
bullseye[0] - Bullseye Range
bullseye[1] - Bullseye Bearing
color_rgba - Color (RGBA Format)<br>
display_name - Display Name<br>
icon - Icon<br>
locked_target_objs - Locked Target Objects<br>
magnetic_heading - Magnetic Heading<br>
magnetic_variation - Magnetic Variation<br>
object_id - Object ID<br>
object_type - Object Type<br>
override_color - Override Color<br>
override_name - Override Name<br>
side_override_color - Side Override Color<br>
speed_kt - Speed (Knots)<br>
timestamp - Timestamp<br>
visible - Visibility Status<br>


<img width="610" height="496" alt="Labels" src="https://github.com/user-attachments/assets/5fc7d2c8-5b05-423d-a10e-1f8a2784d77e" />

There are also modifiers you can add at the end of each variable, for example to decrease the amount of trailing zeros.<br>
{speed_kt} = 583.152<br>
{speed_kt:.0f} = 583<br>
Limits the output to a whole number<br>

{altitude_ft} = 49212.6<br>
{(altitude_ft//100)*100:.0f} = 49200<br>
Rounds the output to nearest 100th, and limits output to whole number<br>
