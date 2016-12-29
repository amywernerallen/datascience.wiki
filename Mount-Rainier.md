### Because I am obsessed

It's a well-known fact to most acquaintances in Seattle that I am indeed madly in love with **Mount Rainier**. To this end, I decided to do a small analytics project dedicated to him.

#### Is the mountain out?

There is a [twitter feed](https://twitter.com/IsMtRainierOut) that can answer that for you! Admittedly, the data set is small: using the twitteR package in R, I pulled in 587 tweets starting from April 2014 until now. Text scrubbing is easy: most of the tweets are "Yes!" or "No", with a picture of the mountain (or of just the clouds, if the mountain is not out).

#### What month are you most likely to see the mountain?

Yes, your friends are planning a trip to Seattle, and they *must* see Mount Rainier! What month should they head out west? For this question, I marked each time that the mountain was out with a 1, and each time the mountain was not out with a -1. Some days, the mountain was not out in the morning, but came out later in the day. So any day that had any indication of the mountain being out (even if he was away at some point) counts. 

Here is what that looks like:

<img src = "https://github.com/amywernerallen/datascience/blob/master/MountRainier/mountain_out.jpeg", width=800>

Next, I took the average of each of day (either a 1 or -1) per month. The output is visualized below. The take-away here: if the average for a particular month is 1, then you'd expect to see Mount Rainier *every day* of that month. If the average is -1, then you'd *never* expect to see Mount Rainier during that month. An average of 0 would be fifty-fifty. 

<img src = "https://github.com/amywernerallen/datascience/blob/master/MountRainier/chance_by_month.jpeg", width = 800>

So we can see here that October is a terrible month, whereas July is **great** for spotting the mountain. If we look by season, we can see that summer and spring are the best options, with winter being not great and fall being even worse (note here that there is significant data missing for summer 2015):

| Season        | Average       |
| ------------- |-------------:| 
| Spring        | -0.0196  |
| Summer     | -0.0326     |
| Fall | -0.3968      | 
| Winter | -0.1409     | 

#### Visitors at Mount Rainier

Who visits the mountain? For that information, I drew data from the [National Park Service](https://irma.nps.gov/Stats/Reports/Park/MORA). Here is a simple bar chart of visitor stats by year:

<img src = "https://github.com/amywernerallen/datascience/blob/master/MountRainier/visitors.jpeg", width = 800>

There is also **traffic reporting** for the number of vehicles that enter the various park entrances. I took a look at the total number of vehicles entering the park each month, averaged over the past eleven years. Here is what the visitor stats look like:

<img src = "https://github.com/amywernerallen/datascience/blob/master/MountRainier/visitors_monthly.jpeg", width = 800>
