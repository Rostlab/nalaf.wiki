## Commit Messages
Scheme:

> `#NR minor/major FIXED short descriptive message`

 - **Importance of Commit** `major` for big commit and `minor` for small
  - nothing for normal sized commit
  - `major`for big commit
  - `minor`for small commit
 - **Issuenr** as `#NR`
 - `FIXED` if issue is fixed
 - **Description** in short message
   - if needed (e.g. major commit) description of sub-tasks in description

## Branches
Use **git-flow** with master, developer and feature branches.

## Dev Stack

* We use Python 3 because:
  * it will be more supported in the future
  * default use for UTF8/Unicode
  * Difficulty in writing software that works both for python 2 & 3

## Data structure / Database

* We store in a text file a list of the PMIDs that were analyzed to get sentences for annotation (with a high probablity of including mutation mentions)
* We store in ann.jsons files `who` annotated what (either `ml:` or `user` (manual)), and `confidence`. When an automatic annotation had to be manually reviewed, the list of `who` will be `ml:..., user:...`

(As for for how to filter annotations by confidence, we either do it ourselves or use possible tagtog feature)

## Resources
* https://mutalyzer.nl/description-extractor

## Clean (empty) environment test
Testing procedure for nala package. Installation and unit test testing in a clean anaconda environment.
```
conda create --no-default-packages -n cleanenv python setuptools
activate cleanenv
python setup.py install
python -m nala.download_corpora
python setup.py test
deactivate
conda env remove --name cleanenv
``` 

## brainstorming
bootstrapping module folder
---------------------------
```
root
	iteration_0
		base --> idp4
	iteration_1
		candidates
		reviewed
	iteration_2
		candidates
		reviewed
	iteration_3
		candidates
		reviewed
	stats.xls
```

algorithm for iteration n
-------------------------
* base = read in base' of iteration 0
	for i in 1..(n-1):
		rev = read in reviewed of iteration i
		base.append(rev)
* generate binary model by training with base
* generate candidates
	* using docselector to get filtered pubmedids
	* retrieve html documents of pubmedids and import them into our dataset
	* run tagger using binary model on retrieved articles
	* save retrieved articles with predictions into candidate folder
* do manual annotation by
	* using threshold module divide predicted labels into confirmed and preselected annotations (predicted: threshold)
	* importing candidates into tagtog (could be also an alternative available e.g. interactive commandline)
	* manually review imported data
	* export from tagtog into anndoc format
	* and save into reviewed folder
* do evaluation by
	* defining dataset = current base (iteration 0) + reviewed iterations (iterations 1..n)
	* do k-fold-cross-validation on the defined dataset
		* divide data into k-sets
		* repeat k times
			* train on 1..k-1
			* test on k
		* save performance (average of k x k runs)