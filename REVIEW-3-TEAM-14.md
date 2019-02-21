## Below are the identified and prioritised objectives:-

1) Multiple bars bending

2) Low initial and operational cost

3) Semi automatic

4) Less efforts and fatigue

5) Portability

|Objectives|Weightage|
|----------|---------|
|Multiple bars bending|8|
|Low initial and operational cost|7|
|Semi automatic|5|
|Less efforts and fatigue|4|
|Portability|2|

***

## PUGH CHART

|Objectives|Weightage|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4|
|----------|---------|-------------|-------------|-------------|-------------|
|Multiple bar bending|8|0   |Datum    |0   |-     |
|Low initial and operational cost|7|++    |Datum   |+   |+    |
|Semi automatic|5|0    |Datum    |+   |0 |
|Less efforts and fatigue|4|0     |Datum   |+  |+   |
|Portability|2|+   |Datum  |++   |0   |
|+ Score|   | 16 |Datum|20|11  |
|- Score|  | 0 |Datum|0| 8 |
|Total|  |  16|Datum|20| 3|

The Best Concept selected is: Design Idea 3

## Justification:-

Design Idea No.1

|Objectives|Score given|Justification|
|----------|-----------|-------------|
|Multiple bars bending|8|The bar is bent by plate and multiple bars can be bent like in design 2.|
|Low initial and operational cost|7|We can construct this design in less cost.|
|Semi automatic|5|It is same as design 2|
|Less efforts and fatigue|4|As this machine is semi automatic,it does not requires much efforts to operate it.|   
|Portability|2|The design doesn't want much space and it is small than design 2.|

Design Idea No.2

|Objectives|Score given|Justification|
|----------|-----------|-------------|
|Multiple bars bending|8|Datum|
|Low initial and operational cost|7|Datum|
|Semi automatic|5|Datum|
|Less efforts and fatigue|4|Datum|
|Portability|2|Datum|


Design Idea No.3

|Objectives|Score given|Justification|
|----------|-----------|-------------|
|Multiple bars bending|8|The multiple bars are bent using gear mechanism which is as good as design 2.|
|Low initial and operational cost|7|This design is slightly costly but not as much as design 2.|
|Semi automatic|5|This design doesn't requires much manual operations.|
|Less efforts and fatigue|4|Special design and presence of stepper motor helps in reducing labour fatigue speacially for repeatative bending of bars.|
|Portability|2|It is compact and light weight.|


Design Idea No.4

|Objectives|Score given|Justification|
|----------|-----------|-------------|
|Multiple bars bending|8|It is difficult to bend multiple bars by this mechanism.|
|Low initial and operational cost|7|This design doesn't requires much money.|
|Semi automatic|5|It is semi automatic as design 2.|
|Less efforts and fatigue|4|It doesn't require much effort to operate it.|
|Portability|2|It is slightly bulky as design 2.|


***


![](https://user-images.githubusercontent.com/46952673/53155865-fec9d800-35e3-11e9-84a5-ee242468fc4d.png)



### Identified sub systems list:
|SI.NO|Sub System name|
|-----|---------------|
|1|Inserting the bars|
|2|Bending the bars according to inserted length|
|3|Number of bars to be bent|
|4|Dispensing the bars|

### Interaction details:
### Sub System 1


|    |Sub System 2|Sub System 3|Sub System 4|
|----|------------|------------|------------|
|Energy Interaction|No|No|No|
|Data Interaction|Yes|Yes|No|
|Material Interaction|Yes|Yes|Yes|
|Spatial Interaction|Yes|No|No|

Explanation:-In between sub system 1&2 for what length the bar should be bent is the data interaction.In between sub system 1&3,all depends on how many bars we insert. 




### Sub System 2
|    |Sub System 1|Sub System 3|Sub System 4|
|----|------------|------------|------------|
|Energy Interaction|No|No|No|
|Data Interaction|Yes|Yes|No|
|Material Interaction|Yes|No|No|
|Spatial Interaction|Yes|No|No|

Explanation:-

In between subsystem 2,1 and 3 there is data interaction i.e, the number of bars to be bent, and in between subs
system 2 and 1 there is material interaction i.e, the bars are passed through the system and in between subsystem 2 and 1 there is spatial interaction.




### Sub System 3
|    |Sub System 1|Sub System 2|Sub System 4|
|----|------------|------------|------------|
|Energy Interaction|Yes|No|No|
|Data Interaction|Yes|Yes|No|
|Material Interaction|Yes|Yes|No|
|Spatial Interaction|Yes|No|No|

Explanation:-In between subsystem 3 and 1 there is energy interaction, in between 
subsystem 3, 1 and 2 there is data interaction. In between subsystem 3, 1 and 2 there is material interaction and in between subsystem 3  and 1 there is spatial interaction.


### Sub System 4
|    |Sub System 1|Sub System 2|Sub System 3|
|----|------------|------------|------------|
|Energy Interaction|No|No|No|
|Data Interaction|No|No|No|
|Material Interaction|Yes|No|No|
|Spatial Interaction|No|No|No|

Explanation:-
In between sub system 1 and subsystem 2 there is material interaction .The bar(material) is transferred from the point of insertion  until  the bars are dispensed.







