Steps to create a new test 

### DB setup 

`rails generate scaffold StarReadingTest student:belongs_to test_date:date scaled_score:integer percentile_rank:integer literature_key_ideas_and_details:integer literature_craft_and_structure:integer informational_text_key_ideas_and_details:integer language_vocabulary_acquisition_and_use:integer`

`rake db:migrate`