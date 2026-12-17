# Sources and reuse

Credit Source gallica.bnf.fr / Bibliothèque nationale de France. The Carta Pisana and the composite made from Catalan Atlas sheets 5 to 8 use Wikimedia Commons reproductions. Check the relevant file page and [Gallica conditions](https://gallica.bnf.fr/accueil/fr/html/conditions-dutilisation-de-gallica) before reusing scans, especially commercially. The measurements and the reproductions have separate provenance.

[Current paper and files](https://doi.org/10.5281/zenodo.24044644) · [Study map](https://maps.tristanhotham.com/portolan-charts/)

[Scan source index](SCAN_SOURCES.csv) lists the corresponding Commons file records and their public domain labels. Keep the provider credit with each copy.

## Identifying the chart crops

Source gallica.bnf.fr / Bibliothèque nationale de France. Gallica permits non-commercial reuse of its public-domain BnF reproductions with source acknowledgement. Check its conditions before commercial use. The study’s CC BY 4.0 grant covers the author’s own contributions, including measurements and original graphics. It does not grant rights over scans, image tiles or the reproduced portions of figures.

The [scan register](https://github.com/Tristan-Hotham/portolan-charts/blob/main/SCAN_SOURCES.csv) identifies the Carta Pisana (GE B-1118) and the four Catalan Atlas panels (Espagnol 30, sheets 5–8). It links each Commons record, gives the comparison JPEG checksum and lists pixel coordinates from the top left. The Carta Pisana uses the full frame. The Catalan crops use half-resolution JPEGs, aligned at the top and joined west to east. The analytical correction for the overlap between sheets 6 and 7 is separate from the display. The Jomard facsimile was used to read names.

The published top-zoom tiles were compared with the corresponding Commons scans using the offsets in [images.json](https://github.com/Tristan-Hotham/portolan-charts/blob/main/data/images.json). Samples begin one pixel inside each crop and step by 17 pixels horizontally and 19 vertically. Pearson correlations of mean RGB intensity were 0.981–0.996, falling below 0.46 with a 75-pixel horizontal shift. This identifies the image content with high confidence. The checksums identify the comparison copies, since the original intermediate JPEGs were unavailable for a byte comparison.

[Gallica conditions](https://gallica.bnf.fr/accueil/fr/html/conditions-dutilisation-de-gallica)
