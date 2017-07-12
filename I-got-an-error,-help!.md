# Troubleshooting

***

On migration you get something like this:

```
sqlalchemy.exc.OperationalError: (OperationalError) (1366, "Incorrect string value: '\\xC2\\x82\\xC2\\x8D 4...' for column 'observations' at row 1") 'INSERT INTO matrices (uid, population_id, treatment_id, matrix_split, matrix_composition_id, seasonal, survival_issue, matrix_irreducible, matrix_primitive, matrix_ergodic, n_intervals, periodicity, matrix_criteria_size, matrix_criteria_ontogeny, matrix_criteria_age, study_id, matrix_start_year, matrix_start_month, matrix_end_year, matrix_end_month, matrix_start_season_id, matrix_end_season_id, matrix_fec, matrix_a_string, matrix_u_string, matrix_f_string, matrix_c_string, matrix_difficulty, matrix_complete, independence_origin, n_plots, plot_size, n_individuals, studied_sex_id, captivity_id, matrix_dimension, observations, class_organized, class_author, class_number, vectors_includes_na, matrix_lambda, independent, non_independence, non_independence_author, version_latest, version_original, version_ok) VALUES (%s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s)' (None, None, 3L, 'Divided', 1L, None, 0.95469300000000001, 1, 1, 1, None, u'1', 'No', 0, 1, None, u'2008', None, u'2009', None, None, None, 1, '[0 0 0 0 2.58724961;0.676375 0 0 0 0;0 0.676375 0 0 0;0 0 0.954693 0 0;0 0 0 0.954693 0.954693]', '[0 0 0 0 0;0.676375 0 0 0 0;0 0.676375 0 0 0;0 0 0.954693 0 0;0 0 0 0.954693 0.954693]', '[0 0 0 0 2.58724961;0 0 0 0 0;0 0 0 0 0;0 0 0 0 0;0 0 0 0 0]', '[0 0 0 0 0;0 0 0 0 0;0 0 0 0 0;0 0 0 0 0;0 0 0 0 0]', None, None, None, None, None, None, 5L, 1L, u'5', "Geolocations range: 29\xc2\x82\xc2\x8d 45' S to 31\xc2\x82\xc2\x8d 30' S 23\xc2\x82\xc2\x8d 30' to 25\xc2\x82\xc2\x8d E", 'c(|active|active|active|active|active|)', '|1 year|2 years|3 years|4 years|5 years|', 'c(|1|2|3|4|5|)', None, 1.315223757084577, None, None, None, 1, 1, 1)
```
Then when you created the database you might not have set the database collation to UTF8_general_ci


***

