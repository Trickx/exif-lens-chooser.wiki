### Intorduction
In the following, differences in EXIF data between a pure manual lens (no communication) and a modern prime lens (enabled communication) are identified. Both lenses were mounted on a Canon 6D body. Neither the manual lens nor the M42 to Canon EF adapter communicate to the body. The [exiftool by Phil Harvey](https://exiftool.org/) is utilized to identify differences and to fix them.

### Identified EXIF Tags
| EXIF Group | exiftool Parameter | exiftool | static/dynamic Parameter | Comments |
| :--- | :--- | :---: | :---: | :--- |
| ExifIFD, Canon | -FNumber | &#10003; | dynamic | The actual F-number (F-stop) of lens when the image was taken. |
| ExifIFD | -ApertureValue | &#10003; | dynamic | The actual aperture value of lens when the image was taken.<br>Displayed as an F number.|
| ExifIFD | -FocalLength | &#10003; | static/dynamic | The actual focal length when the image was taken.<br>Static for prime lenses. Dynamic for zoom lenses. |
| ExifIFD | -LensInfo | &#10003; | static | Focal length range and maximum aperture e.g. "70 mm f/2"|
| ExifIFD, Canon | -LensModel | &#10003; | static | Lens name (free text) e.g.  "70mm F2.8 DG MACRO | Art 018".<br>May differ from LensType. |
| Canon | -MaxFocalLength | &#10003; | static | Maximum focal length of lens.<br>Equal to MinFocalLength for primes. |  
| Canon | -MinFocalLength | &#10003; | static | Minimum focal length of lens.<br>Equal to MaxFocalLength for primes. |  
| Canon | -LensType | &#10003; | static | Lens name (free text) e.g.  "Sigma 14-24mm f/2.8 DG HSM | A or other Sigma Lens".<br>May differ from LensInfo. |
| [Canon] | -MaxAperture | &#10003; | static | Maximum aperture of lens e.g. "2.8".
| [Canon] | -MinAperture | &#10003; | static | Minimum aperture of lens e.g. "23". 

### Composite Tags
The values of the composite tags are derived from the values of other tags. These are convenience tags which are calculated after all other information is extracted.  [Doc at exiftool](https://exiftool.org/TagNames/Composite.html)
| EXIF Group | Name | 
| :--- | :--- | 
| Composite | Lens |
| Composite | LensID |
| Composite | Lens35efl |
| Composite | FocalLength35efl |
| Composite | HyperfocalDistance |

### EXIF Anylysis
The following screenshots illustrate differences in EXIF data between a pure manual lens (no communication) and a modern prime lens (enabled communication) both mounted on a Canon 6D body. Neither the manual lens nor the M42 to Canon EF adapter communicate to the body.
The EXIF export was created via `exiftool -a -G1 -s`

Green rectangles indicate differences caused by missing lens information (aperture, focal length, ...).<br>
The red rectangle indicates a surprise. I don't understand the source of the given information.

[[/images/exif_diff_manual_vs_prime_01.png|EXIF_diff_01]]

[[/images/exif_diff_manual_vs_prime_02.png|EXIF_diff_02]]

[[/images/exif_diff_manual_vs_prime_03.png|EXIF_diff_03]]

[[/images/exif_diff_manual_vs_prime_04.png|EXIF_diff_04]]

[[/images/exif_diff_manual_vs_prime_05.png|EXIF_diff_05]]

[[/images/exif_diff_manual_vs_prime_06.png|EXIF_diff_06]]

[[/images/exif_diff_manual_vs_prime_07.png|EXIF_diff_07]]

[[/images/exif_diff_manual_vs_prime_08.png|EXIF_diff_08]]

[[/images/exif_diff_manual_vs_prime_09.png|EXIF_diff_09]]

[[/images/exif_diff_manual_vs_prime_10.png|EXIF_diff_10]]

[[/images/exif_diff_manual_vs_prime_11.png|EXIF_diff_11]]