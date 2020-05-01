# Welcome to the accServo wiki!
* For Arduino platform
* Depend on Servo.h

## Support 3-Mode
1. Normal Mode
2. Constant velocity(CV) mode
3. Constant acceleration(CA) mode

## Operating principle
1. For Normal mode
    Just wrap-up Servo.h
* Support attach(pin,min,max)
* setPosition(float deg)
* float degree will calculate to microseconds in this library for more precision.
2. CV Mode
* Activated  when maximum velocity > 0. (set by ser.setMaxVel(float vel))
* Servo will move to set position with constant velocity (using setPosition(float deg))
* Check if motion complete using ser.isFinish()
* use ser.update() in repeated loop to update servo position
* ser.stop() for stop movement
* User can set new position while motion not finished.
2. CA Mode
<img src=https://user-images.githubusercontent.com/20480243/80769049-4055fb80-8b76-11ea-9165-7f88ce69fcbb.png width="40%">

* Activate by  maximum velocity > 0 and maximum acceleration > 0 (set by ser.setMaxAcc(float acc);)
* make sure that vel >= 0 and acc >= 0 (no protection in library)
* if distance too short motion velocity will not reach v_max and become  triangular profile.
