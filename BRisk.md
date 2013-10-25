## Communicating whole exome sequencing (WES) possibilities to the every day person

## Team

* Alison - Scientist, Product owner (Molecular Biologist & Genetics Doctor)
* Andrew - Analyst, PM (Balsamiq, JIRA, Confluence, Medicine)
* Anna - UX
* Jacinta - Developer, UI Designer (Perl, PHP, JS (JQuery))
* Kathy - Developer, Designer, Analyst (PHP, js, D3, Photoshop, Illustrator)
* Lawrence - Designer
* Lucy - Data visualisation analyst (SQL, Qliqview)
* Rachel - Developer (Node.js, D3)
* Yin - Developer, Data visualisation (js, PHP, C++, D3)
* Zaf - Developer, Data analyst (SQL, Android, js, Ruby)


# The Problem

Create a tool which assists a client to determine what their base risk for genetic issues from a full genetic test.


***


## Breast Cancer Background Reading

* Breast Cancer Background Info (http://canceraustralia.gov.au/affected-cancer/cancer-types/breast-cancer)
* Breast Cancer Risk Factors (http://canceraustralia.gov.au/affected-cancer/cancer-types/breast-cancer/your-risk/risk-factors)
* Existing Cancer Risk Calculator (http://canceraustralia.gov.au/affected-cancer/cancer-types/breast-cancer/your-risk/calculate)
* Evidence about Breast Cancer Risk Factors 2009(http://canceraustralia.gov.au/sites/default/files/publications/rfrw-breast-cancer-risk-factors-a-review-of-the-evidence_504af03f5c512.pdf)
* Breast Cancer in Australia Overview 2012 (http://www.aihw.gov.au/publication-detail/?id=10737423008)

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
* Incidence of Breast Cancer (http://www.aihw.gov.au/WorkArea/DownloadAsset.aspx?id=10737423059)
* Further datasets available (http://www.aihw.gov.au/publication-detail/?id=10737423008)


Links
-----
+ Web @ www.brisk.org.au (subject to change)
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


Day 1 Pics
--------
![Day 1 - Tasks](http://yconsult.com.au/healthhack2013/day1/Day1_Mission.jpeg)
![Day 1 - BRisk Team](http://yconsult.com.au/healthhack2013/day1/Day1_BRisk_Team.jpeg)
![Day 1 - Data Entry Form](http://yconsult.com.au/healthhack2013/day1/Day1_Data_entry_fields.jpeg)
![Day 1 - 1st Mockup](http://yconsult.com.au/healthhack2013/day1/Day1_Mockup_1.jpeg)
![Day 1 - Only 30mins left today plan of attack](http://yconsult.com.au/healthhack2013/day1/Day1_30mins_left_plan.jpeg)