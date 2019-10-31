Proposed tables for database

 users |  |  |  |  |  |  |  |
--- | --- | --- | --- | --- | --- | --- | ---
id | name | email | password | strava_id | access_token | access_token_expiry | refresh_token  |

 bikes |  |  |  |
--- | --- | --- | ---
id | bike_name | miles_done | user_id

 components |  |  |  |  |
--- | --- | --- | --- | ---
id | comp_name | miles_done | max_miles | bike_id

Once rails db:migrate is run. Ensure that the tables are also on your test environment by typing: ```rake db:migrate``` and ```RAILS_ENV=test rake db:migrate```