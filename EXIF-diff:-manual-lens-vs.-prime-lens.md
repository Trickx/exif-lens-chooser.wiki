The following screenshots illustrate differences in EXIF data between a pure manual lens (no communication) and a moden prime lens (enabled communication) both mounted on a Canon 6D body. Neither the manual lens nor the M42 to Canon EF adapter communicate to the body. The goal is to identify EXIF differences to be fixed via exiftool.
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