*Saving an Object*
metadata_adapter = Valkyrie::MetadataAdapter.find(:memory)
book = Book.new # => #<Book:0x007fe383479988 @id=nil, @title=[], @member_ids=[]>
book = metadata_adapter.persister.save(resource: book)
book.id # => #<Valkyrie::ID:0x007fe38353ac78 @id="692ccfd5-414a-42f9-a8d5-c1605e7baef