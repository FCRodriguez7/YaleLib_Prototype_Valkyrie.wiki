# Blacklight Installation 
## Dependency Versions 
1. Ruby 2.5+ 
1. Rails 5.1 - 5.2.3  (6+ does not work with Blacklight) 
1. Bundler 1.16+ 
 
### Conventional Configuration 
1. Create new rails project `rails new <project_name> -d postgresql`
1. Add Blacklight to the Gemfile  ```
gem ‘blacklight’``` 
1. Run ```bundle install``` 
1. Use ```rails generate blacklight:install --solr_version=7.7.1``` 
1. ```rails db:create```
1. ```rails db:migrate```
 
***

### Alternative Configuration 
```rails new <project-name> -m https://raw.github.com/projectblacklight/blacklight/master/template.demo.rb -d postgresql``` 
<br/>
```rails generate blacklight:install --solr_version=7.7.1 ```
 
Note: Alternative configuration includes the addition of the blacklight gem to the Gemfile,  the generation of the rake task, and the database migration.  
 
