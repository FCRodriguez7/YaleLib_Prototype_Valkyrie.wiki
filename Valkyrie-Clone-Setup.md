### Pre-requisites ###
1. [Solr](https://github.com/FCRodriguez7/YaleLib_Prototype_Valkyrie/wiki/Setup-Valkyrie-Prototype:-Installing-and-Running-a-Solr-Instance)
2. [Postgresql](https://github.com/FCRodriguez7/YaleLib_Prototype_Valkyrie/wiki/Setup-Valkyrie-Prototype:-Installing-and-Starting-Postgresql-Database)

### Installation by Cloning ###
1. Clone the Repository
1. `git clone git@github.com:FCRodriguez7/YaleLib_Prototype_Valkyrie.git`
1. `bundle install`
1. Start Solr service
    * Visit the "Installing and Running a Solr Instance" page for learning how to start it
1. `rails db:create`
1. `rails db:migrate`
1. Run the server with `rails s`


