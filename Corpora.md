IDP4
====
Examiner: Professor Burkhard Rost, Ph.D.  
Supervisor: Juan-Miguel Cejuela  
Participants: Aleksandard Bojechvski, Rustem Bekmukhametov, Sanjeev Karn, Shpend Mahmuti

Corpus was created using keyword filters in pubmed. And tagtog.net was used.
### Statistics

#### General Statistics
Property | Statistic
---------|---------
Nr of documents | 163 
Full | 2
Abstracts | 222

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


Future Corpora
==============

### tmVar Corpus
Date: Now?

Lorem Ipsum

### Nala Corpus Baseline

* Start with IDP4 Corpus
* Used NL mentions to reduce amount
* just sentences that contain nl mentions and a second one that just contains the nl mentions itself

### Nala Corpus Final (Octobre ...)

* Start with IDP4 Corpus
* Extended with semi-supervised Learning + Bootstrapping
  * Param 1
  * Param 2
* Final


`TODO seperate pages for corpora, or not?`