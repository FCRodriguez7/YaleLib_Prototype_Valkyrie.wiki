Welcome to the YaleLib_Prototype_Valkyrie wiki!

# NextGen Digital Collection – Setup 
 
## Dependency Versions 
1. Ruby 2.5+ 
1. Rails 5.1 - 5.2.3  (6+ does not work with Blacklight) 
1. Bundler 1.16+ 
1. Java SE Runtime Environment 1.8+ 
1. Postgresql 11.3 
 
### 5). PostgreSQL Installation  ###
#### Install and run postgresql using homebrew: ####
1. Type ```brew install postgresql``` into the terminal 
1. To start postgresql:
       ```brew services start postgresql```
1. To stop postgresql:
       ```brew services stop postgresql```

### 6). Valkyrie ###
#### Installation #####
To your application's Gemfile add this line: <br/>
```gem ‘valkyrie’ ```\
And then execute: 
1. ```bundle```
1. ```bin/rails valkyrie_engine:install:migrations && bin/rails db:migrate```

#### Configure Adapters ####
The code in `config/valkyrie.yml` defines which metadata and storage adapter valkyrie uses in each environment.
The following code, is what is that file:
```ruby
development:
  metadata_adapter: postgres
  storage_adapter: disk

test:
  metadata_adapter: memory
  storage_adapter: memory

production:
  metadata_adapter: memory
  storage_adapter: memory 
```
#### Configure Initializers ####
The code in the [valkyrie.rb](https://github.com/FCRodriguez7/YaleLib_Prototype_Valkyrie/blob/master/config/initializers/valkyrie.rb) is the initializer that registers metadata adapters and storage adapters. 

The initializer [valkyrie.rb](https://github.com/FCRodriguez7/YaleLib_Prototype_Valkyrie/blob/master/config/initializers/valkyrie.rb) registers three ```Valkyrie::MetadataAdapter``` instance for storing metadata: 
  * :postgres which stores metadata in a PostgreSQL database.
   ```Valkyrie::MetadataAdapter.register(
    Valkyrie::Persistence::Postgres::MetadataAdapter.new,
    :postgres
   )
  ```
  * :memory which stores metadata in an in-memory cache
   ```Valkyrie::MetadataAdapter.register(
    Valkyrie::Persistence::Memory::MetadataAdapter.new,
    :memory
   )
  ```
  * :solr which stores metadata in a Solr Index in a custom ```resource_indexer```
   ```connection = RSolr.connect :url => 'http://127.0.0.1:8983/solr/valkyrie'
       Valkyrie::MetadataAdapter.register(
       Valkyrie::Persistence::Solr::MetadataAdapter.new(
       connection: connection,
       resource_indexer: Valkyrie::Persistence::Solr::CompositeIndexer.new(
         Valkyrie::Indexers::AccessControlsIndexer,
         Indexers::CommonSchemaIndexer
        )
      ),
      :solr
     )

     Valkyrie::MetadataAdapter.register(
      Valkyrie::AdapterContainer.new(
        persister: Valkyrie::Persistence::CompositePersister.new(
         Valkyrie.config.metadata_adapter.persister,
         Valkyrie::MetadataAdapter.find(:solr).persister
        ),
       query_service: Valkyrie.config.metadata_adapter.query_service
      ),
      :my_composite_persister
     )
   ```
The [CommonShemaIndexer](https://github.com/FCRodriguez7/YaleLib_Prototype_Valkyrie/blob/master/app/models/indexers/common_schema_indexer.rb)(app/models/indexers/Common_Schema_Indexer.rb) must provide a ```to_solr ```method:
   ```def to_solr
      return {} unless decorated_resource.try(:human_readable_type)
      {
       xxx_ssi: decorated_resource.xxx,
      }
    end
   ```
The initializer [valkyrie.rb](https://github.com/FCRodriguez7/YaleLib_Prototype_Valkyrie/blob/master/config/initializers/valkyrie.rb) also registers two ```Valkyrie::StorageAdapter``` instance: 
  * :memory which stores files in an in-memory cache
  * :disk which stores files on disk

More information: 
  * [Combining Persistence & Indexing](https://github.com/samvera/valkyrie/wiki/Combining-Persistence-&-Indexing)
  * [Sample initializer](https://github.com/samvera/valkyrie)
  * [Custom Indexing](https://github.com/samvera/valkyrie/wiki/Custom-Indexing)


#### Work Types Generator ##### 

To create a custom Valkyrie model in your application, you can use the Rails generator. For example, to generate a model named FooBar with an unordered title field and an ordered member_ids field:

`rails generate valkyrie:resource FooBar title member_ids:array`

You can namespace your model class by including a slash in the model name:

`rails generate valkyrie:resource Foo/Bar title member_ids:array`

#### Creating and Loading Valkyrie Objects ####
In terminal type: 

``` rails c ```
```ruby
# initialize a metadata adapter 
  adapter = Valkyrie::MetadataAdapter.find(:postgres) 

# create an object 
  object1 = ModelName.new field1: 'xxx', field2: 'xxx' 
  object1 = adapter.persister.save(resource: object1) 

# load an object from the database 
  object2 = adapter.query_service.find_by(id: object1.id) 

# load all objects 
   objects = adapter.query_service.find_all 

# load all MyModel objects 
  Valkyrie.config.metadata_adapter.query_service.find_all_of_model(model: ModelName) 
```
#### Draper Information ####
Draper is a library used by Valkyrie for decorations. Decorations are used to implement presentation logic without having to implement that logic inside a model.\
Decorators are the ideal place to:

* Format complex data for user display
* Define commonly-used representations of an object, like a `name` method that combines `first_name` and `last_name attributes`
* Mark up attributes with a little semantic HTML, like turning a url field into a hyperlink
> More information: https://github.com/drapergem/draper


Add in explanation of decorators (Frederick)