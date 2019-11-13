One of the challenges of programming a differential swerve drive is understanding the interaction between the two motors. Powering both motors the same amount, in the same direction, results in module rotation. Applying powers in the opposite direction but of the same magnitude (ex. 1 and -1) results in module _translation_. However, we often want to do both at the same time, and we want to control the relative power being applied to each task. 

Please note: On this page, rotation will refer to _module_ (not robot) rotation and translation will refer to _module_ translation (sometimes referred to elsewhere as wheel rotation). 

There is a tradeoff between rotation and translation power- 100% rotation and 100% translation at the same time is not possible- but there are ways to get more of one without sacrificing the other. Consider the fact that applying powers of -0.5 and 0.5 causes the module to translate at 50% power, but applying powers of 0 and 1 causes the module to translate at 50% while also rotating at 50% power. 

To capture this relationship, I created a coordinate system that represents rotation power as the y-component and translation power as the x-component. The motors are represented by unit vectors 45 degrees above the x-axis (shown below). 

To get the motor powers needed to achieve a given rotation and translation vector, take the projection of the vector onto each of the motor vectors. The magnitudes of the motor powers will be equal to the magnitudes of these projections. The sign of the motor power will be determined by checking whether the projection points in the same or opposite direction as the motor unit vector (opposite = negative). 

![coordinate-system](https://user-images.githubusercontent.com/22358275/68720591-5e528400-0575-11ea-9520-833b10e642c4.JPG)

To see why this works, take the case of either pure rotation or pure translation. With pure rotation, a vector with an x-component of zero results in equal motor powers, both with the same sign. 

![pure-rotation](https://user-images.githubusercontent.com/22358275/68720707-c2754800-0575-11ea-8a6e-fb21b362fcf0.JPG)

With pure translation, a vector with a y-component of zero results in equal and opposite powers being applied to each motor.

![pure-translation](https://user-images.githubusercontent.com/22358275/68720708-c30dde80-0575-11ea-9517-44befe5c74b0.JPG)

If the magnitude of either of the projections exceeds the maximum motor power (usually 1), both projections will be scaled down proportionally. It is important to keep the ratio of their magnitudes constant, so the same ratio of rotation and translation results. 

![exceeds-max](https://user-images.githubusercontent.com/22358275/68720711-c739fc00-0575-11ea-84d0-ba081e2ae757.JPG)
![scale-down](https://user-images.githubusercontent.com/22358275/68720709-c4d7a200-0575-11ea-8f64-c6b83635d74f.JPG)