#Finding the "Least Worst" Neighborhood in NYC

We all know apartment hunting is hard in New York City. This is especially true for international students like me. I came to New York this May and needed to find a place settling down in a week before my course started. (That was the most miserable days. The only thing I knew about New York back then was it was the home of best bagels on the earth.) Even though I googled as much as I could, saw apartments in person and met landlords etc., it was never possible to get the whole picture of that neighborhood before I actually lived in.

People normally want to find a place with some common nice features: convenience, safe areas, bright rooms and so on, maybe because it is how agents always promote their objects. And surely landlords and agents want to rent out their apartment as soon as possible; it is unlikely they will tell you dark sides of that area. So should (foreign) renters accept information inequality as it is? Is there any way to know the drawbacks of that neighborhood before you sign the contract and pay the first month rent?   

In order to tackle this problem, let's change the fixed mindset of typical apartment hunting. In this project I propose a reverse way of apartment hunting - not finding a best place, but finding a less worse neighborhood, that is, the area with fewest types of 311 complaints that you care about. 

#Results
![map](https://github.com/spepechen/spepechen.github.io/blob/master/img/311.png)

#### Click [here](http://spepechen.github.io/work/311/311-complaints.html) to see interactive version and explore your neighborhood!

The above is the map of sampled complaints from [NYC’s 311 service data portal since 2010](https://nycopendata.socrata.com/Social-Services/311-Service-Requests-from-2010-to-Present/erm2-nwe9). I categorized those 200+ complaints into four and each corresponds to a different kind of people.  

* Noise (red dots) - Quiet people 
* Sanitation (blue dots) - Clean people 
* Traffic (yellow dots) - Car owners 
* Utilities (green dots) - Homebodies

#Methods
The challenge of this project is not mapping, for I get CartoDB, a tool of one-click happy mapping! (Reminder: If you are a student, don’t forget to get an educational account.) Instead, data processing and how to extract insights are the most difficult parts for a programming beginner like me. 

1) I downloaded the huge CSV (6 GB) from NYC’s OpenDate portal and use command line to get a quick peek of what I had. 2) Next, I used IPython notebook and Pandas to clean, filter, cluster and classify types of complaints. 

Code for [Step 1](https://github.com/spepechen/NYC_311_complaints/blob/master/01_extracting_subsets.ipynb)/ [Step2](https://github.com/spepechen/NYC_311_complaints/blob/master/02_categorization.ipynb)

Basically the whole process is like tree pruning- I cut off the those unwanted branches and transformed a tree into a desired shape. Here is the illustration of my analogy of data processing:  
![](http://i.imgur.com/i3e3Vx3.png)

After those tedious works (and hours of staring at massive and messy data cluelessly), I got a data set with columns containing geo information and it was ready for mapping. Because of the maximum storage of my CartoDB account, I randomly selected 10k rows and imported it to CartoDB. Bang! Here comes the [map](https://spe.cartodb.com/viz/877ec864-4ec9-11e5-aace-0e018d66dc29/public_map)! 

#Notes
The map is still very rough and may not directly address the issue I raise. I plan to keep working on it and I think my ultimate goal is to build an web application helping people find the best affordable rental places in NYC. So if you spot an error or want to leave a comment/ suggestion or simply say hi, shoot me an email! (spepe.chen@gmail.com) Thanks :) 
 