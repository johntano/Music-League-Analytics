## Music League Analytics

### Background
Music League is a social music discovery game where participants compete by submitting songs that match a theme or prompt. Each round, players anonymously submit tracks based on a category such as "best road trip song" or "favorite one-hit wonder." After submissions close, participants listen to the playlist and vote on their favorite entries, earning points based on the rankings they receive.

The platform combines elements of music discovery, friendly competition, and social interaction, creating a rich dataset of player preferences, voting behavior, and musical tastes. Over time, leagues accumulate information about song submissions, genres, artists, scores, rankings, and participant interactions. This makes Music League an interesting domain for data analysis, offering opportunities to uncover trends, similarities between players, and patterns in voting behavior.

### Problem
While Music League provides scoreboards and round results, it offers limited analytical insight into the underlying dynamics of a league. Players can see who won a round, but they often cannot answer deeper questions such as:

Which participants have the most similar musical tastes?
Are there voting biases or consistent voting alliances?
Which genres, artists, or decades perform best in the league?
What characteristics are associated with high-scoring submissions?
How diverse are individual players' music selections?
Which players are music trendsetters versus crowd pleasers?

Without additional analysis, much of the value hidden within the league's historical data remains unexplored. Participants miss opportunities to better understand their own listening habits, discover league-wide trends, and gain insight into the social dynamics of the competition.

### Solution

This project addresses these limitations by collecting and analyzing Music League data using Python. The analytics pipeline transforms raw league information into actionable insights through data cleaning, aggregation, visualization, and statistical analysis.

The system examines player submissions, voting patterns, scores, artists, and historical performance to generate metrics and visualizations that reveal hidden trends within the league. Examples of insights include player similarity rankings, voting networks, submission success rates, and longitudinal trends across multiple rounds.

By turning league data into meaningful analytics, the project enhances the Music League experience, helping participants better understand their musical preferences, discover patterns in league behavior, and engage more deeply with the community through data-driven storytelling.

### Future Enhancements

Enclosed in this project file are spotify API connectivity capabilities. Since Music League is accessed through Spotify, each song submission has an associated Spotify link which can be used to call Spotify's API for additional information about a particular song. This will expand the insights provided in this project as the program will not be just limited to the data provided by Music League. The insights generated from this API is still a work in progress, but this program does contain the foundations for building the rest of this capability.

### Presentation

A slide deck was presented (in front of my friends) highlighting my key findings and you can find that here. (https://docs.google.com/presentation/d/1rD2N1BdKmymqeAyxIHeCwe_6vIlRa3SiW0QdOvhIvlM/edit?usp=sharing). Some data visualizations were provided as well such as an animiated leaderboard (https://public.flourish.studio/visualisation/23473148/) and an animated line chart of players' ranking histories (https://public.flourish.studio/visualisation/23473807/). In the slide deck is a matrix visualizing where votes were distributed. With voting being anonymus throughout the season, this visual mapped where every vote went so players can track who voted for them the most and who they voted for the most.
