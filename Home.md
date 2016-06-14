# Project management

##To do
- Try to tag 10 test fonts (Charlie)
- Redesign and implemenet compare UI
- Make Compare fonts template
- Range filter -> double handle
- Colour in selected section of range track 
- Add dots on track for fonts being compared
- Unshit the look of checkbox on range input 
- Add font filtered pie chart


##Doing 

# Resources
- Library that converts font files to vectors: http://opentype.js.org/glyph-inspector.html
- Glossary of typography terms: http://www.typographydeconstructed.com/category/type-glossary/
- All google fonts: https://github.com/google/fonts/
- 10 test fonts: https://www.dropbox.com/sh/mxp5407sifmvn5h/AAC3Hz7TjcB2R17xPQYurcpNa?dl=0

# Font features to analyze
## x-height
x-height = highest point of x / highest point of A
## stroke thickness
stroke thickness = width of the middle stroke of l or i or j or t
## stroke contrast
stroke contrast = average of a, u, k, t
a = width of the middle of first horizontal stroke of a / width of the middle of the right vertical stroke
u = width of the middle of horizontal bottom stroke / width of the left vertical stroke
k = width of the upper diagonal stroke / width of the lower diagonal stroke
t = width of the horizontal stroke / width of the middle of the vertical stroke

## stress axe
stress axe = degree of rotation from vertical of ( a vector from both of the thinnest points of o)

## In the future
### serif, sans, slab
if(width point pairs on I consistent all along) = sans

elseif( vertical distance between first pair of points on serif == vertical distance between last pair of points on serif) = slab

else = serif

### large serif, small serif
= distance from furthest points - distance of the main stroke

### symmetric, asymmetric
left[1] = vertical distance between first pair of points on left serif  
left[2] = vertical distance between last pair of points on left serif

right[1] = vertical distance between first pair of points on right serif  
right[2] = vertical distance between last pair of points on right serif

if (left == right) = symmetric
else = asymmetric
### Even further in the future
- curve, flat bottom serifs
- bracket
- axes
- ligatures
- aperture size
- counter size
- ball/angled/curved/flat terminals
- a/a
- g/g
- square vs dot i
- Q
- W