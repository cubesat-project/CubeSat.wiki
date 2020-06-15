## Description of Mission Analysis

Satellite orbital lifecycle assessment serves to inform the satellite mission preparation, operational cycle, and post-operational analysis. Determining orbit parameters in Low Earth Orbit (LEO) and examining orbital perturbation factors for the decay of the satellite orbit ensures a greater accuracy of the predicted orbit and lifespan of the satellite. The orbit analysis and determination ensures the accurate tracking of the satellite, confirmed by observational data upon deployment.

## Background

Satellite orbit factors of consideration:
* Gravitational effect between the satellite orbiting body and the primary body

* Orbit perturbations:
* Gravitation effects of the non-uniform mass distribution of the Earth
* Atmospheric air drag in LEO
* Solar radiation pressure emitted as delayed infrared radiation (IR)
* Solar radiation emitted by albedo reflected from the Earth

## Keplerian Orbital Parameters
![](https://planetary.s3.amazonaws.com/assets/images/charts-diagrams/20140914_500px-Orbit1.png)

### Describes the _**size and shape**_ of orbit:
1. Semi-major axis (a)
2. Eccentricity (e)
### Describes the **_orientation_** of the orbit in space:
3. Inclination (i)
4. Right ascension of the ascending node (Ω)
5. Argument of perigee (ω)
### Describes the **_location of satellite_** within the orbit
6. True anomaly (v)

## Computational Methodologies

1. **Encke’s formulation:** Uses osculating orbit to integrate the difference between two-body acceleration and perturbed acceleration.
 
2. **Cowell’s formulation:** Uses perturbing acceleration factors for numerical integration using the equations of motion.
* _Runge-Batta technique for the single-step method:_ Evaluates the system of equations at several intermediate steps similarly to fourth-order Taylor series.
* _Adams-Bashforth-Moulton and Shampine-Gordon fourth-order method:_ Multi-step predictor-corrector methods.

3. **General Perturbation Techniques:** Uses analytical approximations of the satellite motion over a time interval with initial condition data.
* _Lagrange Variation of Parameters (VOP):_ Uses the generalized Lagrange planetary equations of motion for non-linear integral systems and changing orbital parameters in the two-body equations.
* _Gaussian Variation of Parameters (VOP):_ Shows the rate of change of the non-conservative forces expressed directly by the perturbing acceleration.

***

## Systems Tool Kit (STK)

What is STK?

### [STK-Level 1](https://help.agi.com/stk/index.htm#training/Day1Overview.htm%3FTocPath%3DTraining%7CLevel%25201%2520-%2520Beginner%2520Training%7C_____0)

There are 3 levels of Systems Tool Kit certification, level 1 covers the fundamental skills necessary to use the free version of STK. This includes building basic scenarios, generating reports, and recording videos. Training at this level is necessary for orbit analysis for Ukpik-1.

Tutorials included in L1 training: 
* Create a New Scenario
* Insert STK Objects; ground sites, vehicles, and sensors
* Modify STK Objects; to customize object properties such as range constrains and orbits
* Compute Access; to calculate object-to-object visibility
* Create Reports & Graphs
* Send Connect Commands; the connect module holds a library of string commands to read, understand, and build
* Make a Movie; to depict complex concepts/relationships which would otherwise be difficult to visualize

Screenshot from STK Version 10, including the object browser, 2D graphics window, 3D graphics window, and timeline view.
![](https://upload.wikimedia.org/wikipedia/commons/thumb/1/15/Systems_Tool_Kit_version_10_GUI_screenshot.jpg/1280px-Systems_Tool_Kit_version_10_GUI_screenshot.jpg)

### [STK-Level 2](https://help.agi.com/stk/index.htm#training/Day1Overview.htm%3FTocPath%3DTraining%7CLevel%25201%2520-%2520Beginner%2520Training%7C_____0)

***

## Sun Angles and Sun Exposure

## Orbital Lifetime

## Ground Station Access

***
## CSA Webinar Notes (Orbit-related)

### Webinar 15

### Webinar
