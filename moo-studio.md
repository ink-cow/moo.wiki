# Moo Studio

## Overview

![image](https://github.com/ink-cow/moo/assets/97487016/79aa40e3-be1e-4746-9197-d87cb7d80106)

![image](https://github.com/ink-cow/moo/assets/97487016/4c20db3f-e67f-4880-8036-58a06cbbe14b)

## The presets

### Bitmap

* Bitmap
* Bitmap Greedy

The Bitmap tools eliminate anti-aliasing, the idea being to eliminate muddy/vague areas for print. The Greedy version grabs more of the light tones to turn black, including some you may not see (avoid applying Greedy more than once though, you'll get strange results from over-application).

![image](https://github.com/ink-cow/moo/assets/97487016/0172c9ff-f16b-4c10-9662-5396d80fb586)

### Desaturate

Maybe should have been called Debrighten. It simply eliminates all true bright colors from a drawing, by turning those bright colors white. The white can them be eliminated with the [Strip White](#strip) tool.

### Gutter Cutter

Here are some different schemes for creating panels and gutters. Consider all of this experimental, and use at your own risk. You might prefer to use Krita's vector tools (we'll have notes on doing it that way presently).

#### Preparing the page

The Gutter Cutter works with Krita's *layer style*.

Begin with selecting the outer region of your page. For purpose of demonstration, we'll just select the "live" section, the bare minimum. Create a new layer and fill the selection with white. Deselect and (if you like) set the layer to multiply, to make it transparent. You won't need to see this anymore.

![image](https://github.com/ink-cow/moo/assets/97487016/1468861e-3178-455f-82ce-952995cdfc74)

From the menu, go to layer>layer style. Select "stroke" and configure the details. Set opacity to 100%, and the width of your choosing. This will create a border around your white fill area.

You need to remember the width of your stroke so your other pages will be consistent, or save the details to a file.

![image](https://github.com/ink-cow/moo/assets/97487016/7d807736-38d4-4698-9ff1-6be383e3a7ab)

#### Cutting

 Now you can select the Gutter Cutter and slice gutters. Use the line tool for straight gutters, and hold shift for perfect angles. It is also possible to hand-draw gutters for special effects, or use assistants to prepare smooth lines to follow.

Note that in the following example, the layer is set to multiply, so the central white block is transparent but the resulting stroke is visible.

![image](https://github.com/ink-cow/moo/assets/97487016/2862ae28-368e-4ffc-91a9-67c15ef741c0)

Use the shape tools to create insets; select areas to avoid cutting into protected areas. Be sure to set the geometry options of the shape tools correctly: in the tool options docker, set fill to *not filled*; set outline to *brush*.

To expand panels to the bleed level, select the area to expand and fill with white (switch to a previous tool, as the Gutter Cutter is an eraser tool and will cause the fill tool to erase instead of fill).

![image](https://github.com/ink-cow/moo/assets/97487016/5c6ecef0-d65a-4e78-83f1-8271188e8b29)

Some settings you may want to adjust: first, you may simply adjust the overall size, of course.

But note that the horizontal strokes are thicker than the vertical ones. This is based on a manga technique, which links consecutive horizontal panels closer than vertical rows. You may prefer the gutter to be even all around. In that case, open the brush editor and change the *ratio* to 1.0.

![image](https://github.com/ink-cow/moo/assets/97487016/e12d4652-15b9-40f7-89cf-bb4ca8f9678f)

Perhaps most important, to be honest, is that the Gutter Cutter is hard-edged by default. I may have gone overboard with my philosophy of avoiding grayscale. If you want a smoother output (especially when drawing angled and shaped borders), click on *anti-alias*.

![image](https://github.com/ink-cow/moo/assets/97487016/45036985-c7f0-4002-939f-c6cf03a2195e)

#### Revising

One possible drawback to this method is that the *layer style* might weigh down your file. Once you are done configuring your panels, flatten the layer.

It's still possible to edit the panels after that. Just eliminate the black line (leaving the white blocks) and invoke *layer style>stroke* once again. More than one way to quickly eliminate the black line: click on the line with the *similar color selection tool* and hit delete; or use the *color to alpha* filter, and drag the color to black from the default white.

Then invoke *layer style>stroke* once again and you're free to edit. When finished, flatten the layer again.

### Gutter Narrow/Wide

Gutter Narrow/Wide is a different method. Use the rectangle tool (no fill) to draw an outline around your entire page.

Use the fill tool to fill white *outside* the box. Then use Gutter Wide and Gutter Narrow with the line tool, as before.

![image](https://github.com/ink-cow/moo/assets/97487016/cc22352e-41d1-40c4-a653-a69523db0054)

Serious limitations: **Many.** First, you will have to adjust the size of the gutter you prefer. Then you'll have to find the width of the resulting line, to match the line of the initial box. The border lines can't be adjusted independently, they're hard coded into the brush.

Also, you can't cut back in to expand the panels.

### Make

* Make Black
* Make Blue
* Make Negative

These are fairly straightforward, and probably need no demonstration or illustration. These tools change image color: from bright to black, from black to blue (for non-repo fans), and negative reverses everything.

### Spin

* Spin Left
* Spin Right

Spin lets you spin areas of your work, depending on the brush size setting. You can use the [Bitmap](#bitmap) tools to eliminate anti-aliasing after, especially if many distortions create too much fuzziness.

![image](https://github.com/ink-cow/moo/assets/97487016/d2a281a4-f58c-48cd-9168-bc1c57528119)

### Strip

* Strip Black
* Strip White

As stated. Simply destroys black or white areas.

![image](https://github.com/ink-cow/moo/assets/97487016/d0fcb9d2-3ba9-4b73-938e-584d36a1d89e)
