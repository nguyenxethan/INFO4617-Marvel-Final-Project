# Final Project Proposal

**Ethan Nguyen**  
**INFO 4617**

## 1. Research Question

How does the production budget of the Marvel Cinematic Universe movies relate to their worldwide box office revenue from 2008 to 2025?

I've always been a huge fan of Marvel movies, so I wanted to choose a topic that I'm interested in while also exploring something that can be answered through web data. Over the years, Marvel has released movies with different budgets, characters, and levels of success. Some movies have become big box office hits, while others haven't performed as well financially. This made me wonder if spending more money on a movie leads to higher earnings or if having a bigger budget doesn't mean it'll be successful.

I wanted to explore this question because, as a fan, I usually pay more attention to the characters, storylines, and how much I enjoyed the movie rather than how much money it made. I think other Marvel fans and movie studios would find this interesting because it could show whether bigger budgets really lead to bigger box office earnings.

I expect that movies with larger budgets will make more money, especially major Avengers movies that bring multiple characters together. But I also think I will see smaller budget movies perform well. What would surprise me is if there was barely any relationship between budget and revenue because I've always assumed that bigger Marvel productions tend to attract more attention.

## 2. Data Sources and Methods

For this project, I plan to use The Movie Database (TMDB) to collect information about MCU movies. TMDB has an API that provides information about movie titles, release dates, production budgets, worldwide box office revenue, and ratings. I chose this source because it gives me access to most of the information I need without having to manually search for every movie.

I plan to use Python and the requests library to retrieve data from the TMDB API, which connects to what we've learned about APIs and JSON in class. I'm planning to focus on MCU movies released between 2008 and 2025, starting with Iron Man. This should give me a good number of movies to look at, specifically around 37 movies to compare. I'll collect each title, release year, budget, worldwide revenue, and average user rating.

Once I have all the data, I'll organize it into a dataset using pandas. I want to create a scatterplot comparing each movie's production budget with its worldwide revenue to see if there's a relationship between the two. I'll also calculate how much each movie earned compared to its budget and create a bar chart showing which movies had the highest revenue-to-budget ratios. I'm really looking forward to seeing whether the biggest Marvel movies are actually the most financially successful, relating to what was spent producing them.

## 3. Ethics and Feasibility

Since I'm using The Movie Database API, I want to make sure I'm collecting the information responsibly and following the platform's rules. Before collecting my data, I'll review TMDB's terms of use, API documentation, and robots.txt file. I'm not scraping the website directly, but I am using the API, so I'll follow access requirements and rate limits.

I don't expect privacy to be a major concern because my research focuses on movie information rather than individual people. Although TMDB includes information about actors and other people, I only plan to collect movie titles, release dates, budgets, revenues, and ratings. I won't collect anything personal.

One concern I have is that some movies might have missing or inaccurate budget and revenue information. Since my research depends on comparing these two, it could affect my results if it's incomplete. If that happens, I might focus on a smaller group of MCU movies, like the Avengers films. Overall, I think this project is doable and will be fun to go through with it.

## 4. Data Fields

The main fields I will use are:

- title
- release_date
- budget
- revenue
- vote_average

These will help me compare how much Marvel spends on each movie, how much money it earns, and how people rate it. With many movies, I can compare and contrast these variables to answer my research question.
