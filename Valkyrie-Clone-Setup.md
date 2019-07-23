### Pre-requisite for running Valkyrie using the Git clone.
> Installation fo Solr and PostgreSQL are pre-requisite for running Valkyrie using the Git clone. #

footnote installing solr and postgresql pre-requisite 

1. Clone the Repository
1. `git clone git@github.com:FCRodriguez7/YaleLib_Prototype_Valkyrie.git`
1. `bundle install`
1. Start Solr service
    * Visit the "Installing and Running a Solr Instance" page for learning how to start it
1. `rails db:create`
1. `rails db:migrate`
1. Run the server with `rails s`


