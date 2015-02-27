## Creating RavenDB Indexes

Creation of indexes (and transformers) is performed using the ```IndexCreator``` class in RavenDB.
A common pattern is creating them on demand using a command line program (either when the application is being developed as well as when the application is deing deployed to another environment).

A challenge occurs when the application handles multiple databases and we have indexes (or transformers) that are applicable to only one of those databases.

The simplest overload of ```IndexCreator.CreateIndex()``` (the one that takes an instance of ```Assembly```) would create all indexes in all database (if invoked multiple times, one per database).
There is another overload of ```IndexCreator.CreateIndex()``` taking an instance of ```ExportProvider``` that allows more control over the indexes. Question is, how to create that instance?

## Decorate index definitions

_rvn-izr_ helps with the creation of such catalog of artifacts. To indicate which database a given index (or transformer), they can be  decorated with the ```CreateInAttribute``` attribute, which takes the name of the database they should be created in as a ```string``` argument:

```csharp
[CreateIn("my_db")]
public class Index_MyDb : AbstractIndexCreationTask<MyClass>
{
	public Index_MyDb()
	{
		// Map = ...
	}
}

[CreateIn("my_db")]
public class Transformer_MyDb : AbstractTransformerCreationTask<Exception>
{
	public Transformer_MyDb()
	{
		// TransformResults = ...
	}
}
```

## Create indexes

## Assert index definitions