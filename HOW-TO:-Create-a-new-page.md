# HOW TO: Create a new page hosted on the Flask app.
## Create a new template for your page

Create a .html file, for example:
```
{% extends "base.html" %}
{% import "bootstrap/wtf.html" as wtf %}
{% import "_macros.html" as macros %}

{% block title %}Demography Database{% endblock %}

{% block page_content %}
<div class="page-header">
    <h1>Species in Compadre DB</h1>

    {% for s in species %}
        <p>{{ s.species_accepted }}</p>

    {% endfor %}
</div>

{% endblock %}

{% block scripts %}
{{ super() }}
{{ pagedown.include_pagedown() }}
{% endblock %}
```

## Add it to the app route
Open views.py and add a new route specifying the URL of the new page and any methods
```
@main.route('/species-table/')
# @login_required
def species_table():
    species = Species.query.all()

    return render_template('species_table.html', species=species)
```

## Create a link to the newly created page on another template, for example:
```
<a href="{{ url_for('api.home') }}">API</a>
```

