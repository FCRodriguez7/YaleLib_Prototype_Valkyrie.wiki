Dirty Tracking is when modifications of objects are tracked, to avoid making unwanted changes.  



```ruby
ng = NextGen.new(title: "Alen")
mychangeset = MyChangeSet.new(ng)
mychangeset.valid? #false, since ng does not have member_ids

ng.member_ids = [12,11] #now give ng member_ids

mychangeset2 = MyChangeSet.new(ng)
mychangeset2.valid? #true, since both the title and member_ids fields are valid

mychangeset.changed? #false, the changeset is only aware if itself has been changed.
```