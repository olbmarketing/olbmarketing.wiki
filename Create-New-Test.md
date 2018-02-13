Steps to create a new test 


### figure out required fields 
- student_id
- test_date
- scaled_score
- percentile_rank
- literature_key_ideas_and_details
- literature_craft_and_structure
- informational_text_key_ideas_and_details
- language_vocabulary_acquisition_and_use

### DB setup 

#### Generate db migration and related files 
`rails generate scaffold StarReadingTest student:belongs_to test_date:date scaled_score:integer percentile_rank:integer literature_key_ideas_and_details:integer literature_craft_and_structure:integer informational_text_key_ideas_and_details:integer language_vocabulary_acquisition_and_use:integer`

#### migrate db 
`rake db:migrate`

### basic UI setup for test page 

### edit controller test and make them run 

### UI update for CURD 

### Report Generation 

#### create template 

#### Create download report test and make them run 

note that will need to setup routing 

when test error shows that it goes to `set_XXX_test` before_action when it is not supposed to go there, make sure in routes.rb, the `resources XXX_test` goes after `get 'star_XXX_tests/download_report_docx'`

#### make main_doc variable texts working 

#### make chart_doc working 

#### make gender working 

### heroku DB migrate

`heroku login`

`heroku run rake db:migrate`