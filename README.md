# Video Game Sales Performance Dashboard

## Project Overview
This project analyzed video game sales compiled from VGChartz data. The dataset originally had over 64,000 rows, displaying genre, publisher, console, region sales, critic score, release dates, and more. 

Sales comparisons were drawn between genres, publishers, consoles, regions, and release years. I also compared sales performance versus scores from critics in certain ranges.

The final workbook includes PivotTables, PivotCharts, the XLOOKUP function, the IFS formula, and calculated columns for analysis.

## Dashboard Preview
<img width="832" height="530" alt="dashboard" src="https://github.com/user-attachments/assets/addeeff1-1c40-41c5-8df7-99c1a00b8a10" />


## Excel Workbook and Dataset
Since the excel file was too large for GitHub, here is a download link to the excel workbook.

- [Download Excel Workbook (Google Drive)](https://docs.google.com/spreadsheets/d/1MkDtytgRwzYGGVMWI1qvxzCjJrs2f94U/edit?usp=sharing&ouid=101927416513176075782&rtpof=true&sd=true)

Sales values are measured in millions of copies.

- [VGChartz Video Game Sales 2024 Dataset (Kaggle)](https://www.kaggle.com/datasets/asaniczka/video-game-sales-2024?resource=download)

## Tools Used
- Microsoft Excel
- PivotTables
- PivotCharts
- XLOOKUP
- IFS formulas
- Calculated columns
- Dashboard design


## Data Cleaning
- Removed unnecessary columns
- Created a `Release_Year` column from release dates
```excel
=YEAR([@[release_date]])
```
- Created a `Sales_Tier` column to group games by sales level
```excel
=IFS([@[total_sales]]>=10,"Legendary Hit",[@[total_sales]]>=5,"Major Hit",[@[total_sales]]>=1,"Solid Seller",TRUE,"Niche Seller")
```
- Created a `Best_Region` column to identify each game’s strongest region
```excel
=XLOOKUP(MAX(Table24[@[na_sales]:[other_sales]]),Table24[@[na_sales]:[other_sales]],{"North America","Japan","PAL","Other"})
```
- Created a `Score_Group` column to group critic scores
```excel
=IFS([@[critic_score]]="","No Score",[@[critic_score]]>=9.5,"Masterpiece",[@[critic_score]]>=8.5,"Elite",[@[critic_score]]>=7,"Good",[@[critic_score]]>=5,"Average",TRUE,"Disaster")
```
- Used XLOOKUP to classify consoles into larger console brands
```excel
=IF([@console]="","Other Console",XLOOKUP([@console],'Lookup Table'!A:A,'Lookup Table'!B:B,"Other Console"))
```

## Dashboard Visuals
The dashboard includes:
- Top 10 genres by total sales
- Regional sales by top 10 genres
- Video game sales over time (1977-2018)
- Total sales by console brand
- Top 10 publishers by total sales
- Average sales by critic score group (rated games only)
- Games by sales tier

## Key Insights
- Sports, action, and shooter games are the top 3 genres and make a majority of video game total sales.
- North America is the strongest region overall in most of the total sales compared to other regions.
- According to the Video game sales over time (1977-2018) chart, video game sales peaked around 2007-2009. Video games released 2019+ were excluded in the graph due to some incomplete or missing data.
- PlayStation, Xbox, and Nintendo make up most of the video game sales at 95%. PC and other legacy consoles only make up 5%.
- Activision and Electronic Arts dominated the total sales compared to other publishers. 
- Critic scores greater than or equal to 9.5 are considered masterpieces. Video games that are considered a masterpiece have more average sales compared to other critic scores.
- A large quantity of games are considered niche, meaning they have less than 1 million sales. Legendary games have over 10+ million sales.
