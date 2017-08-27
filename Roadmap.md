# Roadmap

We'll discuss how this project should evolve here.

## Image scanning

1. Scan images naïvely and compare against JSON database (done)

2. Segment/crop images proportionally and run OCR against regions of interest for more accurate comparison

3. Determine regions of interest automatically

4. Use template matching to identify symbols on card

5. Train the OCR system to recognize the fancier fonts

## Database

1. Use a JSON file only as source for matching (slow)

2. Convert source data to optimal format

3. Build inventory database structure

4. Develop data-access layer for OCR application