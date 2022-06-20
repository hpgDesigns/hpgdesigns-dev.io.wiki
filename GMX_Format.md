This article is about the GMX format for projects. GMX is an XML based
uncompressed file format for projects.

Example file...

``` xml
  <scripts name="scripts">
    <script>scripts\Initialise.gml</script>
    <script>scripts\DrawCube.gml</script>
    <script>scripts\AddCube.gml</script>
    <script>scripts\draw_outline.gml</script>
    <script>scripts\CreateCube.gml</script>
    <script>scripts\CreateWireFrameCube.gml</script>
    <scripts name="group">
      <scripts name="ASS">
        <script>scripts\script6.gml</script>
      </scripts>
    </scripts>
  </scripts>
```

Structure... <code>

  - Scripts

`Initialize`
`DrawCube`
`AddCube`
`draw_outline`
`CreateCube`
`CreateWireFrameCube`
`*group`
` *ASS`
`  script6`

</code>