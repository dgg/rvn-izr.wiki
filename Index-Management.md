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

## Create database-specific indexes

For the creation of indexes, the ```Indexes``` generator can be used to build the catalog that will be passed to the RavenDB API.

The generation process begins by selecting where to scan for index (or transformer) definitions. For such purpose we can use several methods:

* ```.ContainedIn()``` scan the definitions contained in the specified assemblies
* ```.ContainedBesides()``` scan the definitions contained in the assemblies in which the specified types are defined

The generation process ends by specifying a database name. For an index (or transformer) to be included in the generation, the name of the database needs to match the value specified in the ```CreatedInAttribute``` (a corollary of this is that the artifact has to be decorated with the attribute):

* ```.For()``` returns a catalog, ready to be used by RavenDB with 
* ```.Select()``` returns a collection of types, which can be further manipulated and passed onto the RavenDB API

A common usage would be:

```csharp
string aDatabase = "a_database";

IDocumentStore initializedStore = new DocumentStore()
{
	DefaultDatabase = aDatabase
};

ExportProvider export = Indexes.ContainedBesides(typeof(IndexesTester))
	.For(aDatabase);

IndexCreation.CreateIndexes(export, initializedStore);
```

## Assert index definitions

It is a good idea that whenever automation is used to generate the indexes, some tests are in place to check that such automation will do what is expected and prevent ugly surprises after deployment. For example, it might be a good idea to check which index (and transformer) definitions are decorated (or not) with the attribute.

For such purpose the ```Indexes``` generator can return the list of indexes (and transformers) that are not decorated with ```CreateInAttribute```:

```csharp
var notDecoratedIndexes = Indexes.ContainedBesides(typeof(IndexesTester))
	.NotDecorated();

// using NUnit assertions
Assert.That(notDecoratedIndexes, Is.Empty);
```