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

## Computational Methodologies

1. Encke’s formulation: Uses osculating orbit to integrate the difference between two-body acceleration and perturbed acceleration.
 
2. Cowell’s formulation: Uses perturbing acceleration factors for numerical integration using the equations of motion.
* Runge-Batta technique for the single-step method: Evaluates the system of equations at several intermediate steps similarly to fourth-order Taylor series.
* Adams-Bashforth-Moulton and Shampine-Gordon fourth-order method: Multi-step predictor-corrector methods.

3. General Perturbation Techniques: Uses analytical approximations of the satellite motion over a time interval with initial condition data.
* Lagrange Variation of Parameters (VOP): Uses the generalized Lagrange planetary equations of motion for non-linear integral systems and changing orbital parameters in the two-body equations.
* Gaussian Variation of Parameters (VOP): Shows the rate of change of the non-conservative forces expressed directly by the perturbing acceleration.

***

## Systems Tool Kit (STK)

What is STK?

### [STK-Level 1](https://help.agi.com/stk/index.htm#training/Day1Overview.htm%3FTocPath%3DTraining%7CLevel%25201%2520-%2520Beginner%2520Training%7C_____0)

There are 3 levels of Systems Tool Kit one can become certified in, level 1 covers the fundamental skills necessary to use the free version of STK. This certification level includes building basic scenarios, generating reports, and recording videos. Training at this level is necessary for orbit analysis for Ukpik-1.

A brief overview of L1: 
* Create a New Scenario
* Insert STK Objects; which includes ground sites, vehicles, and sensors
* Modify STK Objects; customizing object properties such as range constrains and orbits
* Compute Access; calculating object-to-object visibility, STK calculates the times an object can “see” another object based on properties and constraints
* Create Reports & Graphs
* Send Connect Commands; the connect module holds a library of string commands to read, understand, and build
* Make a Movie; to depict complex concepts/relationships which would be difficult to visualize using solely data

### [STK-Level 2](https://help.agi.com/stk/index.htm#training/Day1Overview.htm%3FTocPath%3DTraining%7CLevel%25201%2520-%2520Beginner%2520Training%7C_____0)

***

## Sun Angles and Sun Exposure

## Orbital Lifetime

## Ground Station Access

***
## CSA Webinar Notes (Orbit-related)

### Webinar 15

### Webinar
