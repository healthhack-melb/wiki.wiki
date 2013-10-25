## Communicating breast cancer risk to the every day person

* Alison - Scientist
* Lucy - Data visualisation analyst
* Kathy - Developer, Designer, Analyst
* Rachel - Developer
* Yin - Developer, Data visualisation
* Zaf - Developer, Data Analyst
* Andrew - Analyst, Project management

# The Problem

Create a tool which provides a graph showing a patient's breast cancer risk taking into account their age, BMI, family history and genetic factors.

## MVP requirements

Take population risk from health website plus the following inputs:

* gender
* year of birth
* height
* weight (calculate BMI from these two)
* family history ( binary originally, has any first degree family member been diagnosed with breast cancer)

and calculate risk graph.  Other inputs can include:

* BrCA1
* BrCA2
* PRS percentiles / quartiles (low, med low, med high, high) (pull down 1-4)

Dependent upon risk various risk prevention strategies can be suggested. 

## Further challenges 

Family history (breast cancer)
* 1st degree, age of diagnosis, gender
* 2nd degree, age of diagnosis, gender

Family history (ovarian cancer)
* 1st degree, age of diagnosis
* 2nd degree, age of diagnosis

Ideal scenario: users can build a family tree listing all family members (grandparents, aunts, uncles, cousins, children and immediate family) who were diagnosed with breast cancer before the age of 55 or ovarian cancer before the age of 60.

Treatment: chemo prevention (Tamoxifen reduces risk by 40%)

# Calculations:

Basic: Age/population risk x family history risk x BMI risk
BRCA1 or BRCA2: BRCA x age/population risk x BMI risk
PRS: PRS risk x age/population risk x BMI risk

The Solution
-----------

Describe your solution.

Application/Relevance
-------

Describe how your project is saving the world.

Datasets
-------

Links to datasets used.


Links
-----

+ App @ http://healthhack.herokuapp.com/
+ Git @ https://github.com/rkstedman/healthhack
+ Wiki ... you're here! (https://github.com/healthhack-melb/wiki/wiki/BRisk)

Tech stack
------

+ dc.js - Dimensional Charting Javascript Library (http://nickqizhu.github.io/dc.js/)
+ Tech Y

Tradeoffs/analysis
-----

What went well, what would you have done better?

Future functionality
--------

What do you want to do next?
