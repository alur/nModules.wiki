All drawing in the nModules is done with brushes.

## General

### BrushType
General settings

**[Enumeration](Enumeration)**. What type of brush this is, possible values: SolidColor, Image, LinearGradient, and RadialGradient.  
**Default Value:** SolidColor

## SolidColor
A simple brush that just draws a single color.

### Color
**[Color](Color)**. The color to draw with.  
**Default Value:** Black.  
<p color="#FF0000">Test</p>

## Gradient
Settings shared by the RadialGradient and LinearGradient brush types.

### GradientColors

### GradientStops

## LinearGradient
Settings used by the linear gradient brush. These settings essentially let you specify the gradient, as shown on [MSDN](http://msdn.microsoft.com/en-us/library/windows/desktop/dd756651%28v=vs.85%29.aspx#more_about_gradient_stops).

### GradientEndX

### GradientEndY

### GradientStartX

### GradientStartY

### GradientStartY

## RadialGradient
Settings used by the radial gradient brush. These settings essentially let you specify the gradient, as shown on [MSDN](http://msdn.microsoft.com/en-us/library/windows/desktop/dd756651%28v=vs.85%29.aspx#more_about_gradient_stops).

### GradientCenterX

### GradientCenterY

### GradientRadiusX

### GradientRadiusY

### GradientOriginOffsetX

### GradientOriginOffsetY

## Image
Settings used by the image brush.

### Alpha
[Integer](Integer). This images own alpha channel is multiplied by this value in order to determine the final alpha value. Range [0, 255].  
**Default Value:** 255

### Image
[File](File). The image to draw with.  
**Default Value:** ""

### ImageScalingMode
[Enumeration](Enumeration). How to scale the image.  
**Values**
 * **Center:** Center the image in the area we are drawing in, without scaling it.
 * **Tile:** Tile the image.
 * **Fit:** Uniformly scale the image such that it covers the entire area we are drawing in, in at least one dimension, without overflowing.
 * **Fill:** Uniformly scale the image such that is covers the entire area we are drawing in.
 * **Edges:** Scales the image to cover the entire area we draw in, without stretching the edges of the image.

**Default Value:** Center

### ImageEdges
[OffsetRectangle&lt;Float&gt;](OffsetRectangle). What the image edges are. Used by the Edges scaling mode to determine which parts of the image to stretch. The image is essentially divided into 9 sections, as shown below. Sections 1, 3, 7, and 9 are not stretched; sections 2, and 8 are only stretched horizontally; sections 4 and 6 are only stretched vertically; and, finally, section 5 is stretched to cover the remaining area.  
1 2 3  
4 5 6  
7 8 9  
**Default Value:** {Left: 0, Right: 0, Top: 0, Bottom: 0}

### TilingModeX
[Enumeration](Enumeration). How to tile horizontally. Mirror, Clamp, or Wrap.  
**Default Value:** Wrap

### TilingModeY
[Enumeration](Enumeration). How to tile vertically. Mirror, Clamp, or Wrap.  
**Default Value:** Wrap
