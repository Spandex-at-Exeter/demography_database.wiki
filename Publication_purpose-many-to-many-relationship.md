1) I reverted the Publication to Purpose relationship to a Many-to-Many relationship, meaning that a publication can have many purposes and each purpose in the meta table can be applicable to many publications. This is done with an intermediary table called publication_purposes which doesn’t act in the same way as a model object, it is just a table that indexes the ID of a publication and the ID of its corresponding purpose in each row.

```
class Purpose(db.Model):
    __tablename__ = 'purposes'
    id = db.Column(db.Integer, primary_key=True)
    purpose_name = db.Column(db.String(64), index=True)
    purpose_description = db.Column(db.Text())

publication_purposes = db.Table('publication_purposes', db.Model.metadata,
    db.Column('id', db.Integer, primary_key=True),
    db.Column('purpose_id', db.Integer, db.ForeignKey('purposes.id')),
    db.Column('publication_id', db.Integer, db.ForeignKey('publications.id'))
)

class Publication(db.Model):
    query_class = VersionQuery
    __tablename__ = 'publications'
    id = db.Column(db.Integer, primary_key=True)
    ….
    purposes = db.relationship("Purpose",
                    secondary=publication_purposes, backref="purposes")
    ….
```

2) SQL-Alchemy is amazing because it makes this behaviour really easy when querying or migrating. In the migration script, each `publication_purpose_` field from the CSV is added to a dictionary as a value, with each key as the corresponding meta table name.

``` 
purposes = {"Comparative Demography" : data["publication_purpose_comparative_demography"],
        "Spatial Demography" : data["publication_purpose_spatial_demography"], 
        "Abiotic Impacts" : data["publication_purpose_abiotic"],
        "PVA" : data["publication_purpose_pva"],
        "Species Dynamics Description" : data["publication_purpose_species_dynamics_description"],
        "Interspecific Interactions" : data["publication_purpose_interspecific_interactions"],
        "Management Evaluation" : data["publication_purpose_management_evaluation"],
        "Methodological Advancement" : data["publication_purpose_methodological_advancement"]
        }
```
which could translate to
``` {"Comparative Demography" : 1,
        "Spatial Demography" : 1, 
        "Abiotic Impacts" : "NDY",
        "PVA" : "NDY",
        "Species Dynamics Description" : 0,
        "Interspecific Interactions" : 0,
        "Management Evaluation" : 1,
        "Methodological Advancement" : 0
        } ```
This kind of suspends it so we can loop through each one, and create a Purpose() query for each key that has the value of 1, and store it as an array. Python is really good for in-line loops and conditionals.

`queryset = [Purpose.query.filter(Purpose.purpose_name == key).first() for key, val in purposes.items() if val == 1]`

3) Finally, in Many-to-Many relationships, the collection of purposes are added as an array

`publication.purposes = queryset`