# Encoding Guidelines

## Stage Directions (&lt;stage>): Act, scene, section headings with stage directions

Example:

![head_with_stage.jpg](assets/img/head_with_stage.jpg)

### `<head>` with child `<stage>`

```xml
<div type="scene" n="Scene 2" xml:id="acs0000002-01-i001-1.2">
  <index indexName="nav"/>
  <head rendition="#center">
    <hi rendition="#sc">Scene II.</hi> <stage rendition="#i #inline" type="setting">In the Louvre</stage>
  </head>
  <space dim="vertical" unit="lines" quantity="2"/>
  <stage type="entrance" rendition="#i #center">Enter 
    <persName><roleName rendition="#n">King</roleName> 
      <forename rendition="#n #sc">Henry</forename>
    </persName> and <persName><forename
      rendition="#n #sc">Margaret</forename></persName>.
  </stage>
</div>

```
---
## Adding notes on people, places, organizations, and events

### Adding a `<person>` entry to `meta-listPerson.xml`

Example:  
```xml
<person xml:id="mazzini">
  <persName>Mazzini, Giuseppe</persName>
  <birth>
    <date when="1805"/>
  </birth>
  <death>
    <date when="1872"/>
  </death>
  <note ana="#description">
    <p>Italian patriot, idolized by Swinburne.</p>
  </note>
  <bibl>
    <ptr target="http://en.wikipedia.org/wiki/Mazzini"/>
  </bibl>
</person>
```
&nbsp;

`<note>` and `<bibl>` entries for `meta-listPerson.xml`:  
Each `<person>` entry (as well as `<place>`, `<org>`, and `<event>` entry) should contain a `<note>` tag with a brief, one- to three-sentence description of that person (or other entity) and a `<bibl>` tag with a nested hyperlink to a Wikipedia article about that person. The `<note>` text contains a one- to two-sentence summary of relevant information from the Wikipedia article.  
For mythological figures who are more obscure and lack a Wikipedia entry, use [William Smith's *A Dictionary of Greek and Roman biography and mythology*, hosted through Tufts University's Perseus Digital Library.](https://www.perseus.tufts.edu/hopper/text?doc=Perseus%3atext%3a1999.04.0104)

&nbsp;

Once entries have been added to `meta-listPerson.xml`, they are invoked in the Swinburne text as follows:  
```xml
<persName ref="#mazzini" corresp="#unfamiliar">Mazzini</persName>
```
For persons who would obviously be familiar to the reader, `corresp="#unfamiliar"` can be removed:  
```xml
<persName ref="#shakespeare">William Shakespeare</persName>
```
Examples of obviously familiar persons include Shakespeare, Homer, and Jesus.  
&nbsp;

For persons with multiple or alternate names:  
```xml
<persName>Robusti, Jacopo</persName>
<persName ana="#alternate">Tintoretto</persName>
```
&nbsp;

For titles that are significant, treat as follows: 
```xml
<person xml:id="landor">
  <persName>Landor, Walter Savage</persName>
  <birth>
    <date when="1775"/>
  </birth>
  <death>
    <date when="1864"/>
  </death>
  <note ana="#description">
    <p> English Romantic poet. Author of <title level="m">Gebir</title> and prose <ref target="https://en.wikipedia.org/wiki/Imaginary_Conversations"><title level="m">Imaginary Conversations</title></ref>. Republican.</p>
  </note>
  <bibl>
    <ptr target="http://en.wikipedia.org/wiki/Walter_Savage_Landor"/>
  </bibl>
</person>
```
where `<ref>` links to a relevant wiki (or other) page for the title.  
For determining title levels, see: https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-title.html.  
&nbsp;

If birth or death dates are uncertain, use `cert="unknown"` as follows:  
```xml
<person xml:id="spenser_edmund">
  <persName>Spenser, Edmund</persName>
  <birth>
    <date when="1552" cert="unknown">c. 1552</date>
  </birth>
  <death>
    <date when="1599-01-13"/>
  </death>
  <note ana="#description">
    <p> Considered one of the great English poets. Best known for <ref target="https://en.wikipedia.org/wiki/The_Faerie_Queene"><title level="m">The Faerie Queene</title></ref>. </p>
  </note>
  <bibl>
    <ptr target="http://en.wikipedia.org/wiki/Edmund_Spenser"/>
  </bibl>
</person>
```
Where birth dates and death dates are not provided, these tags need not be added to the `<person>` entry. 
&nbsp;

When referring to a group of people that is regarded as a single unit, use the element `<org>` instead of `<person>`. This can include institutions, political factions, and racial or ethnic groupings. For further discussion, see the [TEI Guidelines: Names, Dates, People, and Places (Section 14.2.2)](https://tei-c.org/release/doc/tei-p5-doc/en/html/ND.html#NDORG). Examples from the Algernon Charles Swinburne Project include: 

```xml
<org xml:id="oceanides">
  <orgName>Oceanids</orgName>
  <orgName ana="#alternate">Oceanides</orgName>
  <note ana="#description">
    <p> In Greek mythology, three thousand nymphs who were daughters of the Titans Oceanus and Tethys. </p>
  </note>
  <bibl>
    <ptr target="https://en.wikipedia.org/wiki/Oceanids"/>
  </bibl>
</org>
```

```xml
<org xml:id="cissian">
  <orgName>Cissian</orgName>
  <note ana="#description">
    <p> Inhabitants of Cissia, a district of Persia to which the inhabitants of Eretria were forcibly relocated following a siege by Darius the Great. </p>
  </note>
  <bibl>
    <ptr target="https://en.wikipedia.org/wiki/Cissia_(area)"/>
  </bibl>
</org>              
```
&nbsp;

### Adding a `<place>` entry to `meta-listPlace.xml`

Example:  
```xml
<place xml:id="avignon">
  <placeName>Avignon</placeName>
  <note ana="#description">
    <p> A commune in southerneastern France that was the seat of the Papacy from <date from="1309" to="1377">1309-1377</date>. It became part of France in <date when="1791">1791</date>. </p>
  </note>
  <bibl>
    <ptr target="http://en.wikipedia.org/wiki/Avignon"/>
  </bibl>
</place>
```
&nbsp;

In the corresponding Swinburne text, entries are invoked as follows:  
```xml
<placeName ref="#avignon" corresp="#unfamiliar">Avignon</placeName>
```
For places that would obviously be familiar to the reader, `corresp="#unfamiliar"` can be removed:  
```xml
<placeName ref="#it">Italy</placeName>
```
&nbsp;

Within the element `<place>`, TEI distinguishes between `<placeName>`, which denotes absolute or relative place names, and `<geogName>`, which denotes names associated with geographical features. For further explanation, see the [TEI Guidelines: Names, Dates, People, and Places (Section 14.2.3)](https://tei-c.org/release/doc/tei-p5-doc/en/html/ND.html#NDPLAC). The following are examples of `<geogName>`:
```xml
<place xml:id="mediterranean_sea">
  <geogName>Mediterranean Sea</geogName>
  <note ana="#description">
    <p> Body of the water enclosed by Europe to the North, Africa to the South, and Asia to the East. It was an important trade and travel route for Ancient civilizations. </p>
  </note>
  <bibl>
    <ptr target="http://en.wikipedia.org/wiki/Mediterranean"/>
  </bibl>
</place>
```
```xml
<place xml:id="cithaeron" ana="#geog">
  <geogName>Cithaeron</geogName>
  <geogName ana="#alternate">Kithairónas</geogName>
  <note ana="#description">
    <p> Mountain range in central Greece, separating Boeotia from Megaris and Attica. These mountains were said to be sacred to Dionysus and were the setting for several Greek myths. </p>
  </note>
  <bibl>
    <ptr target="http://en.wikipedia.org/wiki/Cithaeron"/>
  </bibl>
</place>
```

When geographical features are referenced in the Swinburne text, use `<geogName>` instead of `<placeName>`:
```xml
<geogName ref="#cithaeron" corresp="#unfamiliar">Mount Cithaeron</geogName>
```
Correct inaccurate `<placeName>` tags in the text where necessary.  
&nbsp;

### Adding an `<org>` entry to `meta-listOrg.xml`

Example:
```xml
<org xml:id="eton" ana="#institution">
  <orgName>Eton College</orgName>
  <note ana="#description">
    <p> A boarding school for boys in England, founded in <date when="1440">1440</date> by Henry VI. </p>
  </note>
  <bibl>
    <ptr target="https://en.wikipedia.org/wiki/Eton_College"/>
  </bibl>
</org>
```

In the corresponding Swinburne text, entries are invoked as follows:  
```xml
<orgName ref="#eaton" corresp="#unfamiliar">Avignon</orgName>
```
As with `<persName>` and `<placeName>`, entries that would be obviously familiar to the reader can have `corresp="#unfamiliar"` removed (see [Adding a `<person>` entry to `meta-listPerson.xml`](#adding-a-person-entry-to-meta-listpersonxml) and [Adding a `<place>` entry to `meta-listPlace.xml`](#adding-a-place-entry-to-meta-listplacexml) for examples).  
&nbsp;

As discussed in [Adding a `<person>` entry to `meta-listPerson.xml`](#adding-a-person-entry-to-meta-listpersonxml):  
When referring to a group of people that is regarded as a single unit, use the element `<org>` instead of `<person>`. This can include institutions, political factions, and racial or ethnic groupings. See the [TEI Guidelines: Names, Dates, People, and Places (Section 14.2.2)](https://tei-c.org/release/doc/tei-p5-doc/en/html/ND.html#NDORG). Examples from the Algernon Charles Swinburne Project include: 

```xml
<org xml:id="oceanides">
  <orgName>Oceanids</orgName>
  <orgName ana="#alternate">Oceanides</orgName>
  <note ana="#description">
    <p> In Greek mythology, three thousand nymphs who were daughters of the Titans Oceanus and Tethys. </p>
  </note>
  <bibl>
    <ptr target="https://en.wikipedia.org/wiki/Oceanids"/>
  </bibl>
</org>
```
```xml
<org xml:id="cissian">
  <orgName>Cissian</orgName>
  <note ana="#description">
    <p> Inhabitants of Cissia, a district of Persia to which the inhabitants of Eretria were forcibly relocated following a siege by Darius the Great. </p>
  </note>
  <bibl>
    <ptr target="https://en.wikipedia.org/wiki/Cissia_(area)"/>
  </bibl>
</org>              
```
&nbsp;

### Adding an `<event>` entry to `meta-listEvent.xml`

Example: 
```xml
<event xml:id="evt_sedan_battle_of" from="1870-09-01" to="1870-09-02">
  <eventName>Sedan, Battle of</eventName>
  <note ana="#description">
    <p> A decisive battle in the Franco-Prussian War that resulted in the capture of Napoleon and over a hundred thousand French troops by the Prussian armies.</p>
  </note>
  <bibl>
    <ptr target="https://en.wikipedia.org/wiki/Battle_of_Sedan"/>
  </bibl>
</event>
```
&nbsp;  

In the corresponding Swinburne text, entries are invoked as follows:  
```xml
<eventName ref="#evt_sedan_battle_of" corresp="#unfamiliar">Battle of Sedan</eventName>
```
As with `<persName>` and `<placeName>`, entries that would be obviously familiar to the reader can have `corresp="#unfamiliar"` removed (see [Adding a `<person>` entry to `meta-listPerson.xml`](#adding-a-person-entry-to-meta-listpersonxml) and [Adding a `<place>` entry to `meta-listPlace.xml`](#adding-a-place-entry-to-meta-listplacexml) for examples).  
&nbsp;

When assigning an `xml:id` to an `<event>`, begin the `xml:id` with "evt" so as to distinguish between events that might have the same name as, for example, places. 
```xml
<place xml:id="mentana" ana="#place">
  <placeName>Mentana</placeName>
  <note ana="#description">
    <p> A comune in the province of Rome in Italy. In <date when="1867">1867</date>, the site of the Battle of Mentana in which Italian troops, trying to capture Rome, were defeated by troops from the French Papal States.</p>
  </note>
  <bibl>
    <ptr target="http://en.wikipedia.org/wiki/Mentana"/>
  </bibl>
</place>
```
versus 
```xml
<event xml:id="evt_mentana_battle_of" ana="#event" when="1867-11-03">
  <eventName>Mentana, Battle of</eventName>
  <note ana="#description">
    <p> French and Papal armies numbering 9000 defeat Garibaldi's forces numbering 4000. </p>
  </note>
</event>
```
&nbsp;

Dates, for events, are stated as attributes within the `<event>` tag: 
```xml
<event xml:id="evt_aspromonte_battle_of" ana="#event" when="1862-08-29">
<event xml:id="evt_sedan_battle_of" ana="#event" from="1870-09-01" to="1870-09-02">
<event xml:id="evt_augustan_age" ana="#event" notBefore="1700" notAfter="1750">
```
For further discussion on dates, see the TEI Guidelines: Names, Dates, People, and Places [(Section 14.4.3)](https://tei-c.org/release/doc/tei-p5-doc/en/html/ND.html#NDDATEISO)

&nbsp;

## Page Breaks:
For page breaks in the original Swinburne text that split a word in half, encode the page break immediately after that word (and any following punctuation).  
For example, in *Essays and Studies*, "Victor Hugo: L'Année Terrible," page 43:
![page-break-example.png](assets/img/page-break-example.png)
This is encoded as:
```xml
nor does it detract<pb n="43"/> from the sovereign greatness
```
Whatever immediately follows the page break will mark the start of the next page. When in doubt about where to encode the page break, ask yourself: would this make sense as the start of a new page?

&nbsp; 

## A Note on Possessives:
In the Swinburne text, possessives need to be *inside* of tags, as follows:
```xml
<persName ref="#dante" corresp="#unfamiliar">Dante's</persName>
```
Possessives should NOT be outside of tags-- this will cause the pop-up button to appear in-between the name and the apostrophe:
```xml
<persName ref="#dante" corresp="#unfamiliar">Dante</persName>'s
```
Correct these in the Swinburne text when you see them. 

&nbsp;

## Miscellaneous Questions and Answers:
Questions that I asked Dr. Walsh, and which he answered, over the course of the academic year. 

- The pop-up for Cleopatra in [Victor Hugo: L'Homme Qui Rit](https://biblicon.org/swinburne/acs0000513-01-i001.html) contains no text. I noticed that this entry, and other `<person>` entries nearby it, contain the following instead of `<birth>`, `<death>`, and `<note ana="#description">`:
```xml
<person xml:id="cleopatra" ana="#person">
   <persName>Cleopatra</persName>
   <ptr target="document:toltrist00#persName_115"/>
</person>
```
How should this be addressed? 
   - Answered 3/26/26: go ahead and fill out the entries for these entities as you encounter them.
      - Can remove links to pantheon and to other documents. 
      - Use Wikipedia, and if can't find files there, use Perseus Digital Library (Tufts)
- If I see names that are untagged in the Swinburne text, should I add tags? (i.e., Shakespeare, Balzac in the Shelley text p.221)
   - Answered 1/29/26: Where important, do this, but it's not necessarily worth it to add tags for everyone.  
- If a place is considered a `geog`, but entered into `listPlace` as a `place`: should I change the tags in the Swinburne text to `geogName` instead of `placeName`? For example: Euganean Hills.
   - Answered 1/9/26: Yes, these should be changed to `geogName` in the Swinburne TEI text.  
- How to treat special characters? i.e. François Rabelais
   - Answered 1/29/26: if you can paste it in, then you're good to go!
- I haven't been scrupulous about tagging `persName` or `placeName` instances within the `<note ana="#description">` section of my entries. Should I be doing this?  
   - Answered 1/29/26: text for the pop-ups doesn't need to be as detailed. Only do tagging/encoding for things that affect formatting, like adding a new paragraph or title rendering. 
- What is the `@ana` for `org` elements in `listOrg`? `org` entries at the beginning of `listOrg` contain these. 
   - Answered 12/12/25: you can ignore these, and ignore `ana="#person"` and `ana="#place"` and `ana="#geog"` because they are redundant. No need to add these to your entries. 
- For assigning an `xml:id`: should I be using cultural spelling? spelling in text? most common spelling?
   - Use the [Getty Thesaurus of Geographic Names](https://www.getty.edu/research/tools/vocabularies/tgn/index.html) for place names.
   - Use [LCNAF](https://authorities.loc.gov/) (select "Name Authority Headings" and "Term contains all" in the drop-down) for person names.
- In situations where Swinburne references literary characters who were also historical persons (i.e., Antony or King John from Shakespeare's historical plays), should the `<note ana="#description">` prioritize the historical or the literary? I've been trying to do both to the best of my ability. 
   - Answered 10/17/25: Keep trying to do both. 
- Can I delete duplicate gloss tags? I.e., once Shelley has been glossed for the first time within an essay, can I get rid of tags after that?
   - Answered 1/22/26: leave for all instances. DO NOT DELETE.  
- Can I delete gloss tags from the source code (i.e., `acs0000513-01-i006.xml`) for things like "Spain" or "England" that I judge don't need a gloss? 
   - Answered 1/22/26: delete `corresp="#unfamiliar` but keep `placeName` tag.  
   - 1/22/26: get rid of `corresp="#unfamiliar"` for Shakespeare, Homer, Jesus
- Should I be marking phrases in other languages? (see: `xml:id="bayard"` and `xml:id="tintoretto`) If so, how?
   - Answered 10/24/25: use [ISO 2-letter language codes](https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes)
   - Answered 1/29/26: apply tags that are formatting specific, which includes the `foreign` tag
- How to address grammatical errors in Matthew Arnold text:
   - Answered 12/3/25: check against the Essays and Studies pdf first. If they are true to the original, they should be encoded as follows: 
   ```xml
   <choice>
      <sic>[mistake]</sic>
      <corr>[correction]</corr>
   </choice>
   ```
   If not, correct them. 
   

