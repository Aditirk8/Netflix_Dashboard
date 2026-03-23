# Netflix Dashboard
## Description:
An interactive Tableau dashboard designed to analyze Netflix’s content library. It provides a macroscopic view of global distribution, genre trends, and content ratings, while allowing for microscopic exploration of individual movie and TV show metadata. This tool helps stakeholders understand content growth patterns and regional production hubs.

## Tech stack:
Tool: Tableau Desktop

Data Source: [Netflix Movies and TV Shows (Kaggle)](https://www.kaggle.com/datasets/edriendominickofina/netflix-titles)

File Formats: 

* .twbx: Packaged Tableau workbook containing the data and visualizations.

* .png: Static dashboard previews for documentation.

## Business Problem:
With thousands of titles available, Netflix needs to balance its library between original productions and licensed content while catering to diverse global audiences. The challenge is to identify which genres are oversaturated, which regions are emerging as content powerhouses, and how the ratio of Movies vs. TV Shows has shifted over time to inform future acquisition strategies.

## Goal of the Dashboard:
* The primary goal is to provide a 360-degree view of the Netflix catalog to:  
* Analyze the geographic distribution of content.
* Track the growth of content additions from 2008 to 2020.  
* Visualize the breakdown of content by age ratings and genres.  
* Enable a "Search & Discovery" feature for specific title details (Description, Cast, etc.). 

## Key Visuals:
* Geographic Heatmap: Uses a filled map to show total content production by country; darker shades indicate higher volume (e.g., USA and India).
* Area Chart (Growth over Time): Displays the cumulative count of Movies and TV Shows added per year, highlighting the surge in Netflix’s library expansion.
* Packed Bubbles (Distribution): A visual comparison of the total volume of Movies vs. TV Shows, showing a clear dominance of film content (68.42%).
* Horizontal Bar Chart (Top 10 Genres): Ranks genres by popularity, with Documentaries and Stand-Up Comedy leading the list.
* Rating Histogram: Breaks down the library into age-appropriateness categories (TV-MA, TV-14, etc.).
* Dynamic Information Pane: A filtered section that updates based on title selection to show the specific Description, Release Year, and Duration.

## Insights:
* Content Dominance: Movies comprise nearly 70% of the platform, but the area chart shows a significant uptick in TV Show additions in later years, suggesting a shift toward episodic content.
* Mature Audience Focus: The "TV-MA" rating is the most frequent, indicating that Netflix’s primary strategy targets adult demographics with mature themes.
* Genre Trends: Documentaries are the leading genre, reflecting Netflix's successful pivot into high-quality original investigative and nature storytelling.
* Regional Hubs: While the US remains the leader, the heatmap identifies significant production clusters in South Asia and Europe, justifying the need for localized content dubbing and subtitling.

## Demo of the dashboard:
https://github.com/Aditirk8/Netflix_Dashboard/blob/main/Snapshot_of_Netflix_dashboard.png


