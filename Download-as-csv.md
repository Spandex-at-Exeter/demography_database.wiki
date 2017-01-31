The way I would render the CSV output (for now, all of the data) would be to create the page that somebody requests the CSV from, (say export.html) with a matching, normal view. export.html will have a 'download' button.

Then, I would write another view that doesn't return a page, it acts more as a form request, containing something like this

```@main.route('/get_csv/', methods=['GET', 'POST'])
def get_csv():
import csv

timestamp = str(date.datetime.now())
with open(timestamp + '.csv', 'w') as csvfile:
    fieldnames = ['species_gisd_status', 'publication_purpose_comparative_demography', 'study_start' #etc]

    writer = csv.DictWriter(csvfile, fieldnames=fieldnames)
    writer.writeheader()

    matrices = Matrix.query.all()
    for matrix in matrices:
        population = matrix.population
        study = population.study
        species = study.species
        publication = study.publication
        taxonomy = species.taxonomy
        traits = species.traits

        row = {'species_gisd_status' : species.gisd_status,
         'publication_purpose_comparative_demography' : publication.purpose.purpose_name,
         'study_start' : study.start_year
         # etc
         }

        writer.writerow(row)

return timestamp + '.csv'
```

It creates the CSV and returns the csv name.

In export.html, I would create an AJAX request in jQuery, that triggers when the button is clicked. Visually, the button will display a timer while this completes. The request would asynchronously request the `get_csv` view, which will create the CSV and return the new filename to the front end. When this is successful, the button will become a download link for the returned filename.

[10:34]  
the above is pseudo code, though. The returned thing on the view might need to be JSON

[10:34]  
so `{ "filename" : "1010134.csv" }`