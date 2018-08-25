Steps to add a new column to Students table


### DB setup 

### Code change 
- add column for student commit sample
  - https://github.com/olbmarketing/olbmarketing/commit/dba0a9b1982ecc7c2b26fb290fa73ea94ddd8d65
- add migration file 
  - https://github.com/olbmarketing/olbmarketing/commit/2b680f47fc2b4c30439528193db6b2170b018687

### Step by Step 
- understand columns to add 
  - Reason for New or Return
  - Toddler to TTT
  - TTT to PS
  - Reason: TTT to PS
  - PS to PreK
  - Reason: PS to PreK
  - Reason: PreK to K
- check existing columns in schema.rb
- come up with Database column names and types to add 
  - reason_new_or_return:string
  - toddler_to_ttt:string
  - ttt_to_ps:string
  - reason_ttt_to_ps:string
  - ps_to_prek:string
  - reason_ps_to_prek:string
  - reason_prek_to_k:string
- Generate migration file:
  - `rails generate migration add_reasons_to_students dummy:string `
- Update generated migration file (db/migrate/20180819221457_add_reasons_to_students.rb): 
```
class AddReasonToStudents < ActiveRecord::Migration[5.0]
  def up
    add_column :students, :reason_new_or_return , :string
    add_column :students, :toddler_to_ttt , :string
    add_column :students, :ttt_to_ps , :string
    add_column :students, :reason_ttt_to_ps , :string
    add_column :students, :ps_to_prek , :string
    add_column :students, :reason_ps_to_prek , :string
    add_column :students, :reason_prek_to_k , :string
  end
  def down
    remove_column :students, :reason_new_or_return , :string
    remove_column :students, :toddler_to_ttt , :string
    remove_column :students, :ttt_to_ps , :string
    remove_column :students, :reason_ttt_to_ps , :string
    remove_column :students, :ps_to_prek , :string
    remove_column :students, :reason_ps_to_prek , :string
    remove_column :students, :reason_prek_to_k , :string
  end
end
```
- Migrate Database Change 
  - `rake db:migrate`
- Rearrange Column order in `students.rb`
- update changes based on previous commit sample 
- push to production 
- migrate database change in production
  - `heroku run rake db:migrate`