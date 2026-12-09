---
title: paradata 
layout: defeault 
___

## Paradata 

Much of the processes behind this project can be found within my obsidian vault. I've included references to some of the more relevant notes throughout this document, particularly where ideas from class influences how I went about working with my collection. 

[Download my Obsidian Vault](PDAP.zip)

___
## Developing the question and Recording Strategy

One issue with working with my own playlists is that I already have some idea of what I'm likely to find. I could quite easily pick out a handful of plauylists that support my intial thoughts and overlook the rest of the collection. 

Thinking back to the recording sheet exercise from Week 2, I could have used something like KoboToolBox to establish more consistent fields for each playlist. I wanted to give myswelf quite a bit of freedom when describing them, though looking back at the descriptions, there are certainly things I discuss in relation to one playlist that I could have discussed in relation to another. 

Given that categorization itself is what im investigating, I think establishing a rigid set of categories beforehand would have presented some problems of its own.

*Obsidian: Research Question, Collection Strategy, Playlist Inventory.*

___
## Working with the Exports 

There were a few smaller issues with the exports that I hadn't anticipated:

- Some filenames differ from the actual names of playlists, especially those containing emojis.
- The Zip contains additional MAcOS files that aren't part of the dataset.
- Two entries have no associated track URIs

Something I should've done in retrospect was spend more time figuring out what some of the 25 variables actually represent. Acousticness, for instance, gives me a numerical value associated with a song, though I know very little about how that value comes out. 

This reminded me somewhat of our work at the Billings Estate. Having access to more detailed information doesn't necessarily give me a better understanding of the material i'm recording. If I don't know how Spotify calculates the variables it gives, how can I be sure about the value it gives me. 

___
## Playing around with the Data 

The statistics exercises from week 6 are pretty relevant to some of the smaller comparisons within my vault. 

Monte is quite a good example. 154 entries are associated with country. Looking exclusively at the labelled entries, this works out to 72.6%. Looking at the entrity of the playlist it comes down to 63.9%. 

Quite interesting how differently I can describe the same playlist depending on what I include in the calculation. 

| Playlist | Median Acousticness | 
| ---| ---: |
| Monte | 0.302 |
| WolfCreekShenanigans | 0.0664 |
| RunningYetWalking | 0.850 |

There seems to be some agreement between these values and my description of RunningYetWalking as a collection of slower folk and acoustic music, evolving out of Monte. Though again, the value doesn't tell me much about why I associate those songs with walking home at night. That's very much a feeling. 

---
## Things that didn't work well 

I've kept some of the earlier visualizations within my vault becuase they help explain the development of the ones on the website. 

- The first few graphs only account for selected playlists.
- Parentheses dwarf's most of the other playlists when comparing raw song counts.
- Looking at the most frequently occurring genre gives quite a misleading impression of playlists with little genre information.
- The intial network graph leaves some playlists out altogether with no data.

The last point reminded me of the GIS buffer exercise in the Xlab. Changing a value introduced by the researcher can considerably change what becomes apparent in the resulting visualization. 

___
## Using Obsidian 

I'm fairly familiar with Obsidian so it felt right to build my project out of it, and also love obsidians graph view and backlinking abilities for research notes. 

The links visible between individual exported playlist notrs represent shared track relationships meeting the overlap threshold of 0.04. The other links throughout the vault generally represent connection between ideas. 

___
## Building the Website 

This was initally one of the more frustrating parts of the project. 

I ended up starting from scratch with github and following the slides from class, whilst encountering several failed deployments, notably theme changes that work not working properly. I found myself going back and forth rechecking the website after every single deployment, in a trail and error type of way. 

Some issues I encountered:
- Confiuration file in the wrong directory.
- Missing quotation marks causing a YAML error.
- Capitalization and spaces in image file names.
- Deciding on whether to organize the project through several pages.

I eventually decide3d to keep the findings together on one page, with obsidian providing access to the more extensive research process. 

___
## Final Thoughts 

I think some of the more interesting parts of this project come out of things I hadn't really accounted for when devloping the question I was seeking to answer. Something as seemingly easy as establishing whether two playlists contain the same song becomes a little more complicated once I start working with full fledged data. 

If I were to do this again, I'd probably spend a lot more time establishing what individual variables actually represent and developing a means of repeatring more of the calculations myself. 

[return to the main project](./)


