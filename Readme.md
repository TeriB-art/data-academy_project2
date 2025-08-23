# Power BI project - Data academy Engeto



## Theme

This project is about axial spondyloarthritides - a group of severe inflammatory diseases affecting the spine. The most famous diagnosis from this group is ankylosing spondylitis, which is strongly associated with the presence of HLA-B27. (HLA-B27 is part of the HLA system, which is strongly important for the immune system.) Some patients also have psoriasis (diagnosis of psoriatic arthritis). Not all patients can be diagnosed radiographically, so there are two other diagnoses - non-radiographic axial spondyloarthritis and psoriatic arthritis without radiographic axial changes. These four diagnoses are part of the data used in this project, but are not the only diagnoses in group of (axial) spondyloarthritides.



## Content

The project is mainly exploratory.
The homepage introduces the topic. Then there are three more pages presenting important facts about axial spondyloarthritides (specifically four diagnoses contained in data source). I have chosen three basic areas - main characteristics, symptoms and treatment, and disease status (how patients feel subjectively and objective assessment). The last two areas could be explored through various slicers (as the possible connection/influence of other factors is discussed in literature).



## Complementary information

Color theme: The main color chosen was blue, which is the color of The Assessment of SpondyloArthritis international Society and also used on the website of Institute of Rheumatology, Prague.



### Data set used

**Data source:** https://figshare.com/articles/dataset/AxSpA\_Dataset/25440484?file=45152497
The following article was used for explanation: Correlations among quality of life, spinal
mobility, and disease activity in early-treated axial spondyloarthritis: a single-center cross sectional study,
Khampaen et al. BMC Rheumatology   (2024) 8:54
https://doi.org/10.1186/s41927-024-00426-2

I am aware about quite low data number, but I haven't found better dataset for this topic.



### Data preparation

In Excel, I prepared the "modified" table versions, without personal data. At first, I imported all the data to see what I will use.
The presence or absence of some factors, was shown with 0 and 1. In columns used, I changed this to "yes" and "no", which makes it possible to show the percentage.
To present gender distribution, in the column "Male-sex", 1 was replaced by "man" and 0 by "woman".
I created a calculated table "Dg-list" containing the list of diagnosis shortcuts and full names (as "calculated" column). Another created tables are Symptoms and Treatment (by duplication of Demographic data and removing columns not needed), where the data is unpivoted.

In the table Demographic data, there is calculated column Obesity, used in slicers.
I removed tables, which are not used in the final project.



### Notes to creation

In each visual, I focused on clarity for readers. I either choose to describe data with legend (less categories, better graphic) or to use labels directly inside the visual.
According to project requirements, at least one measure has to be used. For this, I created measure of average age at the time of diagnosis and also the median of CRP levels in group of HLA positive patients (as the HLA system is important to immune system regulation and CRP is inflammation marker). The great difference in nr-AxSpA group seems interesting, but this could also be the result of small patient count.



The most difficult visual was presenting symptoms. The way to the final visual is a long story with creating new tables, measures but not using them, and getting to know some issues in Power BI. Finally I use the newly created table Symptoms, where data are unpivoted (to show "yes" and "no" category next to each other) and as percentage, then for simpler view I have chosen to show only the "yes" line).
In a similar way, I created the visual with medication. Sadly, it is not possible to incorporate measure into the graph in some simple way, showing how many patients do not use any medication.

