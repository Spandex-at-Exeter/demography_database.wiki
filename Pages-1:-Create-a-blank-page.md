## Create a new template for your page

Create a .html file, for example:
```
{% extends "base.html" %}
{% import "bootstrap/wtf.html" as wtf %}
{% import "_macros.html" as macros %}

{% block title %}Demography Database{% endblock %}

{% block page_content %}

Insert your content here

{% endblock %}

{% block scripts %}
{{ super() }}
{{ pagedown.include_pagedown() }}
{% endblock %}
```

## Add it to the app route
Open views.py and add a new route specifying the URL of the new page and any methods
```
@main.route('/page_url/')
@login_required
def page_function():
    return render_template('page_template_file.html')
```
If log in is required then include this line (as used above)
```
@login_required
```

## Create a link to the newly created page on another template, for example:
```
<a href="{{ url_for('page_function') }}">Link text</a>
```

