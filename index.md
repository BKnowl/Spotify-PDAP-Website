# Welcome to my Project 
___

## Personal Digital Archaeology Project
Hist 3000 - Fall 2026 

___

## Contents 
- [Research Question](#research-question)
- [Data Collection Strategy](#data-collection-strategy)
- [Data Collection and Transformation](#data-collection-and-transformation)
- [Findings](#findings)
- [Final Thoughts](#final-thoughts)
- [Paradata](#paradata)

___

## Research Question
I've spent a considerable amount of time making Spotify playlists over the years, and one of the things i've noticed is that I have quite different reasons for making each of them. Some of my playlists are fairly genre specfic, whereas other have more to with a particular period in my life, something I was doing at the time, or a particular sound that I would struggle to put a name to, but felt the vibe. 

The playlists i've made throughout my time at Carleton are particularly interesting to me in this respect. There is a reason why I've grouped certain songs together, even if they might belong to different genres. 

What I wanted to explore through this project was how much of my own categorization of music could be understood through the genre labels provided in the spotify data. I was also interested in what the data might struggle to explain about the relationships between songs that I had established myself. 

For this project, I recorded information about 46 of my personal Spotify playlists, 45 of which were available in the exported data. By treating these playlists as a collection of digital material, I wanted to see what some of the methods we've explored throughout the course could tell me about something I've been creating and adding on to for years. 

___

## Data Collection Strategy 
I began by going through each of my Spotify playlists individually and documenting some basic information about them. I developed a recording sheet that allowed me to dot the name of each playlist, the number of songs in it and how long it was, why I orginally made it and what I consider to be the criteria for a song to belong. I also considered whether the purpose has changed over time, discussed if it evolved out of another playlist, and a few examples of artists found within them. 

I wanted to have this information written down before looking at any of the genre data. Given the nature of my research question, I thought it was important that my understanding of my own playlists wasn't influenced by the labels I would later encounter in the exported data. How I felt about my playlists may have been different than the data they truthfully represent. 

### Exporting the Spotify Data 
I used [Exportify](https://exportify.net/) to obtain a CSV file for each of my playlists. The export gave me access to 25 different variables, some of which I hadn't considered when developing my intial recording sheet. 

Some of the more relevant variables to my project were: 
- Track Name
- Artist Name
- Spotify track URI
- Genres
- Release date
- Date added to the playlist

I decided that my unit of collection would be a song within a given playlist. If a song appeared in multiple playlists, I wanted to retain each instance. I was particularly interested in what these shared songs might tell me about the relationships between playlists I had made for seemingly different purposes. 

There were ultimately two sets of information I could work with: my own observations and ideas about the playlists and the metadata through Exportify. Having both gave me a means of comparing how I understood my playlists with how the music within them had been categorized in the exported data. 

___

## Data Collection and Transformation 
Having exported my Spotify Data, I was left with 45 individual CSV files. There were a couple of discrepancies between what I had intially recorded and what Exportify gave me. My original log contained 46 playlists, with one titled "Rollo Tamasi" being the only playlist without a corresponding export. I dont really know why. The song counts for playlists titled "Da Jawn" and "Carletonish&Happenstance" also differed by one. 

### Combining the Data 
The 45 CSV files were combined into one table. Additional columns were introduced to indentify the original playlist, filename and row from which each entry came. This was particularly important given that I wanted to explore the relationships between individual playlists. 

The resulting dataset contatined: 

|Data|Total| 
|---|---:|
|Playlists Documented|46|
|Playlists Exported|45|
|Total Track Entries|5,032|
|Distinct Spotify track URIs|4,027|
|Entreies without a track URI|2|
|Entries without genre labels|1,448|

I decided to keep songs that appeared more than once throughout the collection. Had I removed these repeated entries, I would have lost the ability to explore how the same song had found its way into playlists I had made for potentially different reasons. 

### Issues with Genre Data 
Perhaps the biggest issue I encountered was that 28.8% of the entries had no associated genre labels. Given that my research question was centered around genres, this was quite a substanial amount of missing information. 

I could have gone through these songs and assigned genres myself to them, though I felt this would defeat part of the purpose of the project. I wanted to compare my own understanding of music with the categories already present in the data. Introducing my own genre lables would have influenced that comparison. 

I therefore retained the entries with missing genres and considered the availability of genre dat when comparing individual playlists. The original exports were also left unaltered so that the transformed data could always be traced back to its source. 

[View my paradata](paradata.html)
