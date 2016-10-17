# Adding a new field to an existing model

This is relevant if you are wishing to add a new field to an already existing model. In this example, we will be adding `gbif_taxon_key` to the `Species` model.

## How changes are made & versioning

Firstly, it is worth explaining how Flask (our Python framework) speaks to MySQL. We use SQLAlchemy as a toolkit to create tables (as models) and build relationships between them - this enables us to speak to MySQL in a less verbose and more intuitive way, versus running native MySQL commands from the application. SQLAlchemy is also an ORM - or 'Object Relational Mapper' - which basically applies Object Oriented Programming practises to databasing. This way, we can virtually make changes to the database in Python, then apply the changes to MySQL. 

When a change to the database is made, we use a migration service called Alembic to manage versions of the database and apply the changes. You will be able to see database changes in the `migrations/versions/` folder.  This system enables the user to keep track of changes, as well as being able to roll back to an earlier version if a mistake is made. Furthermore, and rather importantly, changes to the database structure can be made without risk of damaging the data within it.

## Adding a new field

1. Find the relevant model in `app/models.py`. In this case, it will be the `Species()` class.

2. It is a good idea to figure out which data type will be suitable. The most used are `Integer`, `Boolean` and `String`, but a full list can be found [here](http://docs.sqlalchemy.org/en/latest/core/types.html). In the case of `gbif_taxon_key`, we are adding an integer.

3. Construct the field within the model.

    `gbif_taxon_key = db.Column(db.Integer)`

  As the database engine is imported using `db`, we can call on that to access the relevant SQLAlchemy utilities. Here, we   declare `gbif_taxon_key` as a new column within the database, with an `Integer` data type. Other arguments can be passed within this, such as `primary_key=True` or `unique=True`. Default values can also be set this way.

## Migrating changes to the database

1. After saving `models.py`, run the following commands from terminal.

    `python manage.py db upgrade`
    `python manage.py db migrate`
  
  The `upgrade` command will bring the database up to date with the ORM. The `migrate` command will apply the changes to the database. Sometimes the commands need to be run a couple of times for changes to take effect - this is a glitch with Alembic and quite normal.

## Adding the new field to the API

1. In the `Species` model, you will be a `to_json()` method. This basically returns a dict (or, JSON object) of the queried Species entry. Simply add `gbif_taxon_key` to the dict, calling on `self.gbif_taxon_key` to return its value.

		def to_json(self, key):
		    species = {
		        'species_accepted': self.species_accepted,
		        'taxonomy' : [taxonomy.to_json(key) for taxonomy in self.taxonomies][0],
		        'traits' : [trait.to_json(key) for trait in self.traits][0],
		        'populations' : url_array(self, 'populations', key),
		        'number_populations' : len(url_array(self, 'populations', key)),
		        'gbif_taxon_key' : self.gbif_taxon_key
		    }
		    return species

## Adding the new field to migrations

If the new field is derived directly from the source COMPADRE csv, it will need to be added to the migration command. More soon.

## Adding to forms/views

Coming soon also.