exiftool was applied to an raw (CR2) image of an manual lens attached to a Canon 6D body.

### -FocalLength
Focal length of lens. Unit is millimeter.<br>
`exiftool -overwrite_original -FocalLength=135 'filename.CR2'` (Canon RAW)
| Group | Name | Value after | Value before |
| :--- | :--- | :--- | :--- |
| [ExifIFD] | FocalLength | 135.0 mm | 0.0 mm |
| [Canon] | FocalLength | 135 mm | not present |
| [Canon] | FocalLength | 135 mm | not present |
| [Composite] |FOV | 15.4 deg | not present |
| [Composite] | FocalLength35efl | 135.0 mm (35 mm equivalent: 133.3 mm) | 0.0 mm (35 mm equivalent: 0.0 mm) |

### -MaxFocalLength
Maximum focal length of lens. Unit is millimeter.<br>
`exiftool -overwrite_original -MaxFocalLength=135 'filename.CR2'` (Canon RAW)
| Group | Name | Value after | Value before |
| :--- | :--- | :--- | :--- |
| [Canon] | MaxFocalLength | 135 mm | 0 mm |
| [Canon] | MaxFocalLength | 135 mm | 0 mm |
| [Composite] | Lens | 0.0 - 135.0 mm | 0.0 mm |
| [Composite] | Lens35efl | 0.0 - 135.0 mm (35 mm equivalent: 0.0 - 133.3 mm) | 0.0 mm (35 mm equivalent: 0.0 mm) |

### -MinFocalLength
Minimum focal length of lens. Unit is millimeter.<br>
`exiftool -overwrite_original -MinFocalLength=135 'filename.CR2'` (Canon RAW)
| Group | Name | Value after | Value before |
| :--- | :--- | :--- | :--- |
| [Canon] | MinFocalLength | 135 mm | 0 mm |
| [Canon] | MinFocalLength | 135 mm | 0 mm |
| [Composite] | Lens |  135.0 mm - 0.0 | 0.0 mm |
| [Composite] | Lens35efl | 135.0 - 0.0 mm (35 mm equivalent: 133.3 - 0.0 mm) | 0.0 mm (35 mm equivalent: 0.0 mm) |

### -FNumber
The actual F-number (F-stop) of lens when the image was taken.<br>
`exiftool -overwrite_original -FNumber=2.0 'filename.CR2'` (Canon RAW)
| Group | Name | Value after | Value before |
| :--- | :--- | :--- | :--- |
| [ExifIFD] | FNumber | 2.0 | 0 |
| [Canon] | FNumber | 2 | **0.71** |
| [Canon] | FNumber | 2 | not present |
| [Composite] | Aperture | 2.0 | Inf |
| [Composite] | HyperfocalDistance | 0.00 m | Inf m|

### -ApertureValue
(displayed as an F number, but stored as an APEX value)<br>
The actual aperture value of lens when the image was taken. To convert this value to ordinary F-number(F-stop), calculate this value's power of root 2 (=1.4142). For example, if value is '5', F-number is 1.4142^5 = F5.6.

### -AFAperture

### -DNGLensInfo

### -EffectiveMaxAperture

### -Lens
`exiftool -overwrite_original -Lens='Jupiter 11 135 mm f/4' 'filename.CR2'` (Canon RAW)
| Group | Name | Value after | Value before |
| :--- | :--- | :--- | :--- |
| [XMP-x] | XMPToolkit | Image::ExifTool 12.30 not present |
| [XMP-aux] | Lens | Jupiter 11 135 mm f/4 | not present |

### -LensInfo

### -LensModel

### -LensType
[existing (Canon) LensType values](https://exiftool.org/TagNames/Canon.html#LensType)

```
exiftool -overwrite_original -LensType='None' 'filename.CR2'` (Canon RAW)
   0 image files updated
   1 image files unchanged
```

| Group | Name | Value after | Value before |
| :--- | :--- | :--- | :--- |
| [Canon] | LensType | Unknown (0) | Unknown (0) |

### -LensID
`exiftool -overwrite_original -LensID='0' 'filename.CR2'` (Canon RAW)

| Group | Name | Value after | Value before |
| :--- | :--- | :--- | :--- |
| [XMP-x] | XMPToolkit | Image::ExifTool 12.30 | not present |
| [XMP-aux] | LensID | 0 | not present |

### -MaxApertureAtMaxFocal

### -MaxApertureAtMinFocal

### -MaxApertureValue