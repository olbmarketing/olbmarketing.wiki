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
- come up with Database columns to add 
  - reason_new_or_return
  - toddler_to_ttt
  - ttt_to_ps
  - reason_ttt_to_ps
  - ps_to_prek
  - reason_ps_to_prek
  - reason_prek_to_k
- `rails generate migration add_columns_to_students `