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

___

## Findings 

### The Issue with Genre Labels
My first attempt at visualizing the genre data involved picking a handful of contrasting playlists and looking at how many of their songs had associated genre labels. I realized fairly quickly that I was only looking at a small portion of my collection and that the considerable differences in playlist size made comparing the raw numbers quite difficult. 

The graph below was developed using the percentage of entries with genre labels in each of the 45 exported playlists. I also wanted to retain the actual number of labelled songs alongside these percentages, given that two labelled songs out of two would appear just as complete as 100 out of 100, despite the considerable difference in the amount of information available to me. 

![Genre coverage across all playlists](All%20playlists%20-%20coverage.png)
One of the first things that stood out to me was how considerably the availablity of genre data differed between playlists. "WalkingsGoodForMyCardiovascular," for example, had no associated genre labels, whilst "CanadianaCalledSaidTheyWantTheirTougueBack"had only two labelled songs out of 53. 

This became an issue when trying to establish how genre specific some of my playlists were. If both of those two songs belonged to the same genre, it would be easy to give the impression that the entire playlist was centred around that genre, despite knowing very little about the 51 songs. 

I also found that, of the 399 distinct artist-name entries associated with at least two different labelled track URIs, 398 had exactly the same genre string across those tracks. This made me wonder whether I was actually comparing the genres of individual songs or the categorization of the artists themselves.

### How Similar Are the Songs Within My Playlists 

![Genre similarity across all playlist](All%20playlists%20-%20genre%20similarity.png)

Given how considerably my playlists differed in size, I wanted to find a way of comparing them without the larger playlists naturally accumulating more genre labels. An assisted comparison was made using repeated samples of ten labelled tracks from each eligible playlists. 

Some of the results were particularly interesting in relation to what I had written in my original playlist log. 

| Playlist | Genre Similarlity Score | 
| --- | ---: |
| Sebs | 0.449 |
| Honda Fit Speakers | 0.308 | 
| Monte | 0.221 |
| Longwindedness | 0.145 |
| Random Collection Sample | 0.024 |
| Three Carleton Playlists | approximately 0.02 each |

These scores measure the overlap between sets of genre labels. They should not be interpreted as percentages of songs belonging to the same genre. 

The Carleton playlists were particularly interesting to me. I'd originally described them in relation to different periods of my life at university. The fact that their similarlity scores were close those of a random sample from my collection suggests that genre had relatives little influence on how I grouped these songs together. 

Longwindeded was another intersting example. I had created this playlist around the idea of owning a bookshop, yet the songs had more genre similarlity than I might have in have initially expected.

### Relationships between playlists 

![Shared tracks across playlists](All%20playlists%20-%20overlap.png)

I also wanted to see how my playlists to one another through the songs they shared. Across the 45 exported playlists, there were 252 paris of playlists that shared at least one track URI. 

WolfCreekShenanigans and Monte shared 47 different track. On the other hand, my April playlist, which I had originally described as having evolved out of Carleton Pt4, shared no identical tracks with it. 

I found this part interesting. I'd established a relationship between those playlists in my log, yet that relationship couldn't be identified through the songs they contained. It may have been more to do with how the idea for one playlist came out of the other.

### Representing These Relationships 

![Network Threshold Experiment](Threshold%20experiment.png)

In trying to visualize these relationships, I experimented with limiting which connections appeared in the network. Applying an overlap threshold of 0.04 reduced the original 252 connections to 23 and left 19 playlists without any connections. 

This reminded me quite a bit of our GIS lab earlier in the semester, that I really enjoyed. In this sense a decision made to make something easier to visualize could also considerably change what someone takes away from it. 

### How Accurately Can I Describe My Own Categories? 

One of the smaller experiments I conducted concerned my playlist Epics. In my original log, I described the songs as usually being over five minutes long. 

Of the 15 songs in the playlist, 12 met that description. Two of the exceptions were Kate Bush songs, Wuthering Heights and Suspended in Gaffa. 

I had also described the playlist in relation to storytelling and changes within the music itself. Had I tried to recreate this playlist using a five minute filter like I said, I would have exxcluded songs that I considered appropriate for other reasons. 

This wasa fairly small example, though I think it says quite a lot about the difficulty of trying to represent my own categories through individual pieces of metadata. 

___

## Final Thoughts 

Going into this project, I was in how the categories I had created through my Spotify playlists differed from conventional music genres. Having gone through the data, I think relationship between the two is a little more complicated than I initally anticipated. 

Some of my playlists showed a considerable degree of genre similarity, even when genre wasn't something I had explicitly considered when making them. Others, particularly my Carleton playlists, were much more difficult to explain through the available genre data. A lot of what connects the song within those playlists has to do with my own experiences, something that would be incredibly difficult for someone else to establish from the exported data alone. 

I also found it interesting how difficult it was to translate some of my own descriptions into measurable criteria. Epics was probably the best example of this. Even when I thought I had established a fairly clear criterion for a playlist, there were exceptions that made perfect sense to me personally. 

one of my biggest takeways from this project concerns how much information can be lost when we turn something into data. I had over 5,000 track entries and a considerable amount of metadata to work with, yet there were still relationship between playlists that could only really explain through my orginal log. 

This has made me think a little differently about some of the archaeological exercise we've done throughout the semester. If someone were to encouter my Spotify without knowing anything about me, how much could they realistically establish about why these songs had been grouped together? They could identify patterns and relationships, though some of the reasons behind those relationships might never be apparent. 

I think there is something particularly interesting about applying archaeological methods to a collection that I created myself. During the project I was able to recognize some of the limitations of the data because I already knew something about the material I was working with. That isnt necessarily a luxury we have when dealing with archaeological material from the past 

---

[View my paradata](paradata.html)
