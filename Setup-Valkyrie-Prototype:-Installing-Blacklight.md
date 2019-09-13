# Blacklight Installation 
## Dependency Versions 
1. Ruby 2.5+ 
1. Rails 5.1 - 5.2.3  (6+ does not work with Blacklight) 
1. Bundler 1.16+ 
1. Installation of Postgres 11.3

If you don't have ruby installed:
   1. `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
   1. `brew install rbenv`
   1. Do the additional commands that is printed after rbenv is installed
   1. `rbenv install 2.5.3`
   1. `rbenv global 2.5.3`
   1. `gem install rails -v 5.2.3`
   1. `gem install bundler`
 
### Conventional Configuration 
1. Create new rails project `rails _5.2.3_ new <project_name> -d postgresql`
1. Add Blacklight to the Gemfile  ```
gem ‘blacklight’``` 
1. Run ```bundle install``` 
1. Use ```rails generate blacklight:install --solr_version=7.7.1``` 
***

### Alternative Configuration 
```rails _5.2.3_ new <project-name> -m https://raw.github.com/projectblacklight/blacklight/master/template.demo.rb -d postgresql``` 
<br/>
```rails generate blacklight:install --solr_version=7.7.1 ```
 
Note: Alternative configuration includes the addition of the blacklight gem to the Gemfile,  the generation of the rake task, and the database migration.  
 
