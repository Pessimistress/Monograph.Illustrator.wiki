- **Layer**  
    exported for all artboards
- **Group**  
    if and only if a group overlaps with an artboard, all of its contents are exported
- **Path / Compound Path**   
    stroke width, stroke color, fill color, opacity, line-cap, line-join
- **Image**   
    + linked images are copied to the prototype folder as is (JPG, PNG, animated GIF)  
    + embedded images are exported to the dimensions required by the largest instance
    + if an image is pasted directly into Illustrator, convert it into a symbol. Otherwise it cannot be reused - every time you copy the image, a new PNG is created.
- **Point Text / Text Area**   
    font family, font style, font size, case variation, color, tracking, leading, space before, space after, justification, opacity   
    + does not support inline character styles. Break into multiple text objects to get more precise results.
- **Symbol**   
    + converted to raster image. You may preserve uncommon fonts or unsupported elements by converting them into symbols.
- **Clipping Mask**   
    rectangular and oval clipping are safe. Irregular clipping may not work properly in Edge.
- **Color** 
    solid RGB and Grayscale colors
    + gradient support is experimental and limited.
- **Embedded Illustrator File**   
    exported as a nested prototype. PDF format that preserves Illustrator editing capability is recommended, as Illustrator does not display linked AI files visually.  
    + artboards in a embedded prototype maintain independent states at runtime.
