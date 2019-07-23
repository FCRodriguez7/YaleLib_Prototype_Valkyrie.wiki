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

#### Work Types Generator ##### 

To create a custom Valkyrie model in your application, you can use the Rails generator. For example, to generate a model named FooBar with an unordered title field and an ordered member_ids field:

`rails generate valkyrie:resource FooBar title member_ids:array`

You can namespace your model class by including a slash in the model name:

`rails generate valkyrie:resource Foo/Bar title member_ids:array`