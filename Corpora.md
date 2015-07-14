General Information
-------------------
Corpora are saved in [`resources/corpora`](https://github.com/carstenuhlig/thesis-alex-carsten/tree/develop/resources/corpora)

A List of available corpora:

Corpus name | Original Paper | publication year | Nr of Documents | Notes | Source
----------- | -------------- | --------------- | -------- | ----- | ------
IDP4 | [on rostlab](https://rostlab.org/gitlab/juanmi/idp4) | 2014 | 163 | Our **own** project; initial project | [Will be publicly available soon on tagtog.net](https://www.tagtog.net/-corpora)
tmVar | Wei C-H, Harris BR, Kao H-Y, Lu Z (2013) | 2013 | `TODO nr documents tmvar` | state of the art method based on this corpus; searching for standard mutations | [Current package, which is not the one mentioned in the paper](http://www.ncbi.nlm.nih.gov/CBBresearch/Lu/Demo/tmTools/download/tmVar/tmVarCorpus.zip)
Verspoor | `TODO Verspoor` | | | |
SETH | `TODO SETH`| | | |
MutationFinder | `TODO MutationFinder`| | | |

`TODO link each entry of table to current page right section via #header`

IDP4
====
Examiner: Professor Burkhard Rost, Ph.D.  
Supervisor: Juan-Miguel Cejuela  
Participants: Aleksandard Bojechvski, Rustem Bekmukhametov, Sanjeev Karn, Shpend Mahmuti

The result of our work is a gold standard corpus that, comparing to related corpora, additionally contains annotation of natural language mentions of mutations and relations of entities. The quality of the corpus is reflected by the high inter-annotator agreement.

Corpus was created using keyword filters in pubmed. And tagtog.net was used.

[IDP4 Corpus on Github.com](https://github.com/carstenuhlig/thesis-alex-carsten/tree/develop/resources/corpora/idp4)

### Statistics

Nr of documents : 163 


#### Natural Language specific Statistics
![ifile](http://i.imgur.com/9y94KhW.png)

**Definitions:**
* tmVarRegex: RegEx.NL file exclusive method
* tmVarComplete: full pipeline using web-service on abstracts
* Inclusive: Inclusive method just using minimum space and minimum letter attribute to filter with letter as parameter
* Carsten: Custom made exclusive method, that uses RegEx.NL partly and custom regexs'
  follows rules that standard mention is everything that has no natural language parts/phrases included (e.g. of, on, at, deletion of)

-----
[Link to definitions](https://github.com/carstenuhlig/thesis-alex-carsten/blob/master/notes/definitions.md#definitions-of-natural-language-mutation-mentions)

