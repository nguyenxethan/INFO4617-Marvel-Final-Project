# Marvel Cinematic Universe: Financial Success and Wikipedia Article Size

**Ethan Nguyen**  
**INFO 4617 – Final Project**

## Introduction

I've always been a huge fan of Marvel movies, so when I was coming up with ideas for my final project, I knew I wanted to do something related to Marvel. I wanted to choose a topic that I would actually enjoy researching instead of doing something just to complete the assignment. I've watched pretty much every MCU movie, but one thing I've never really paid attention to is how much money Marvel spends on its movies compared to how much money they make.

Over the years, Marvel has released movies that have made billions of dollars, while others haven't performed nearly as well. Even though these movies are part of the same cinematic universe, they all have different budgets, characters, storylines, and levels of success. This made me wonder whether spending more money on a movie actually leads to better financial results.

My original research question was going to focus on the relationship between production budgets and worldwide box office revenues. However, after receiving feedback on my proposal, I decided to include another data source to make my project more interesting. My professor suggested combining movie data from TMDB with information from Wikipedia. This gave me the idea of looking at whether the financial success of a movie relates to how much information is written about it online.

Whenever I want to learn more about a Marvel movie, whether it's about the cast, production, or something I missed while watching it, Wikipedia is usually one of the websites I come across. Some movies have extremely detailed articles, while others have noticeably less information. I wanted to see if there was a reason for this that could be explained through movie data.

## Research Question

My research question for this project is:

**How do production budgets and worldwide box office revenues of MCU movies released between 2008 and 2025 relate to their Wikipedia article sizes?**

I also wanted to look at movie ratings and see if there was any relationship between how much people enjoyed a movie and how much information was written about it.

Going into this project, I expected movies that made more money to have larger Wikipedia articles. For example, I immediately thought of Avengers: Infinity War and Avengers: Endgame because of how big those movies were. I remember how much hype there was surrounding both movies and how much people were talking about them before and after they came out.

I also expected movies with bigger production budgets to have larger articles because there would probably be more information about filming, actors, visual effects, and other things that went into making them.

At the same time, I didn't expect every movie to follow this pattern. There are Marvel movies that I personally enjoyed more than others, even though they didn't make nearly as much money. I was interested in seeing whether the data would reflect some of these differences.

## Data Sources

For this project, I used two different data sources, The Movie Database (TMDB) and Wikipedia. Both websites have APIs that allowed me to collect the information I needed using Python.

### The Movie Database (TMDB)

The first source I used was [The Movie Database](https://www.themoviedb.org/). TMDB is a website that contains information about movies and television shows. I chose this source because it already had most of the information I was looking for, which saved me from having to manually search for the budget and revenue of every Marvel movie.

The information I collected from TMDB included:

- Movie title
- Release date
- Production budget
- Worldwide box office revenue
- Average user rating

I decided to focus on the 37 MCU movies released between 2008 and 2025, starting with Iron Man and ending with The Fantastic Four: First Steps.

I wanted to include movies from all the different MCU phases instead of only focusing on popular movies like the Avengers. I felt like only looking at the biggest Marvel movies wouldn't give me a good representation of how differently these movies perform.

Using TMDB also connected to what we've learned throughout the semester about APIs and JSON. Instead of going through different websites and copying information into a spreadsheet, I was able to collect everything through Python and organize it into a dataset.

### Wikipedia

The second source I used was the [Wikipedia API](https://en.wikipedia.org/w/api.php). From Wikipedia, I collected the article title and article size for each movie.

The article size is measured in bytes. For this project, I used it as a way to compare how much content exists on each movie's Wikipedia page.

One thing I want to point out is that having a larger Wikipedia article doesn't necessarily mean that a movie is more popular. Article size doesn't tell me how many people visited the page or how many people were interested in the movie. It only tells me the size of the content on the page.

Even though it isn't a perfect way to measure popularity, I still thought it would be interesting to see if movies that made more money also had more information written about them.

## Data Collection Process

I worked on this project using Python in a Jupyter notebook. Some of the main libraries I used were requests, pandas, matplotlib, and seaborn.

A lot of what I did throughout this project was similar to things we've worked on in class, especially making API requests, working with JSON, and organizing information into DataFrames.

### Collecting Data from TMDB

Before trying to collect information for all 37 movies, I started by testing the API with Iron Man. I figured it would be easier to make sure everything worked with one movie before trying to collect an entire dataset.

After making my first request, I received a status code of 200, which meant the request was successful. I was then able to access the information I needed from the JSON response.

For Iron Man, I collected a production budget of $140 million, worldwide revenue of around $585 million, and a rating of 7.668.

Once I knew everything was working, I created a list of the TMDB movie IDs for the 37 movies. I organized them by MCU phase because it made it easier for me to keep track of which movies I had included.

I then used a for loop to go through each movie ID and collect the information. Instead of writing a separate request for every movie, the loop allowed me to repeat the same process for all of them.

After collecting everything, I used pandas to create a DataFrame. My dataset had 37 rows and five columns. I also checked for missing values because I wanted to make sure I had all the information before moving on to Wikipedia.

Luckily, there weren't any missing values in my TMDB dataset, so I didn't have to remove any movies from my analysis.

### Collecting Data from Wikipedia

Collecting data from Wikipedia was probably the part of the project that gave me the most trouble.

Similar to what I did with TMDB, I started by testing the API with Iron Man. I was able to retrieve its Wikipedia article, which had a size of 135,504 bytes at the time I collected the data.

One issue I ran into was that some movie titles weren't the same on TMDB and Wikipedia. For example, Iron Man could refer to the actual superhero instead of the movie. The Wikipedia article I needed was specifically called Iron Man (2008 film).

There were other movies where I had to deal with the same issue, such as Thor, Black Panther, Doctor Strange, and The Avengers.

To fix this, I created a dictionary that matched certain movie titles from TMDB with their correct Wikipedia article titles. This was important because I didn't want to accidentally collect information about a character instead of the actual movie.

Another problem I ran into was receiving a 429 error from the Wikipedia API. At first, I was trying to make individual requests for every movie, but I was making too many requests.

I ended up changing my approach by requesting information for all 37 Wikipedia articles together instead of making 37 separate requests. After making this change, I received a successful response and was able to collect the article sizes.

This part took me longer than I originally expected. I thought collecting Wikipedia data would be just as straightforward as collecting TMDB data, but that wasn't really the case.

### Combining the Data

Once I had information from both sources, I needed to combine everything into one dataset.

I had to make sure that each Wikipedia article size was connected to the correct movie. Since the information from Wikipedia wasn't necessarily returned in the same order as my original dataset, I couldn't just add the article sizes based on their positions.

Instead, I matched the information using the article titles and accounted for redirects and differences in how the titles were written.

My final dataset contained 37 rows and seven columns, with no missing values. I was happy that I was able to keep all 37 movies because one of my concerns in my original proposal was that I might not be able to collect enough information for every movie.

I also saved the combined dataset as a CSV file so that the information could be used again without having to collect everything from the APIs.

## Data Analysis and Visualizations

I created four visualizations in my notebook, but for my presentation, I decided to focus on two of them. These were my scatterplot comparing box office revenue with Wikipedia article size and my correlation heatmap.

I felt like these two visualizations answered my research question the best. The scatterplot allowed me to see how individual movies compared to each other, while the heatmap allowed me to look at the relationships between all my numerical variables.

### Visualization 1: Box Office Revenue vs. Wikipedia Article Size

My first visualization was a scatterplot comparing worldwide box office revenue with Wikipedia article size.

The x-axis represents how much money each movie made worldwide, while the y-axis represents the size of its Wikipedia article. Each point on the scatterplot represents one Marvel movie.

I expected the points to generally move upward as box office revenue increased. While there was somewhat of a positive relationship, it wasn't as strong as I originally thought it would be.

One of the movies that stood out to me was Avengers: Endgame. Considering how much money Endgame made and how big of a movie it was for Marvel fans, I expected it to have one of the largest Wikipedia articles.

However, Black Panther had a much larger Wikipedia article even though it made considerably less money than Endgame.

This actually made sense to me when I started thinking about Black Panther outside of just being a Marvel movie. It was a movie that received a lot of attention for its representation and cultural impact. There was a lot more to discuss about the movie besides its storyline and box office performance.

I can't prove that its cultural impact is the reason for its larger article, but I think it's an interesting possibility.

Another movie that surprised me was Black Widow. It didn't make nearly as much money as some of the other Marvel movies, but it still had a relatively large Wikipedia article.

Black Widow came out during the COVID-19 pandemic, which was a completely different situation compared to when movies like Endgame were released. There were also different circumstances surrounding its release. These are things that could contribute to how much information is written about the movie without necessarily contributing to its box office revenue.

There were also movies that followed my original expectations. For example, Deadpool & Wolverine made a lot of money and had a large Wikipedia article, while The Marvels made significantly less money and had a smaller article.

What I found interesting about this visualization was that even though all these movies belong to the same cinematic universe, there are still so many differences between them.

If someone asked me before this project which Marvel movies would have the largest Wikipedia articles, I probably would've just listed the highest-grossing movies. After looking at the scatterplot, I realized that wouldn't necessarily be accurate.

Overall, my first visualization somewhat supported my hypothesis, but there were enough exceptions to show that box office revenue isn't the only thing related to Wikipedia article size.

### Visualization 2: Correlation Heatmap

My last visualization was a correlation heatmap comparing production budget, worldwide box office revenue, average user rating, and Wikipedia article size.

I wanted to include this visualization because I was curious about which variable had the strongest relationship with article size.

The scatterplot only compared two variables, so the heatmap gave me a better overall understanding of my dataset.

These were the three correlations I mainly focused on:

Production budget and Wikipedia article size, average user rating and Wikipedia article size, and box office revenue and Wikipedia article size. 

What surprised me the most was that production budget had the strongest correlation with Wikipedia article size out of the three variables.

I originally thought box office revenue would have the strongest relationship because I assumed movies that made more money would receive more attention. Instead, box office revenue had the weakest correlation out of the three.

One possible reason why production budget had a stronger relationship is that movies with bigger budgets might have more information available about how they were made. Bigger Marvel productions usually involve a lot of actors, visual effects, filming locations, and other things that could be written about on Wikipedia.

I also thought it was interesting that movie ratings had a stronger correlation with article size than box office revenue did.

As someone who watches a lot of Marvel movies, I don't necessarily think the amount of money a movie makes determines how good it is. There are movies that I personally really enjoyed that weren't as financially successful as others.

Movies that receive better ratings might also generate more conversations among fans. However, I would need more information to actually determine whether those conversations have anything to do with Wikipedia article sizes.

Even though all three correlations were positive, none of them were close to 1. This means that there is a relationship between these variables, but it isn't strong enough to fully explain why certain movies have larger Wikipedia articles.

I also have to consider that correlation doesn't mean causation. Just because production budget had the highest correlation doesn't mean spending more money directly causes a movie to have a larger Wikipedia article.

There are probably other factors that I didn't collect that could help explain these results.

## Challenges and Ethics

One of the biggest things I struggled with throughout this project was collecting information from two different sources and making sure everything matched correctly.

When I first proposed this project, I thought I was only going to work with TMDB. Adding Wikipedia made the project more challenging, especially when I ran into issues with the API and movie titles.

The 429 error was frustrating because I initially wasn't sure why I couldn't collect information for all the movies when my individual test worked. Once I changed how I was requesting the information, I was able to get everything working.

This made me realize that working with web data isn't always going to go exactly as planned. Even if the information is publicly available, there can still be restrictions on how it can be accessed.

For the ethical side of my project, I wasn't too concerned about privacy because I was collecting information about movies rather than individual people. I didn't collect any personal information about TMDB users or Wikipedia editors.

I also removed my personal TMDB API key before uploading my notebook to GitHub. Anyone who wants to run my notebook can obtain their own API key and follow the instructions in my README.

## Limitations and Future Research

There are a few limitations to my project that I think are important to acknowledge.

The biggest one is that Wikipedia article size doesn't directly tell me how popular a movie is. A movie could have a large article simply because there is a lot of information about its production, cast, or reception.

Wikipedia articles are also constantly changing. The article sizes I collected might not be the same if someone runs my notebook again in a few months.

Another thing I didn't really account for was when each movie was released. Iron Man came out in 2008, while some of the movies in my dataset came out in 2025. Older movies have had more time for people to contribute information to their Wikipedia pages. At the same time, newer movies might receive more attention because they're more relevant at the moment.

I also didn't adjust the budgets or box office revenues for inflation. Since my dataset covers movies released over a long period of time, comparing the financial information directly isn't always going to be completely fair.

Another limitation is that box office revenue doesn't necessarily represent profit. There are other expenses, such as marketing and distribution, that weren't included in my dataset.

If I had more time to continue this project, one thing I would want to look at is Wikipedia pageviews. I think it would be interesting to compare how many people actually visit each movie's Wikipedia article instead of only looking at its size.

I would also want to compare how much attention each movie received during its release. For example, looking at Wikipedia pageviews within the first month of each movie's release could make the comparison between older and newer movies more fair.

There are also other things I could look at, such as social media engagement, online discussions, and the popularity of individual Marvel characters.

## Conclusion

Overall, I was able to collect information from TMDB and Wikipedia for 37 Marvel movies released between 2008 and 2025 and use that information to answer my research question.

My results somewhat supported what I originally expected. Movies with bigger production budgets and higher box office revenues generally tended to have larger Wikipedia articles, but the relationships weren't as strong as I thought they would be.

The biggest takeaway for me was that production budget had a stronger relationship with Wikipedia article size than box office revenue did. I also didn't expect movie ratings to have a stronger relationship with article size than revenue.

As a Marvel fan, I thought it was interesting to look at these movies from a different perspective. Before this project, I probably would've assumed that the biggest box office hits would automatically have the most information written about them. However, my results showed that there is more to it than just how much money a movie makes.

I also enjoyed being able to connect something I'm interested in with what we've learned throughout the semester. I was able to work with APIs, JSON, pandas, and visualizations while also learning how to combine information from two different websites.

I'm glad I ended up adding Wikipedia to my original project because it gave me more to explore than just comparing budgets and revenues. Even though I ran into some issues throughout the process, I was able to work through them and come up with results that I found interesting.

## References

- [The Movie Database (TMDB)](https://www.themoviedb.org/) - Movie titles, release dates, production budgets, box office revenues, and ratings.
- [Wikipedia API](https://en.wikipedia.org/w/api.php) - Wikipedia article titles and article sizes for the 37 MCU movies.
- Final project Jupyter notebook and collected MCU movie dataset.

## AI Use Disclosure

Throughout this project, I used chat to help with debugging my code, troubleshooting API errors, and understanding certain parts of the data collection process. I reviewed the code, visualizations, and written analysis to make sure I understood the process and that everything accurately reflected my project.
