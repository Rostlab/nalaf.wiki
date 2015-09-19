One of the [goals](https://github.com/carstenuhlig/thesis-alex-carsten/wiki#goals-of-2-theses-and-this-method) of this project was to determine the significance of natural language mentions, in order to decide if it is worth putting effort into improving prediction performance for such mentions. Other existing methods at the moment such as tmVar, Mutation Finder and SETH, only focus on predicting mutation mentions in standard (or semi-standard) format, which is naturally an easier task. So the motivation behind exploring natural language mention is to provide the community a tool which can handle them nicely should they provide to be significant.

In order to determine the significance of NL mentions we performed several analysis. First is finding the ratio of standard vs NL mentions in abstracts & full texts. Those statistics for different corpora can be found [here.](https://github.com/carstenuhlig/thesis-alex-carsten/wiki/Corpora#corpora)

The second analysis focused on finding the percentage of mutation mentions in natural language that don't appear as standard mention. In other words if some mention appears as both NL and standard mention withing the same text then the significance is significantly lower compared to mentions of mutations that only appear as NL mention and are not translated into a standard mention. In order to do that we manually inspected the mutation mentions of every article for two annotators from the IDP4 corpus and from the Verspoor corpus as well. For each article we recorded:
* the total number of mentions
* the number of NL mentions
* the number of NL mentions that do not exist as a standard mention within the same text

With those 3 numbers we calucated some interesting statistics which can be found in detail [here.](https://onedrive.live.com/view.aspx?resid=858C9DCB1EB1AA7!2895&app=Excel&authkey=!AE1xLyNZCjAaBjs) From the analysis we deemed important the following statistics:
* Between **32%** and **45%** (depending on corpus) of **documents** contain at least one mention that is a NL mention and is not translated into a standard mention within the same text
* Between **5%** and **12%** (depending on corpus) of **total mentions** are NL mentions that are not translated into a standard mention within the same text.

These 2 statistics, along with the first analysis, clearly demonstrate that NL mentions are significant enough.

Furthermore, when considering abstracts vs. full text the diffrence in terms of the first statistic is not 
that big, however in terms of the second statistic we have:
* Around **8%** for full texts
* Between **14%** and **19%** for abstracts 

#### Filtering of PubMED Papers Through DocSelector
##### Using High Recall Regex On Raw Text

> based on Version Commit: carstenuhlig/thesis-alex-carsten/developer/9e5e326c460ae7e24649214471cefa9df9a213ac

Results are saved in: [Results in shuffled file](https://github.com/carstenuhlig/thesis-alex-carsten/blob/develop/results/results_definers_shuffle.txt)

* Verification
  * Manual
    * by Carsten = ~70-80 % NL mentions of found Annotations
    * by Aleksandar = TODO
  * Automatic Evaluation by using IDP4 corpus ~ 20 %
  * Note: evualation for tmVar and idp4 went for overlapping annotation. could be also in same sentence but not seen.