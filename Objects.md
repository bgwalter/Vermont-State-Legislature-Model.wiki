![Objects](https://github.com/vpascow/Vermont-State-Legislature-Model/blob/master/wikiImages/objects.png)

# Object Class

(see `Object.h` and `Object.cpp`)

The object class is the class from which every other class is derived. It contains 3 attributes: opinion, uncertainty, and the opinion segment. 


## Opinion

An object's opinion is a floating point number that ranges from -1 to 1. It can be thought of as the object's politcal position, simplified to a left-right continium (for example, an opinion of -1 would represent the radical left, 1 would be extremist right, and 0 would be moderate). 


## Uncertainty

An object's uncertainty is another floating point number, but ranges from 0 to 1. It represents how confident one is of their opinion. The smaller one's uncertainty value, the more confident they are of their opinion. If someone has an uncertainty of 1, they can very easily be swayed to a completely different opinion. In other words, that person may be undecided on a certain topic and anyone talking to them will sway them to their side of the argument.


## Opinion Segment

Two numbers, both of which are floating numbers between -1 and 1. An object's opinion segment is calculated by subtracting the object's uncertainy from its opinion, while the second value is calculated by adding the two. This creates a 'bar' spreading equally left and right from the object's opinion.


Imagine a person has an opinion of -0.2 (green) and an uncertainty value of 0.3. Their opinion segment (blue) is then going to range from -0.5 to +0.1, shown in the image below. 

![Opinion](https://github.com/vpascow/Vermont-State-Legislature-Model/blob/master/wikiImages/opinion.png)          

For more detail on how interactions are handled, please refer to [Interaction on the Agents page](https://github.com/vpascow/Vermont-State-Legislature-Model/wiki/Agents-%28Committee-Members%29#interaction).