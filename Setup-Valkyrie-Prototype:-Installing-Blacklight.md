# Blacklight Installation 
### Conventional Configuration 
1. Create new rails project ‘rails new <project_name> -d postgresql` 
1. Add Blacklight to the Gemfile  ```ruby
gem ‘blacklight’``` 
1. Run ```bundle install``` 
1. Use ```rails generate blacklight:install --solr_version=7.7.1``` 
1. ```rails db:migrate```
1. Change the database name in the database.yml. 
> E.g. development db for development enviroment 

1. Run: ```bin/rails db:migrate RAILS_ENV=development ```
 
***

### Alternative Configuration 
```rails new <project-name> -m https://raw.github.com/projectblacklight/blacklight/master/template.demo.rb -d postgresql``` 
<br/>
```rails generate blacklight:install --solr_version=7.7.1 ```
 
Note: Alternative configuration includes the addition of the blacklight gem to the Gemfile,  the generation of the rake task, and the database migration.  
 
