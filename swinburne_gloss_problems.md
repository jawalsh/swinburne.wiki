## Problem Glosses from the Swinburne Project

This document contains a record of `person`, `place`, `org`, and `event` entities in the Swinburne TEI text that I (Abby) was unable to identify, unsure how to tag, or otherwise had questions about. These entities are arranged by essay and in the order that they appear in the TEI document. 

### [Victor Hugo: L'Homme Qui Rit.](https://swinburne.luddy.indiana.edu/acs0000513-01-i001.html)

Aeschylan women: I'm not entirely sure what this should be referring to.  


### [Victor Hugo: L'Annee Terrible.](https://swinburne.luddy.indiana.edu/acs0000513-01-i002.html)

M. Romieu: most likely the 16th-century French poet, Marie de Romieu. However, if this is the case, why does Hugo/Swinburne use the masculine honorific? Wikipedia says that some of her works were mistakenly attributed to her brother, so I suppose it's possible Swinburne could've been misinformed, but I don't know enough to be certain. See https://en.wikipedia.org/wiki/Marie_de_Romieu.  

Portia: is this the wife of Brutus in *Julius Caesar*, or the heroine of *The Merchant of Venice*? I'm guessing the former, but unsure.  

"The Jupiter (`person`) of Weimar" (`place`) and "the Aristophanes (`person`) of Germany": I have no idea how to identify these. The closest I could find was an art print, "Jupiter Places the Young Hercules at Juno's Breast," done by an artist from Weimar, Bonaventura Genelli, in the mid-1800s (https://www.metmuseum.org/art/collection/search/384083). As for the Aristophanes of Germany, I have no idea.  
- Wikipedia attributes Heinrich Heine (mentioned above) as having a "lifelong love of Aristophanes"

St. Laurence (`placeName`): could be one of several different St. Laurence chapels in Europe.  


### [The Poems of Dante Gabriel Rossetti](https://swinburne.luddy.indiana.edu/acs0000513-01-i003.html)

None!


### [Morris's Life and Death of Jason.](https://swinburne.luddy.indiana.edu/acs0000513-01-i004.html)

Argo: Jason's ship. I've already added an entry in `listPerson` for Argonauts, but is that sufficient for Argo as well? If not, what type of element would Argo be? An `org`?  


### [Matthew Arnold's New Poems.](https://swinburne.luddy.indiana.edu/acs0000513-01-i005.html)

Saint Jean: does this refer to John the Baptist or John the Apostle?  


### [Notes on the Text of Shelley.](https://swinburne.luddy.indiana.edu/acs0000513-01-i006.html)

Dominic: I can't tell who this is.  
Calvin: likewise, I can't tell who this is. Surely not John Calvin?  
Hellas: 
- Note: "Hellas" is the title of one of Shelley's plays. It's currently incorrectly tagged as a `persName`. If anything, it would be a place name (referring to Greece), but as a title, I suspect the gloss should simply be removed entirely.
- 1/23/26: I've gone ahead and removed `corresp`, but have left `placeName` and added `title`. Was this the correct course of action?

Ferdinand: unclear who this is. 
George: unclear who this is. Maybe Georgios Karaiskakis? (see https://en.wikipedia.org/wiki/Georgios_Karaiskakis)   
Bourbon: unclear to whom this refers.  
Golden City: an invented city; the subject of Shelley's above poem. Does this need a gloss?   

- A lot of the references to Laon and Cythna appear in the poem's title, "Laon and Cythna." Should these tags be removed after the first occurrence, especially given that they're in a title?  

Venus: This is tagged collectively as a title (referring to the statue, Venus de Milo). Additionally, Venus is tagged as a `persName`, and Melos is tagged as a `placeName`.  My question: do any of these need tags? If anything, I'd say Venus of Melos could be clarified as referring to Venus de Milo, but I don't think either Venus or Melos need proper glosses...  
- Venice: does this need a gloss?   

Medusa: glossed as a `persName` *and* as a `title`. Refers to da Vinci's painting of Medusa; also to Shelley's poem which alludes to the painting. Does this need to be glossed as either? 
- Note: Shelley's poem is titled "On the Medusa of Leonardo Da Vinci in the Florentine Gallery."
- Note that "medusa" is glossed twice-- apply decision here to both instances

Cyclops: tagged as a `persName` but is actually a title. Remove tag?  
- 1/26/26: corrected to `title`  
- Further instances of "Cyclops" are tagged as `persName` -- should I create an entry in `listPerson` for these?? 
- I did actually create an entry, but the question still stands as to whether they should be glossed. If nereids and other such groups are, then I suspect the answer is yes? 

Dardanus: does this refer to the son of Zeus, or to the city that he founds? The city seems more likely, but I could see either fitting here...  
Cain: I feel like it would be more relevant to the reader that this is a title of one of Byron's plays. It's tagged as both a `title` and a `persName`. How to proceed?   
Manfred: once again, it seems more relevant to know that `Manfred` is the title of Byron's drama, rather than the main character of said drama. How to proceed?  
Faust: `title` or `persName`?   
Monsignor Guerra: I can't figure out who this is.  
Julian and Maddalo: is it more helpful to know that these are `persName`s, or that this is the title of Shelley's poem? How to proceed?  
- Applies to Rosalind, Helen, and Lionel as well 

St. Irvyne: remove? Consult with above notes on St. Irvyne.  
Atlas: as part of a title, does this need a gloss? Furthermore, it's unclear to me whether Atlas refers to the name or the place (the Atlas Mountains). https://en.wikipedia.org/wiki/The_Witch_of_Atlas  


### [Byron.](https://swinburne.luddy.indiana.edu/acs0000513-01-i007.html)

None!


### [Coleridge.](https://swinburne.luddy.indiana.edu/acs0000513-01-i008.html)

Cardan: I'm unable to conclusively determine who this is, unless perhaps Girolamo Cardano?  


### [John Ford.](https://swinburne.luddy.indiana.edu/acs0000513-01-i009.html)

Flodden: the site of a historic battle in Scotland. "Man of Flodden" here I believe refers to Perkin Warbeck, who predated the Battle of FLodden fields by over a decade. However, I've been unable to find any reference for Flodden that *isn't* about the Battle, so I'm unsure what to write for this note or what to link it to. https://en.wikipedia.org/wiki/Battle_of_Flodden

Comnenus: I *believe* that this is Isaac I Komnenos from the eleventh century (https://en.wikipedia.org/wiki/Isaac_I_Komnenos) as opposed to Isaac Komnenos of Cyprus from the twelfth century (https://en.wikipedia.org/wiki/Isaac_Komnenos_of_Cyprus). The play itself states 1088 as the time, which is after the life of Isaac I Komnenus but much closer to his timeframe than to that of Isaac Komnenos of Cyprus. Both were Byzantine emperors. 
**note `xml:id`**
```xml
<person xml:id="komnenos_isaac_i">
                  <persName>Isaac I Komnenos</persName>
                  <persName ana="#alternate">Comnenus</persName>
                  <birth>
                     <date when="1007" cert="unknown">c.1007</date>
                  </birth>
                  <death>
                     <date when="1060-06-01"/>
                  </death>
                  <note ana="#description">
                     <p> Byzantine emperor <date from="1057" to="1059">from 1057 to 1059</date>. The first reigning member of the Komnenian Dynasty. </p>
                  </note>
                  <bibl>
                     <ptr target="https://en.wikipedia.org/wiki/Isaac_I_Komnenos"/>
                  </bibl>
               </person>
```

Strada: I cannot figure out who/what this is.  

Malfato: a character in The Lady's Trial, but he doesn't appear in the wiki so I haven't been able to figure out what to link for him.  

Collier: it is unclear to me whether this is Jeremy Collier or William Francis Collier.  

Priest of the Sun: does this need to be tagged/have a `corresp="#unfamiliar"`?

Dr. Theodore Plonnies: it's difficult to say for sure, but I think he's a fictional character in the book [Sidonia the Sorceress](https://en.wikipedia.org/wiki/Sidonia_von_Borcke#In_fiction). See this Project Gutenberg summary: https://www.gutenberg.org/ebooks/6700. 

Raleigh: I can't tell for sure who this is, but I'm assuming Sir Walter Raleigh.  
```xml
<person xml:id="raleigh">
                  <persName>Sir Walter Raleigh</persName>
                  <birth>
                     <date when="1553" cert="unknown">c.1553</date>
                  </birth>
                  <death>
                     <date when="1618-10-29"/>
                  </death>
                  <note ana="#description">
                     <p> English statesman, soldier, writer, and explorer who assisted with the colonization of America, the suppression of the rebellion in Ireland, and the defense of England against the Spanish Armada. </p>
                  </note>
                  <bibl>
                     <ptr target="https://en.wikipedia.org/wiki/Walter_Raleigh"/>
                  </bibl>
               </person>
```

