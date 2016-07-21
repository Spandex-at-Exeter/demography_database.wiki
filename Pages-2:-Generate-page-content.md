# Generating Page Content
## Basic HTML
Writing a webpage in a template is much the same as using normal HTML mark-up to create the page, for example using h1 for titles:
```
<h1>Page title</h1>
```
If you need ideas or guides to using HTML use the [w3schools.com reference](http://www.w3schools.com/html/default.asp)

## Getting information from the database
Depending on how the page class is defined, there may be information from which you can generate a page. For example, this page defined in **views.py** (not in the page template) queries the database for all species and returns it so that it can be used when rendering the template:
```
@main.route('/page_url/')
# @login_required
def page_function():
    species = Species.query.all()

    return render_template('page_template_file.html', species = species)
```
## Using Jinja2 syntax
This means when you creating the template you can use jinja2 syntax to generate content, for example this page_content block has a heading (h1) and generates a list of all the species in the database as subheadings (h2). Notice how it iterates through species (which contains all information about that species) then we can get it to return just the *species_accepted* with the *s.species_accepted* syntax.
```
{% block page_content %}
    <h1>Species in Compadre DB</h1>
    {% for s in species %}
        <h2>{{ s.species_accepted }}</h2>

    {% endfor %}
{% endblock %}
```
We could then get it to do a nested loop and iterate through taxonomic information like this:
```
{% block page_content %}
    <h1>Species in Compadre DB</h1>

    {% for s in species %}
        <h2><em>{{ s.species_accepted }}</em></h2>
            <h4>Taxonomy</h4>
            {% for taxonomy in s.taxonomies %}
                <ul>
                    <li><strong>Genus</strong> : {{ taxonomy.genus }}</li>
                    <li><strong>Family</strong> : {{ taxonomy.family }}</li>
                </ul>
            {% endfor %}

    {% endfor %}
{% endblock %}
```
Which would generate a page_content block looking something like this:
![](http://i.imgur.com/wjojYqs.png)

Or how about rendering it as a table:
```
{% block page_content %}
    <table style="width:100%">
        <tr>
            <th>Species Name</th>
            <th>Genus</th>
            <th>Family</th>        
        </tr>
    {% for s in species %}
        {% for taxonomy in s.taxonomies %}
        <tr>
            <td><em>{{ s.species_accepted }}</em></td>

             <td>{{ taxonomy.genus }}</td>
             <td>{{ taxonomy.family }}</td>
        </tr>
        {% endfor %}

    {% endfor %}
    </table>
{% endblock %}
```
![](http://i.imgur.com/QsJQADG.png)
