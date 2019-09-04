## Examples

#### Filtering

Lets say you want to filter the results by searching the text that contains the string "123".

    GET /example?q={"text":"123"}

Lets say you want to filter the results by searching the text that contains the string "123" and the title that contains the string "hello"

    GET /example?q={"text":"123","title":"hello"}


#### Sorting

Let's say you want to order the results by ordering the title descending.

    GET /example?sort=-title

Let's say you want to order the results by ordering the title ascending.

    GET /example?sort=title

#### Pagination

Let's say you want to limit the results by 5 entries.

    GET /example?pageSize=5

Let's say you want the next page of the results after limiting it by 5 entries.

    GET /example?pageSize=5&page=2
	
#### Selecting

Here you retrieve specifically only the title and the text of the results' objects

    GET /example?select=title,text
 
#### All together

Here you retrieve only the objects that have the string "123" in the text field. For those objects, only the fields "title" and "text" is returned sorted by title descending. The results are limited by 5 entries and you only retrieve the second page.

    GET /example?select=title,text&q={"text":"123"}&pageSize=5&page=2&sort=title
 
 