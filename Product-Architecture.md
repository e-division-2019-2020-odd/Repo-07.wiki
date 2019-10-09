## 1.Prioritised Objectives
1. Age
2. Cost Efficient
3. Safety
4. Use of standard parts
5. User Friendly

## 2. Assigning weights to the Objectives.
| SL.no | Objectives | Weightage |
|----|----|----|
| 1. | Age | 5 |
| 2. | Cost Efficient | 4 |
| 3. | Safety | 3 |
| 4. | Use of standard parts | 2 |
| 5. | User friendly | 3 |

### 3. PUGH Chart 

| OBJECTIVES | WEIGHTAGE | DESIGN IDEA 1 | DESIGN IDEA 2 | DESIGN IDEA 3 | DESIGN IDEA 4 |
| ---- | ---- | ---- | ---- | ---- | ---- | 
| Age | 5 | Datum | +(+5) | --(-10) | -(-5) |
| Cost Efficient | 4 | Datum | -(-4) | --(-4) | --(-8) |
| Safety | 3 | Datum | +(+3) | -(-3) | --(-9) |
| Use of standard parts | 2 | Datum | -(-2) | +(+4) | +(+2) |
| User friendly | 3 | Datum | ++(+9) | -(-3) | +(+3) |
| +Score |  | 0 | +17 | +4 | +5 |
| -Score |  | 0 | -6 | -20 | -22 | 
| Total Score |  | 0 | +11 | -16 | -17 |

The Best Concept selected is # DESIGN 2

### Justifications
## Design Idea 1
| Objective | Score given |  Justification  |
| ---- | ---- | ---- |
| Age | 0 | Datum |
|Cost Efficient | 0 | Datum |
| Safety | 0 | Datum |
| Use of Standard parts | 0 | Datum |
| User friendly | 0 | Datum |


## Design Idea 2
 | Objective | Score given | Justification |
 | ---- | ---- | ---- |
 | Age | +5 | This model is most attractive compared to others and the cameras used is helpful for vision|
 | Cost Efficient | -4 | Model is in the range of total cost |
 | Safety | +3 | Proper number of motors are used, so there is no chance of motor getting damaged hence its safe to use |
 | Use of standard parts | -2 | All the parts used are of standard quality and within the prescribed budget |
 | User friendly | +9 | As its a dunshee mechanism it consists of 3 links its easy to understand how does it works |    



## Design Idea 3
| Objective | Score given | Justification |
| ---- | ---- | ---- |
| Age | -10  | As the robot is not attractive to grab the attention of children |
| Cost Efficient | -4  | When compared to others the components used that is speakers are not in the budget and requires additional connection |
| Safety | -3  | As there are less motors used it will cause more heating and eventually controlling cannot be proper |
| Use of standard parts | +4  | As the IR sensor used here is  widely used  |
| User Friendly | -3  | As the mechanism chosen is difficult in understanding |


## Design Idea 4 
| Objective | Score given | Justification |
| ---- | ---- | ---- |
| Age | -5 |  As this design is not so appropriate foe children use and does not seem to be attractive |
| Cost Efficient | -8 | When compared to others this design has out crossed the budget because of expensive sound sensors |
| Safety | -9 | As usage of single motor will cause more heating which can cause great explosion which can be dangerous| 
| Use of standard parts | +2 | As use of sound sensors and battery housing is seen are widely used |
| User friendly | +3 | As the Klann mechanism used is more complex because of RRR type of linkages |

## Selected Design 
According to the PUGH Chart, Design 2 scores the highest and is the best among 4 designs hence Design 2 is selected.


## 5. CLUSTERING OF SUBSYSTEMS
![](https://github.com/e-division-2019-2020-odd/Repo-07/blob/master/clustering.png)

 
## 6. IDENTIFIED LIST OF SUBSYSTEMS 
1. Walking
2. Vision Control
3. Sensing Mechanism
4. Power

## 7.FUNCTION TREE VS COMPONENT HIERARCHY
![](https://github.com/e-division-2019-2020-odd/Repo-07/blob/master/Pics.png)


## 8.SUBSYSTEM INTERACTION DETAILS TABLE:

| | INTERACTION | Vision | Sensing | Power |
|----|----|----|----|----|
|  | Data |yes   |yes    |no    |
| Walking | Material|yes    |no   |no    | 
|  | Energy |no   |no    |no    |
|  | Spatial |yes   |yes    |yes    | 

as the walking & vision is controlled so data is exchanged between s2 & s3. materials are exchanged with s2. there is no energy transferred from s1 . there is space consumption between eye and body parts during movement

|   | INTERACTION | Walking | Sensing | Power |
|---|---|---|---|---|
|  | Data | Yes | Yes  | No |    
| Vision | Material | Yes | No  | No |
|   | Energy | No | No | No |   
|   | Spatial| Yes | Yes | Yes |

No exchange of energy is exchanged between subsystem 2. Data is exchanged as s1 and s2 are controlled through the microprocessor. As the parts are connected while movement so there is space consumption.


|  | INTERACTION | Walking | Vision | Power |
|---|---|---|---|---|
|   | Data |  Yes  | Yes   |  No  |
| Sensing | Material |  No  | No   | No   |
|  | Energy | No   | No   | Yes   |
|  | Spatial | Yes   | Yes   | No   |

As the sensing is controlled by Arduino Board, So there is data transferred to S1 and S2. There is no material exchanged between the subsystem. There is energy transferred between the S3 and S4. As the walking is connected to sensing. Hence space consumption can be seen.

|  | INTERACTION | Walking | Vision | Sensing |
|---|---|---|---|---|
|  | Data | Yes | Yes | Yes |
| Power | Material | No | No | No |
|  | Energy | Yes | Yes | Yes |    
|  | Spatial | Yes | No | No |

As there is a battery used at the basement there is transfer of power supply to all subsystems and also data is transferred. There is no material exchanged between the subsystems and waling is connected to battery so there is space consumption between S1
 

 




