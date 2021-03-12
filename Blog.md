# Blog

## 2021-03-12

I have finally settled on using a combination of a json-file and console interface for user input. Plenty of hours have been wasted on creating a user-interface at this point unfortunately

## 2021-03-10

Fixed a bug where the acceleration for the bat and gravitational acceleration for ball didn't account for timestep interval. This has caused values that previously gave reasonable result to behave strangely or all together stop working. Testing for the correctness of the new code has therefore been difficult.

## 2021-03-08

First demo gif:

![demo gif](https://github.com/GammaEpsilon/DD1354_Project/blob/master/img/DEMO_2021-03-08.gif)

TODO Write some more

## 2021-03-04

Fixed an nasty bug when calculating the angle the bat should have to hit the ball
Code went from
```py
def set_angle(self, cx, cy): # Doesn't work
    atan((cx-self.x)/(cy-self.y))
```
to
```py
def set_angle(self, cx, cy): # Does work
    try:
        self.angle = pi*int((cx-self.x)<0)-atan((cy-self.y)/(cx-self.x))
    except ZeroDivisionError:
        self.angle = -self.__sign__(cy-self.y)*(pi/2)
```

## 2021-03-02

Added bat initialisation in sim. The project-implementation seems less and less trivial for each passing day

## 2021-02-26 part two

Debugged the body classes. Started on simulation by creating the original arch

## 2021-02-26

Added classes for representing the bodies in the simulation. Haven't debugged them, so this migth backfire in the future

## 2021-02-24

Welcome to the DD1354 Project blog!

A [draft for the project specification](../blob/master/docs/ProjectSpecification.md) has now been created and an early concept image has been drawn.

![Concept image](https://github.com/GammaEpsilon/DD1354_Project/blob/master/img/Project.png)