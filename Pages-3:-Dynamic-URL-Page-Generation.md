## Dynamic app route

When specifying an app route use pointy brackets to surround the name of a variable, or in this case using int: so that this variable is an integer, this means that if anything that is not an integer will return a 404 error. This sets whatever has been entered into the URL as a variable that is placed within the brackets of the page defining function.

IDs are unique so by filtering the species by ID and using the first_or_404 method we can get the row from the species tables with the ID that matches the ID entered into the URL.

When rendering the template there must be species=species so that the template knows what data it is dealing with
```
@main.route('/species/<int:id>/overview')
def species_page(id):
    species = Species.query.filter_by(id=id).first_or_404()
    return render_template('species_template.html',species = species)
```
