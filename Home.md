Welcome to the carsten-bthesis wiki!

Introductory talk:
[Online presentation Thesis](http://1drv.ms/1KhYwKe)

![Pipeline diagram](https://www.lucidchart.com/publicSegments/view/558052b8-fcf0-4e3b-a6b4-05990a008f2c/image.png)
View the pipeline visualization externally in a bigger resolution [here.](https://www.lucidchart.com/publicSegments/view/558052b8-fcf0-4e3b-a6b4-05990a008f2c/image.png)
Editable version of the online diagram can be found [here.](https://www.lucidchart.com/invitations/accept/9236d544-8b56-46c4-9f99-62fdf18e838a) Requires to log in/create an account to Lucidchart.

## Datasets

* IDP4 (so far using alex's annotations; ideallz combining)
* tmVar
* TODO remember, 10 full text

## Resources
* https://mutalyzer.nl/description-extractor

## Dev Stack

* We use Python 3 because:
  * it will be more supported in the future
  * default use for UTF8/Unicode
  * Difficulty in writing software that works both for python 2 & 3

### Data structure / Database

* We store in a text file a list of the PMIDs that were analyzed to get sentences for annotation (with a high probablity of including mutation mentions)
* We store in ann.jsons files `who` annotated what (either `ml:` or `user` (manual)), and `confidence`. When an automatic annotation had to be manually reviewed, the list of `who` will be `ml:..., user:...`

(As for for how to filter annotations by confidence, we either do it ourselves or use possible tagtog feature)