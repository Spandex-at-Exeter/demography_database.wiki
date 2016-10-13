# Adding/Removing a Meta Table

## Adding a Meta Table
### Creating the model and migrating the data
1. Add to the relevant JSON file in app/data-migrate folder. If the meta table is applicable to the `Population` model, for example, add as an entry in `app/data-migrate/populations.json`.

`{"Population":{"InvasiveStatusStudy":[{"status_name":"Native","status_description":"The species population is studied in its native distribution"},{"status_name":"Introduced","status_description":"The species population is studied outside of its native range"},{"status_name":"Invasive","status_description":"The species is studied outside of its native range and is invasive"},{"status_name":"NA","status_description":"Not Applicable"}]}}`

2. Add the model to the relevant section of `models.py`. In this example, the model should be added to the relevant 'Meta Tables for Population' section of the script.

        class InvasiveStatusStudy(db.Model):
            __tablename__ = 'invasivestatusstudies'
            id = db.Column(db.Integer, primary_key=True)
            status_name = db.Column(db.String(64), index=True)
            status_description = db.Column(db.Text)

            populations = db.relationship("Population", backref="invasivestatusstudies")

            @staticmethod
            def migrate():
                with open('app/data-migrate/populations.json') as d_file:
                    data = json.load(d_file)
                    json_data = data["Population"]
                    nodes = json_data["InvasiveStatusStudy"]

                    for node in nodes:
                        i = InvasiveStatusStudy.query.filter_by(status_name=node['status_name']).first()
                        if i is None:
                            i = InvasiveStatusStudy()

                        i.status_name = node['status_name']
                        i.status_description = node['status_description']

                        db.session.add(i)
                        db.session.commit()

            def __repr__(self):
                return str(self.id)

3. Add your meta table as a foreign key in the parent model.

        class Population(db.Model):
            ...
            invasive_status_study_id = db.Column(db.Integer, db.ForeignKey('invasivestatusstudies.id'))
            ...

4. Add the meta table's migrate command to the parent model's migrate command.

        @staticmethod
        def migrate():
            Ecoregion.migrate()
            Continent.migrate()
            InvasiveStatusStudy.migrate()


4. Upgrade and migrate the dabatase, using `python manage.py db upgrade` and `python manage.py db migrate` respectively.

5. Import the model in the following files, alongside the other database models:
    * `app/main/views.py`
    * `app/compadre/views.py`
    * `app/compadre/forms.py`

    Example:
    `from ..models import Permission, Role, User, Population, Ecoregion, Continent, InvasiveStatusStudy` 

6. Import the model to the relevant sections of `manage.py`
    * line 19 import
    * `def make_shell_context():
        InvasiveStatusStudy=InvasiveStatusStudy`
    * `def migrate_meta():`

7. Finally, run `python manage.py migrate_meta` to migrate the JSON data into the database.

### Adding the meta table to meta.html
1. In `main/views.py`, in the function `meta_tables_json()`, add the model name as a key with an empty array as the value to the dict within the relevant parent model. 

        meta_tables = {"Population" : {"Ecoregion" : [], "Continent" : [] , "InvasiveStatusStudy" : []}}

2. Below, add the model Queryset to the dict - this way, the code is simply easier on the eye, and much easier to debug than entering each model within the dict declaration.
    
        meta_tables["Population"]["InvasiveStatusStudy"].extend(InvasiveStatusStudy.query.all())

3. In `app/templates/meta.html`, display the values of the meta table under the parent model section. To do this, use Jinja2 templating to loop through the Queryset as accessed through `meta` dict. Check back to the model to ensure the correct field names are to be displayed.
    
        <h2>Populations</h2>
        <h3>Invasive Status Study</h3>
            {% for inv in meta.Population.InvasiveStatusStudy %}
                <code>{{ inv.status_name }}</code> : {{ inv.status_description }}<br/>
            {% endfor %}
        <hr/>

8. From here, you may need to adjust any CSV migration commands, or create form fields in `forms.py` to be handled in `views.py`. [To be expanded]