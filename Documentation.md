## Conditional Random Fields
### Basic information
* Very deep tutorial. Contains lots of mathematics. But easy to understand, if to aim for full understanding of CRF.
  [Tutorial by Charles Sutton and Andrew Cullom as PDF](http://people.cs.umass.edu/~mccallum/papers/crf-tutorial.pdf)
* My presentation about CRF, which is very superficial, but lets you get an idea of CRF.
  [CRF presenation at docs.google.com](https://docs.google.com/presentation/d/1Sq9a-y_2WW3I7gXBK-IUZx6eNG7vhJO1UfwX7MqWdgc/pub?start=false&loop=false&delayms=5000)

### Mixed List
[#22] include @abjochevski has a nice list of relevant information

## Python
Some good links
* [The Hitchhiker’s Guide to Python!](http://docs.python-guide.org/en/latest/) - teaches pythonic way of writing good code (easy, structured, efficient code)

## Commit Messages
 - **Importance of Commit** (e.g. small or big commit) e.g. "(NR)" with lower number being more important or lower number being more important or "@importance" or "!!!" vs "!!" vs "!" or "big" vs "small"
 - **Related Issue Task** preferable with Issue Number e.g. "#NR"
   - **Topic** Related
   - Small **short name**
     - **label** by "@label" (e.g. @bug)
     - label could be related person "@carstenu...."
 - **Description** in Main description of commit mesage

## `ann.json` File format

### Legend for ann.json files
```
e_1 = protein (entity)
e_2 = mutation (entity)
e_3 = organism (entity)
m_4 = figstabs_with_mutations (meta)
r_5 = e_1|e_2 (relation)
r_6 = e_1|e_3 (relation)
```

## `test.py` Script
### Aim
Try definitions and get dataset. 

### Data Structure

```python
documents = {
	'pubmedid' : { # one document
		'part_id' : 'raw_text',
		'counter' : 'counter_of_position_in_text', # to sort text instead of using the part_id
		'annotations' : [ # one annotation that is in part 'part_id'
			{
				'text' : 'mutation_mention_text',
				'start' : 'start_pos_char in part of mutation mention',
				'end' : 'end_pos_char in part of mutation mention',
				'prob' : '0-1 (with 1 being annotated mutation mention)'
			}, # might be more annotation in that part
		]
	}
}
```
