# Change Logs

## v0.0.8

 - add style presets ( `mod.styles` ): default, tiles ( 拼塊 ), glass ( 彩繪玻璃 ), dark ( 深色 ), wide ( 圖例在下 )
 - sync `pkg.version` in the module with `package.json`


## v0.0.7

 - fix bug: colors depended on how many times the chart was drawn ( the legend, in a different order than the marks, took colors first, and setting the palette reset that only on the first draw ), so the editor and the shared page could color categories differently. colors are now assigned in data order ( first appearance gets the first color ). snapshots updated


## v0.0.6

 - specify the `@makechart/base` version in `extend` ( `^0.2.2` ), instead of always loading the latest base ( main )


## v0.0.5

 - add `tabinfo`: descriptions ( en / zh-TW ) of the config sections, shown on the section tabs in the makechart style panel ( needs @plotdb/chart >= 3.17.0 )

## v0.0.4

 - add `desc` ( en / zh-TW ) to the config items, shown under the label in the makechart style panel

## v0.0.3

 - extend the lite base ( `@makechart/base` `lite/index.html`, no d3 ): needs `@makechart/base` >= 0.2.0
   and `@plotdb/chart` >= 3.7.0.
   the layout computing in `mod.tick` follows `chart.anim` too, so it can be recorded frame by frame
 - add test cases ( `test/index.ls`, run with `npm test` via `@makechart/viewer` )


## v0.0.2

 - remove d3.nest, instead using d3.group for d3 version compatibility


## v0.0.1

init release
