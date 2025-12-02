[![Back to Hub](https://img.shields.io/badge/⬅️%20Back%20to%20Hub-2962FF?style=for-the-badge)](https://github.com/younghhk/NCI)


# NHANES Quick Guide

## What is NHANES?
The National Health and Nutrition Examination Survey (NHANES) is a nationwide program conducted by the National Center for Health Statistics (NCHS), which is part of the Centers for Disease Control and Prevention (CDC).  
NHANES collects detailed information on the health and nutritional status of the United States population through in-home interviews and physical examinations performed in Mobile Examination Centers (MECs).  
Each survey cycle spans two years and is designed to produce nationally representative estimates.

## NHANES website
https://wwwn.cdc.gov/nchs/nhanes

## Main data categories
- Demographics Data  
- Dietary Data  
- Examination (MEC) Data  
- Laboratory Data  
- Questionnaire Data  
- Limited Access Data (restricted files requiring special approval)

## Example: DEMO_J.xpt
DEMO_J.xpt is the demographics file for the 2017–2018 NHANES cycle.  
The `.xpt` extension indicates a SAS transport file that can be read in R, Python, or SAS.

NHANES uses letter suffixes to identify cycles:
- G = 2011–2012  
- H = 2013–2014  
- I = 2015–2016  
- J = 2017–2018  
- K = 2019–2020  

## Combining multiple cycles
Each NHANES cycle covers two years.  
When combining cycles, divide the sample weight by the number of cycles combined.

Example for three cycles:
`new_weight = WTMEC2YR / 3`

## Choosing the correct weight
Interview weight: WTINT2YR  
Exam (MEC) weight: WTMEC2YR  

Rule: use the weight for the smallest sample in the analysis.  
If any MEC exam data are included, use **WTMEC2YR**, even when interview variables are also used.

Reference: https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2021/DataFiles/MCQ_L.htm?

## Missing imputation for NHANES
For multiple imputation methods tailored to NHANES and other complex survey data, see *[Imputation in NHANES](https://ehsanx.github.io/EpiMethods/missingdata2.html)* (a tutorial by Dr. M. Ehsan Karim).







