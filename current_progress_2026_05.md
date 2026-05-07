## Notes documenting my (Abby's) work on the Swinburne Project, as of 2026-05-07

### Adding `person`, `place`, `org`, and `event` entries

The purpose of this task is to go through the TEI files for the Algernon Charles Swinburne Project, find names of people, places, organizations, and events that may be unfamiliar to readers, and create glosses for these entities providing basic notes. These people, places, organizations, and events have predominantly already been tagged in the code with the attribute `corresp="#unfamiliar"`, making them easy to find. For each of these entities, a respective entry needs to be added to `meta-listPerson.xml`, `meta-listPlace.xml`, `meta-listOrg.xml`, or `meta-listEvent.xml`.  

My process:
- Open the directory `swinburne`>`tei`. This directory contains all of the TEI text files for the Swinburne Project. Select the file that matches the respective Swinburne chapter you wish to work on. The filename for the folder will match the URL for the website: for example, the URL for ["Victor Hugo: L'Homme Qui Rit"](https://swinburne.luddy.indiana.edu/acs0000513-01-i001.html) is https://swinburne.luddy.indiana.edu/acs0000513-01-i001.html, so the corresponding file for this essay is `swinburne`>`tei`>`acs0000513-01-i001.xml`. 
- Next, discern which items have been tagged as unfamiliar. I do a simple, `ctrl + f` search for `corresp`, to locate instances of `corresp="unfamiliar"`. For each resulting item:
    - First, decide whether the item really would be unfamiliar to the reader. I err on the side of caution here (easy for me to do, as someone largely unacquainted with Victorian literature) and assume that most terms would be unfamiliar. However, Dr. Walsh has stated that (for example) Homer, Shakespeare, and Jesus are all familiar. 
        - If you determine that a term is already familiar to readers, then you may delete the `corresp="unfamiliar"` attribute, leaving the rest of the tags alone. For example: 
        `<persName corresp="#unfamiliar">Shakespeare</persName>` becomes `<persName>Shakespeare</persName>`.  
    - If the item *is* unfamiliar to readers, the next step is to check whether this item has already been entered into `meta-listPerson.xml`, `meta-listPlace.xml`, `meta-listOrg.xml`, or `meta-listEvent.xml`. These files are located in `swinburne`>`tei`>`includes`. 
        - If the item is tagged as `<persName>`, search for it in `meta-listPerson.xml`.
        - If the item is tagged as `<placeName>`, search for it in `meta-listPlace.xml`.  
        - If the item is tagged as `<orgName>`, search for it in `meta-listOrg.xml`.  
        - If the item is tagged as `<eventName>`, search for it in `meta-listEvent.xml`.  
        Once again, a simple `ctrl + f` for the name should do the trick. Keep in mind that names may have different spellings, `xml:id`s may be different from what is spelled or given in the Swinburne text, and persons may be listed by first or last name. Sometimes, you may have to do multiple searches to be certain that an entity is not in the list.  
    - For items that already have entries in `meta-listPerson`, `meta-listPlace`, `meta-listOrg`, and `meta-listEvent`, proceed to ["Adding `ref` attributes to `person`, `place,` `org,` and `event` attributes."](#adding-ref-attributes-to-person-place-org-and-event-entities). 
    - For items that do not have existing entries, you will need to create an entry. I do this by using the Wikipedia entry for that person, place, or thing. See `encoding_guidelines.md` for more detailed instructions.  
        - Once you have created an entry, you may proceed to ["Adding `ref` attributes to `person`, `place,` `org,` and `event` attributes."](#adding-ref-attributes-to-person-place-org-and-event-entities).  
        - Personally, I prefer to add all of the entries for a particular Swinburne essay *before* going through and adding the `ref` attributes (I find it simpler), but you can do this in whatever order makes sense to you. 
- For entities that I was unable to positively identify or unsure how to tag: I kept a running record of these instances, along with my questions, in `swinburne_gloss_problems.md`. 


Completed as of 2026-05-07:
- Victor Hugo: L'Homme Qui Rit. -- `acs000513-01-i001.xml`
- Victor Hugo: L'Annee Terrible -- `acs000513-01-i002.xml`
- The Poems of Dante Gabriel Rossetti -- `acs000513-01-i003.xml`  
- Morris's Life and Death of Jason -- `acs000513-01-i004.xml`
- Matthew Arnold's New Poems -- `acs000513-01-i005.xml`
- Notes on the Text of Shelley -- ``acs000513-01-i006.xml`
- Byron -- `acs000513-01-i007.xml`
- Coleridge -- `acs000513-01-i008.xml`
- John Ford -- `acs000513-01-i009.xml`
- I made it about halfway through Notes on Designs of the Old Masters at Florence, stopping at:
    `The colour and manner too seem altogether those of <persName ref="#filippino_lippi" corresp="#unfamiliar">Lippino</persName>.`


### Adding `ref` attributes to `person`, `place`, `org`, and `event` entities

The purpose of this task is to add `ref` attributes to entities tagged as `<persName>`, `<placeName>`, `<orgName>`, and `<eventName>` in the Swinburne TEI text. Doing so will connect these entities with their respective entries in `meta-listPerson`, `meta-listPlace`, `meta-listOrg`, and `meta-listEvent`.  

My process: 
- Once I have added all of the entities in a Swinburne document to `meta-listPerson`, `meta-listPlace`, `meta-listOrg`, and `meta-listEvent`, I then go back to add in the `ref` tags. Once again, I run a `ctrl + f` search for `corresp` to pull up instances of `corresp="#unfamiliar"`.  
- Then, I go through the list item by item and add `ref="#---"` (where --- is the item's `xml:id`).


Completed as of 2026-05-07:
- Victor Hugo: L'Homme Qui Rit. -- `acs000513-01-i001.xml`
- Victor Hugo: L'Annee Terrible -- `acs000513-01-i002.xml`
- The Poems of Dante Gabriel Rossetti -- `acs000513-01-i003.xml`  
- Morris's Life and Death of Jason -- `acs000513-01-i004.xml`
- Matthew Arnold's New Poems -- `acs000513-01-i005.xml`
- Notes on the Text of Shelley -- ``acs000513-01-i006.xml`
- Byron -- `acs000513-01-i007.xml`
- Coleridge -- `acs000513-01-i008.xml`
- John Ford -- `acs000513-01-i009.xml`
- I made it about halfway through Notes on Designs of the Old Masters at Florence, stopping at:
    `The colour and manner too seem altogether those of <persName ref="#filippino_lippi" corresp="#unfamiliar">Lippino</persName>.`


### Checking the Swinburne website for errors with notes

My process: 
- Initially, I was going through each essay that I had added glosses to and checking every single note on the website. However, Dr. Walsh indicated that it would be better to use spot-checking: i.e., to go through a couple dozen notes or so looking for errors, rather than to look at all of them. So, do spot-checking in the future. 
- Add errors with pop-ups to GitHub as issues:
    - For isolated errors (occurring on only one pop-up), create an Issue for that essay documenting all of the errors. See, for example, https://github.com/jawalsh/swinburne/issues/19. 
    - For errors that are recurring across multiple pop-ups or essays, create an error-specific issue. See, for example, https://github.com/jawalsh/swinburne/issues/17. 
    - When creating Issues in GitHub, upload relevant code sections or screenshots from the website where possible in order to document the errors. 

Completed as of 2026-05-07:
- Victor Hugo: L'Homme Qui Rit. -- `acs000513-01-i001.xml`
- Victor Hugo: L'Annee Terrible -- `acs000513-01-i002.xml`
- The Poems of Dante Gabriel Rossetti -- `acs000513-01-i003.xml`  


