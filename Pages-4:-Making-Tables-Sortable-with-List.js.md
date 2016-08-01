I'm considering using [dynatable](https://www.dynatable.com/) instead but list.js works for the time-being!

## Sort em!

Sort-able tables are implemented with [list.js](http://www.listjs.com/)

Here's an [example](http://www.listjs.com/examples/table) of a table made sort-able with list.js 

These lines of code import the javascript libraries:
```
<script src="{{ url_for('static', filename='list.js') }}"></script>
<script src="{{ url_for('static', filename='list.pagination.min.js') }}"></script>
```
Requirements:
* All of the search input and table must be in a div, in this example id = "species-search"
* tbody mush have class="list"
* Each of the columns must have class="insert name of column"

Add a script at the bottom, the value names includes any of the columns, by class as specified above
```
<script>
$(function() {
	var options = {
		valueNames: ['kingdom', 'phylum', 'class', 'order', 'family', 'species','growthtype'],
	};
	var userList = new List('species-search', options);
});
       
</script>
```

## Sorting columns

Insert this in the table heading, noting the kingdom must be specified in the js script as shown above.
```
<th>Kingdom <button type="button" class="sort btn btn-xs" data-sort="kingdom"> Sort </button></th>
```

## Filtering

Filtering (for example having a list of checkboxes) requires a bit more js as shown below:

```
<script>
$(function() {
	var options = {
		valueNames: ['kingdom', 'phylum', 'class', 'order', 'family', 'species','growthtype'],
	};
	var userList = new List('species-search', options);
	var activeFilters = [];
    
    //filter
    $('.filter').change(function() {
        var isChecked = this.checked;
        var value = $(this).data("value");
      
		if(isChecked){
			//  add to list of active filters
			activeFilters.push(value);
		}
		else
		{
			// remove from active filters
			activeFilters.splice(activeFilters.indexOf(value), 1);
		}
		
		userList.filter(function (item) {
			if(activeFilters.length > 0)
			{
				return(activeFilters.indexOf(item.values().growthtype)) > -1;
			}
			return true;
		});
     });
});
```

## Pagination

Add this at just after the table

```
<ul class="pagination"></ul>
```

Make these changes as show here, where page: N indicates the number shown per page

```
<script>
$(function() {
	var options = {
		valueNames: ['kingdom', 'phylum', 'class', 'order', 'family', 'species','growthtype'],
	};
        page: 20,
        plugins: [
            ListPagination({})
        ]
	var userList = new List('species-search', options);
});
       
</script>
```

## Final product

Here is the current state of the species search with a single search box which searches everything, and toggle buttons for different growth types.

```

<div id="species-search">
    <div class="form-group">

        <input type="text" class="search form-control" placeholder="Search everything" id="big_search">
    </div>
    <div class="btn-group togglers" data-toggle="buttons">
            <label class="btn btn-default">
            <input type="checkbox" class="filter" data-value="Algae"/> Algae</label>
            <label class="btn btn-default">
            <input type="checkbox" class="filter" data-value="Annual"/> Annual </label>
            <label class="btn btn-default">
            <input type="checkbox" class="filter" data-value="Bryophyte"/> Bryophyte </label>
            <label class="btn btn-default">
            <input type="checkbox" class="filter" data-value="Epiphyte"/> Epiphyte </label>
            <label class="btn btn-default">
            <input type="checkbox" class="filter" data-value="Fern"/> Fern </label>
            <label class="btn btn-default">
            <input type="checkbox" class="filter" data-value="Herbaceous perennial"/> Herbaceous perennial </label>
            <label class="btn btn-default">
            <input type="checkbox" class="filter" data-value="Liana"/> Liana </label>
            <label class="btn btn-default">
            <input type="checkbox" class="filter" data-value="Palm"/> Palm </label>
            <label class="btn btn-default ">
            <input type="checkbox" class="filter" data-value="Shrub"/> Shrub </label>
            <label class="btn btn-default">
            <input type="checkbox" class="filter" data-value="Succulent"/> Succulent </label>
            <label class="btn btn-default">
            <input type="checkbox" class="filter" data-value="Tree"/> Tree </label>
        </div>
    <hr>
    <table class="table" >
        <thead>
            <th>Growth type
                <button type="button" class="sort btn btn-xs" data-sort="growth_type"> Sort </button>
            </th>
            <th>Kingdom <button type="button" class="sort btn btn-xs" data-sort="kingdom"> Sort </button></th>
            <th>Phylum <button type="button" class="sort btn btn-xs" data-sort="phylum"> Sort </button></th>
            <th>Class <button type="button" class="sort btn btn-xs" data-sort="class"> Sort </button></th>
            <th>Order <button type="button" class="sort btn btn-xs" data-sort="order"> Sort </button></th>
            <th>Family <button type="button" class="sort btn btn-xs" data-sort="family"> Sort </button></th>
            <th>Species <button type="button" class="sort btn btn-xs" data-sort="species"> Sort </button></th>
        </thead>
        <tbody class="list">
            {% for s in species %}
                {% for taxonomy in s.taxonomies %}
                    <tr>
                        {% for trait in s.plant_traits %}
                        <td class="growthtype">{{ trait.growth_type.type_name }}</td>
                        {% endfor %}
                        <td class="kingdom" onClick="addTextTag('{{ taxonomy.kingdom }}');">{{ taxonomy.kingdom }}</td>
                        <td class="phylum">{{ taxonomy.phylum }}</td>
                        <td class="class">{{ taxonomy.tax_class }}</td>
                        <td class="order">{{ taxonomy.tax_order }}</td>
                        <td class="family">{{ taxonomy.family }}</td>
                        <td class="species"><a href="../species/{{ s.id }}/overview"><em>{{ s.species_accepted }}</em></a></td>
                    </tr>
                {% endfor %}
            {% endfor %}
        </tbody>
    </table>
    <ul class="pagination"></ul>
</div>


<script src="{{ url_for('static', filename='jquery.min.js') }}"></script>
<script src="{{ url_for('static', filename='list.js') }}"></script>
<script src="{{ url_for('static', filename='list.pagination.min.js') }}"></script>

<script>
$(function() {
	var options = {
		valueNames: ['kingdom', 'phylum', 'class', 'order', 'family', 'species','growthtype'],
        page: 20,
        plugins: [
            ListPagination({})
        ]
	};

    
	var userList = new List('species-search', options);
	var activeFilters = [];


    //filter
    $('.filter').change(function() {
        var isChecked = this.checked;
        var value = $(this).data("value");
      
		if(isChecked){
			//  add to list of active filters
			activeFilters.push(value);
		}
		else
		{
			// remove from active filters
			activeFilters.splice(activeFilters.indexOf(value), 1);
		}
		
		userList.filter(function (item) {
			if(activeFilters.length > 0)
			{
				return(activeFilters.indexOf(item.values().growthtype)) > -1;
			}
			return true;
		});
     });
    
    
    
});
       
</script>
```