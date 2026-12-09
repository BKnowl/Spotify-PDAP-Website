## Personal Digital Archaeology Project

An exploration of personal music categorization through Spotify Playlists

Hist 3000 - Fall 2026 

___

## Contents 
- [Research Question](#research-question)
- [Data Collection Strategy](#data-collection-strategy)
- [Data Collection and Transformation](#data-collection-and-transformation)
- [Findings](#findings)
- [Final Thoughts](#final-thoughts)
- [Supporting Documentation](#supporting-documentation)
- [View My Paradata](#view-my-paradata)

___

## Research Question
### How do the categories I create through my spotify playlists differ from conventional music genres

I've spent a considerable amount of time making Spotify playlists over the years, and one of the things i've noticed is that I have quite different reasons for making each of them. Some of my playlists are fairly genre specfic, whereas others have more to with a particular period in my life, something I was doing at the time, or a particular sound that I would struggle to put a name to, but felt the vibe. 

The playlists i've made throughout my time at Carleton are particularly interesting to me in this respect. There is a reason why I've grouped certain songs together, even if they might belong to different genres. 

What I wanted to explore through this project was how much of my own categorization of music could be understood through the genre labels provided in the spotify data. I was also interested in what the data might struggle to explain about the relationships between songs that I had established myself. 

For this project, I recorded information about 46 of my personal Spotify playlists, 45 of which were available in the exported data. By treating these playlists as a collection of digital material, I wanted to see what some of the methods we've explored throughout the course could tell me about something I've been creating and adding on to for years. 

___

## Data Collection Strategy 
I began by going through each of my Spotify playlists individually and documenting some basic information about them. I developed a recording sheet where I would jot the name of each playlist, the number of songs in it, its duration, why I orginally made it and what I consider to be the criteria for a song to belong. I also considered whether the purpose has changed over time, discussed if it evolved out of another playlist, and a few examples of artists found within them. 

I wanted to have this information written down before looking at any of the genre data. Given the nature of my research question, I thought it was important that my understanding of my own playlists wasn't influenced by the labels I would later encounter in the exported data. Part of what I wanted to uncover was where these two accounts of my playlist might differ, so it made sense to establish my own understanding of them first. 

### Exporting the Spotify Data 
I used [Exportify](https://exportify.net/) to obtain a CSV file for each of my playlists. The export gave me access to 25 different variables, some of which I hadn't considered when developing my intial recording sheet. 

Some of the more relevant variables to my project were: 
- Track Name
- Artist Name
- Spotify track URI (an identifier associated with an individual spotify track)
- Genres
- Release date
- Date added to the playlist

I decided that my unit of collection would be a song within a given playlist. If a song appeared in multiple playlists, I wanted to retain each instance. I was particularly interested in what these shared songs might tell me about the relationships between playlists I had made for seemingly different purposes. 

At this point I had two sets of information I could work with: my own observations and ideas about the playlists and the metadata through Exportify. I could now begin comparing the descriptions I'd written with the genre based labels associated with the songs themselves. 
___

## Data Collection and Transformation 
Having exported my Spotify Data, I was left with 45 individual CSV files. There were a couple of discrepancies between what I had intially recorded and what Exportify gave me. My original log contained 46 playlists, with one titled "Rollo Tamasi" being the only playlist without a corresponding export. I'm still not entirely sure why this happened. The song counts for playlists titled "Da Jawn" and "Carletonish&Happenstance" also differed by one. 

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

Each entry in the combined table therefore represents a song within a particular playlist. This gave me a means of working with my collection as a whole whilst still being able to indentify which playlist each song belonged to.  

### Issues with Genre Data 
Perhaps the biggest issue I encountered was that 28.8% of the entries had no associated genre labels. Given that my research question was centered around genres, this was quite a substanial amount of missing information. 

I could have gone through these songs and assigned genres myself to them, though I felt this would defeat part of the purpose of the project. I wanted to compare my own understanding of music with the categories already present in the data. Introducing my own genre lables would have influenced that comparison. 

I ended up keeping the entries with missing genres. Before I could begin comparing playlists, however, I needed to establish how much genre information was actually available for each of them. I also kept the original exports unaltered so that I would always have something to refer back to. 

___

## Findings 

### The Issue with Genre Labels
My first attempt at visualizing the genre data involved picking a handful of contrasting playlists and looking at how many of their songs had associated genre labels. I realized fairly quickly I was only looking at a small portion of my collection and that comparing the raw numbers was quite difficult because of the differences in playlist size. 

I ended up looking at the percentage of entries with genre labels across all 45 exported playlists. I chose a horizontal bar graph largely because of the number of playlists I was working with and the length of some of their names. The length of each bar indicates the proportion of the playlist with available genre information. 

I also wanted to retain the actual number of labelled songs alongside these percentages. Two labelled songs out of two would appear just as complete as 100 out of 100, despite the considerable difference in the amount of information I'd have to work with. 

[![Genre coverage across all playlists](All%20playlists%20-%20coverage.png)](All%20playlists%20-%20coverage.png)
*Click Graph to Enlarge it*

One of the first things that stood out to me was how considerably the availablity of genre data differed between playlists. "WalkingsGoodForMyCardiovascular," for example, had no associated genre labels, whilst "CanadianaCalledSaidTheyWantTheirTougueBack"had only two labelled songs out of 53. 

The problem with this was that if both of those songs belonged to the same genre, I could give the impression that the entire playlist was centered around that genre, despite having no genre information for the other 51 songs. Even if a playlist appeared to have a high degree of genre similarity later in the project, I'd need to come back to this graph and consider how representative the available labels actually were. 

Another thing I noticed when looking through the genre data was that, of the 399 distinct artist name entries associated with at least two different labelled track URIs, 398 had exactly the same genre labels across those tracks. That's nearly 100%. It made me wonder whether the genres available to me had more to do with the categorization of the artists themselves than the individual songs. 

This made me reconsider what I was actually comparing. I might have two songs by the same artist in completely different playlists for completely different reasons, yet the genre data could describe both songs in the exact same way. Some of the differences in sound or feeling that I picked up on when making my playlists might never appear in the genre data. This was something I needed to keep in mind when moving forward. 

### How Similar Are the Songs Within My Playlists 

[![Genre similarity across all playlist](All%20playlists%20-%20genre%20similarity.png)](All%20playlists%20-%20genre%20similarity.png)
*Click Graph to Enlarge it*

Given how considerably my playlists differed in size, I wanted to find a way of comparing them without the larger playlists naturally accumulating more genre labels. An assisted comparison was made using repeated samples of ten labelled tracks from each eligible playlists, with the test being repeated 400 times. 

I chose to represent these results through another bar graph so I could quite easily compare and rank the playlists according to their genre similarity. A higher score indicates a greater degree of overlap between the genre labels of songs within a playlist. I also included the result of a random sample from my wider collection, as I wanted something to compare these scores against. Without that comparison, I wouldn't have had much of an idea as to what constituted a particularly high or low score in the context of my own collection. 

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

The three Carleton playlists were intriguingly to me. I'd orginally described them in relation to different periods in my life at university, and all three produced genre similarity scores close to that of a random sample from my collection. Despite having quite specific reasons for grouping these songs together, there was very little to distinguish their genre similarity from songs selected at random. The relationship between the songs might therefore make far more sense to someone who knew something about my time at Carleton than someone working solely with the genre data. 

Longwindeded was another intersting example. I had created this playlist around the idea of owning a bookshop, yet its genre similarity score was higher than those of the Carleton playlists. Even though I'd described both in fairly personal terms, there seems to be a greater degree of musical similarlity behind what I imagine a bookshop sounding like. This made me think about the extent to which genre might influence some of the categories I create for myself without always being consicous of it. 

There was also considerable difference between the playlists at the top of the graph and the random collection sample. Honda Fit Speakers and Monte also scored considerably higher. Looking at the results as a whole, there doesn't seem to be one particular relationship between my playlists and conventional genres. Genre appears to account for the composition of some of my playlists far better than others. 

### Relationships between playlists 
The idea for this graph came largely from the historical cemetary network exercise we did earlier in the semester. I wanted to see whether similar relationships could be established between my Spotify playlists through the songs they shared. 

The heatmap lists all 45 exported playlists along both axes, with each square representing the relationship between two playlists. The overlap was calculated by dividing the number of unique tracks shared between two playlists by the total number of unique tracks contained between them. A score of zero indicated that they have no identical tracks. 

I liked the idea of representing these relationships through a heatmap because every playlist would remain visible, including those that had very little or nothing in common with the rest of my collection. 

[![Shared tracks across playlists](All%20playlists%20-%20overlap.png)](All%20playlists%20-%20overlap.png)
*Click Graph to Enlarge it*

Across the 45 exported playlists, I found 252 paris of playlists that shared at least one track URI. There were 990 possible pairings, meaning that roughly a quarter of them contained at least one identical track. Although I'd created these playlists as invidual collections of music, there was evidently a fair amount of crossover between some of them. 

WolfCreekShenanigans and Monte shared 47 different track. On the other hand, my April playlist, which I had originally described as having evolved out of Carleton Pt4, shared no identical tracks with it. 

Had someone else been looking at my collection using this method, there would have been very little reason for them to probably establish a connection between April and Carleton Pt4. yet in my original log, I'd described one as having evolved out of the other. This relationship had more to do with the idea how one playlist came out of the other. It made me think about the sorts of relationships that might exist between archaeological collections which couldn't necessarily be established by looking for similarities in their contents. 

### Representing These Relationships 
Having looked at the relationships, I became interested in how I might go about representing tnem through a network. One of the issues with including every connection was that playlists sharing only one or two songs could make the network quite cluttered. 

The graph below explores what happens when different minimum overlap values are introduced. As the value increases, weaker connections are removed and some playlists become completely isolated. I wanted to visualize this process because I was interested in how much of the original information I might end up sacrificing in an attempt to produce something easier to interpret. 

[![Network Threshold Experiment](Threshold%20experiment.png)](Threshold%20experiment.png)
*Click Graph to Enlarge it*

Adding an overlap threshold of 0.04 meant that two playlists had to share at least 4% of their combined unqiue tracks for a connection to appear. This reduced the original 252 connections to just 23 and left 19 of my 45 playlists without visible connections. Roughly 91& of the original connections had disappeared from the representation through the introduction of this single value. 

This reminded me quite a bit of our GIS lab earlier in the semester, most notably when we were working with buffers. Changing the size of a buffer influenced which archaeological sites appeared within it, much like changing the threshold influenced which relationships appeared in my network. Someone looking at the resulting network might assume that some of my playlists had absolutely nothing in common with one another. In reality, some of those connections existed in the original data and had disappeared becuase of a decision I'd made about how to represent it. 

### How Accurately Can I Describe My Own Categories? 

One of the smaller experiments I conducted concerned my playlist Epics. In my original log, I described the songs as usually being over five minutes long. 

Of the 15 songs in the playlist, 12 met that description. Two of the exceptions were Kate Bush songs, Wuthering Heights and Suspended in Gaffa. 

I had also described the playlist in relation to storytelling and changes within the music itself. Had I tried to recreate this playlist using a five minute filter like I said, I would have excluded songs that I considered appropriate for other reasons. The duration of a song was evidently something I took into consideration, though it wasn't really a strict requirement for belonging to the playlist. 

___

## Final Thoughts 

Going into this project, I was in to how the categories I had created through my Spotify playlists differed from conventional music genres. Having gone through the data, I think genre accounts for some of the categories I've created for myself quite well, though it struggles to explain why i've grouped songs together in others. 

Some of my playlists showed a considerable degree of genre similarity, even when genre wasn't something I had explicitly considered when making them. Others, particularly my Carleton playlists, were much more difficult to explain through the available genre data. A lot of what connects the song within those playlists has to do with my own experiences, something that would be incredibly difficult for someone else to establish from the exported data alone. 

Something else I underestimated was how flexible the criteria I'd established for my playlists actually were. Even when I thought I'd given a fairly clear description of what constituted a particular category, there were exceptions that made perfect sense to me personally. I think I'd struggle to recreate some of my own playlists using the data alone. 

One of my biggest takeways from this project concerns how much information can be lost when we turn something into data. I had over 5,000 track entries and a considerable amount of metadata to work with, yet there were still relationship between playlists that could only really explain through my orginal log. Having more information about the individual songs didn't necessarily give me a better understanding of why they'd been grouped together. 

This has made me think a little differently about some of the archaeological exercise we've done throughout the semester. If someone were to encouter my Spotify without knowing anything about me, how much could they realistically establish about why these songs had been grouped together? They could identify patterns and relationships, though some of the reasons behind those relationships might never be apparent. 

I think there is something particularly interesting about applying archaeological methods to a collection that I created myself. Throughout the project I was able to recognize some of the limitations of the data becuase I already knew something about the material I was working with.

---
## Supporting Documentation

I more so used obsidian throughout this project (as i'm fairly used to the program, utilizing it throughout my degree for notetaking and research) to work through my ideas, and document some of the issues I encountered and explore relationships between playlists, notably through graph view. 

The vault contains my research notes, original playlist descriptions, experiments, visualizations and paradata. The vault also contains the working CSV files I used throughout the project. 

 [Download my Obsidian Vault](PDAP.zip)

The zip file can be extracted and opened in an obsidian vault or read as text files through computer. 

---
## View my Paradata

[Paradata](paradata.html)


