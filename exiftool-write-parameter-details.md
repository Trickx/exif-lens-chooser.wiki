exiftool was applied to an raw (CR2) image of an manual lens attached to a Canon 6D body.

### -FNumber
The actual F-number (F-stop) of lens when the image was taken.<br>
`exiftool -overwrite_original -FNumber=2.0 'filename.CR2'` (Canon RAW)

|Group |Name |Value after |Value before |
|:--- |:--- |:--- |:--- |
|[ExifIFD] |FNumber |2.0 |0 |
|[Canon] |FNumber |2 |**0.71** |
|[Canon] |FNumber |2 |not present |
|[Composite] |Aperture |2.0 |Inf |
|[Composite] |HyperfocalDistance |0.00 m |Inf m|

### -FocalLength
Focal length of lens used to take image. Unit is millimeter.

### -ApertureValue
(displayed as an F number, but stored as an APEX value)<br>
The actual aperture value of lens when the image was taken. To convert this value to ordinary F-number(F-stop), calculate this value's power of root 2 (=1.4142). For example, if value is '5', F-number is 1.4142^5 = F5.6.

### -AFAperture

### -DNGLensInfo

### -EffectiveMaxAperture

### -Lens

### -LensInfo

### -LensModel

### -LensType

### -LensID

### -LensType

### -MaxApertureAtMaxFocal

### -MaxApertureAtMinFocal

### -MaxApertureValue

### -MaxFocalLength

### -MinFocalLength
