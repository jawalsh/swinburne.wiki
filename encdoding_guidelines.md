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

### Adding a `<person>` entry