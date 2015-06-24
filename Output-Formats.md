## anndoc
anndoc is a standoff format for document annotations consisting of two files:

* **plain.html**: it's the content part of the format. It's written in [polyglot markup](http://www.w3.org/TR/html-polyglot/) (XML-compatible HTML5). There are no special semantics other that every text element (paragraph, header, ...) has an unique id. These ids are used as a reference by the annotations file. `TODO explain id-generation`
    * [sample file](plain.html ~ sample file) `TODO include sample files`
    * [sample file 2](plain.html ~ sample file 2)
* [**ann.json**](ann.json)
    * [sample file 1](ann.json ~ sample file 1)

`TODO ann.json file format specified`

#### entity types for ann.json
```
e_1 = protein (entity)
e_2 = mutation (entity)
e_3 = organism (entity)
m_4 = figstabs_with_mutations (meta)
r_5 = e_1|e_2 (relation)
r_6 = e_1|e_3 (relation)
```

## Simple JSON export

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