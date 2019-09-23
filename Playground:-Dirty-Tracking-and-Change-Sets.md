Dirty Tracking avoids unwanted changes when tracking modifications of objects. Changesets allow the consolidation of object changes across many sources to ensure these changes are valid.


```ruby
ng = NextGen.new(title: "Alen")
mychangeset = MyChangeSet.new(ng)
mychangeset.valid? #false, since ng does not have member_ids

ng.member_ids = [12,11] #now give ng member_ids

mychangeset2 = MyChangeSet.new(ng)
mychangeset2.valid? #true, since both the title and member_ids fields are valid

mychangeset.changed? #false, the changeset is only aware if itself has been changed.
mychangeset.validate #(title: "newAlen")
mychangeset.changed #{title: => true}

ng.title # Alen

mychangeset.sync
ng.title # newAlen

change_set_persister = ChangeSetPersister.new(
  metadata_adapter: Valkyrie.config.metadata_adapter,
  storage_adapter: Valkyrie.config.storage_adapter
)
updated_resource = change_set_persister.save(change_set: mychangeset)
```