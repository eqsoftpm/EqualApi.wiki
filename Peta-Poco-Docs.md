## Define your entities

```C#
public class Article
{
    public long Id { get; set; }
    public string Title { get; set; }
    public DateTime DateCreated { get; set; }
    public bool Draft { get; set; }
    public string Content { get; set; }
}
```


## Create an instance of PetaPoco

```c#
var db = new PetaPoco.Database("connectionStringName");
```
_Connection string defined in config file with the name 'connectionStringName' will be used_


or

```c#
var db = new PetaPoco.Database();
```
_First connection string defined in config file will be used_

or

```c#
var db = new PetaPoco.Database("connectionString","providerName");
```

_"connectionString" and "providerName" specified will be used_


Example
```c#
var db = new PetaPoco.Database(@"Data Source=.\SQLEXPRESS;Initial Catalog=DEMODB;User ID=SA","System.Data.SqlClient");
```

For more information about instantiating PetaPoco, see [ways to instantiate PetaPoco](https://github.com/CollaboratingPlatypus/PetaPoco/wiki/Ways-to-instantiate-PetaPoco) 




## Query for all articles

```c#
foreach (var a in db.Query<article>("SELECT * FROM Articles"))
{
    Console.WriteLine($"{a.Id} - {a.Title}");
}
```



## To query a scalar:

```c#
long count = db.ExecuteScalar<long>("SELECT Count(*) FROM articles");
```



## Or, to get a single record:

```c#
var a = db.SingleOrDefault<article>("SELECT * FROM articles WHERE article_id=@0", 123))
```



## Save an entity
```c#
var article = new Article { Title = "Our first entry", DateCreated = DateTime.UtcNow(), Content = "Some content..." };

db.Save("Articles", "Id", article);
// With more advanced mapping, you could have called db.Save(article);
```

## Inserts, Updates 

PetaPoco has helpers for insert, update and delete operations.

To insert a record, you need to specify the table and its primary key:

```c#
// Create the article
var a=new article();
a.title="My new article";
a.content="PetaPoco was here";
a.date_created=DateTime.UtcNow;

// Insert it
db.Insert("articles", "article_id", a);

// by now a.article_id will have the id of the new article

```

Updates are similar:

```c#
// Get a record
var a = db.SingleOrDefault<article>("SELECT * FROM articles WHERE article_id=@0", 123);

// Change it
a.content = "PetaPoco was here again";

// Save it
db.Update("articles", "article_id", a);
```

Or you can pass an anonymous type to update a subset of fields. In this case only the article's title field will be updated.

```c#
db.Update("articles", "article_id", new { title="New title" }, 123);
```


## Delete the article

```c#
db.Delete("Articles", "Id", article.Id);

// Or 
db.Delete("Articles", "Id", article);

// With more advanced mapping, you could have called 
db.Delete(article);
```


## Non-query Commands

To execute non-query commands, use the Execute method

```c#
db.Execute("DELETE FROM articles WHERE draft<>0");
```



## Paged Fetches

PetaPoco can automatically perform paged requests.

```c#
var result = db.Page<article>(1, 20, // <-- page number and items per page
        "SELECT * FROM articles WHERE category=@0 ORDER BY date_posted DESC", "coolstuff");
```

In return you'll get a PagedFetch object:

```c#
public class Page<T> where T:new()
{
    public long CurrentPage { get; set; }
    public long ItemsPerPage { get; set; }
    public long TotalPages { get; set; }    
    public long TotalItems { get; set; }    
    public List<T> Items { get; set; }
}
```

Behind the scenes, PetaPoco does the following:  

1. Synthesizes and executes a query to retrieve the total number of matching
1. Modifies your original query to request just a subset of the entire record set

You now have everything to display a page of data and a pager control all wrapped up in one handy little object!


## Query vs Fetch

The Database class has two methods for retrieving records Query and Fetch. These are pretty much identical except Fetch returns a List<> of POCO's whereas Query uses yield return to iterate over the results without loading the whole set into memory.


## Decorating Your POCOs

In the above examples, it's a pain to have to specify the table name and primary key all over the place, so you can attach this info to your POCO:

```c#
// Represents a record in the "articles" table
[PetaPoco.TableName("articles")]
[PetaPoco.PrimaryKey("article_id")]
public class article
{
    public long article_id { get; set; }    
    public string title { get; set; }    
    public DateTime date_created { get; set; }    
    public bool draft { get; set; }    
    public string content { get; set; }
}
```

Now inserts, updates and deletes get simplified to this:

```c#
// Insert a record
var a = new article();
a.title = "My new article";
a.content = "PetaPoco was here";
a.date_created = DateTime.UtcNow;
db.Insert(a);

// Update it
a.content = "Blah blah";
db.Update(a);

// Delete it
db.Delete(a);

//There are also other overloads for Update and Delete:

// Delete an article
db.Delete<article>("WHERE article_id=@0", 123);

// Update an article
db.Update<article>("SET title=@0 WHERE article_id=@1", "New Title", 123);
```

You can also tell it to ignore certain fields:

```c#
public class article
{
    [PetaPoco.Ignore]   
    public long SomeCalculatedFieldPerhaps { get; set; }
}
```

Or, perhaps you'd like to be a little more explicit. Rather than automatically mapping all columns you can use the `ExplicitColumns` attribute on the class and the `Column` to indicate just those columns that should be mapped.

```c#
// Represents a record in the "articles" table
[PetaPoco.TableName("articles")]
[PetaPoco.PrimaryKey("article_id")]
[PetaPoco.ExplicitColumns]
public class article
{
    [PetaPoco.Column] 
    public long article_id { get; set; }    
    [PetaPoco.Column] 
    public string title { get; set; }    
    [PetaPoco.Column] 
    public DateTime date_created { get; set; }    
    [PetaPoco.Column] 
    public bool draft { get; set; }    
    [PetaPoco.Column] 
    public string content { get; set; }
}
```


## Mapping attributes

**TableName**

Is an attribute, which when applied to a Poco class, specifies the DB table name which it maps to.

```c#
[TableName("OrderLines")]
```


**PrimaryKey**

Is an attribute, which when applied to a Poco class, specifies the primary key column. Additionally, specifies whether the column is auto incrementing and the optional sequence name for Oracle sequence columns.

```c#

 [PrimaryKey("Id")]
// or

[PrimaryKey("Id", AutoIncrement = false)]

```


**ExplicitColumns**

Is an attribute which, when applied to a Poco class, states all columns must be explicitly mapped using either the Column or ResultColumn attribute.

```c#
[ExplicitColumns]
```


**Column**

Is an attribute which can decorate a Poco property to mark the property as a column. It may also optionally supply the DB column name.

Note: when no column name is supplied and the Convention mapper is being used, the property name is passed through the InflectColumnName hook.

```c#

[Column]
public int Id { get; set; }

// or

[Column("CreatedTime")]
public DateTime CreatedOn { get; set; }


```

**ResultColumn**

Is an attribute which can decorate a Poco property as a result only column. A result only column is a column that is only populated in queries and is not used for updates or inserts operations.

Note: By default, ResultColumns are not included in auto-generated SQL. To read a ResultColumn from the database, you must either specify IncludeInAutoSelect.Yes when applying the attribute, or build the SELECT statement yourself and specify the columns you want.


```c#

[ResultColumn]
public int Name{ get; set; }

// or

[ResultColumn("CreatedUser")]
public string CreatedBy { get; set; }


```



**Ignore**

Is an attribute which can decorate a Poco property to ensure PetaPoco does not map column and therefore ignores the column.

```c#
[Ignore]
public List<OrderLine> Items { get; set; }
```


## Example Pocos/Mappings

```c#

    [ExplicitColumns]
    [TableName("Orders")]
    [PrimaryKey("Id")]
    public class Order
    {
        [Column]
        public int Id { get; set; }

        [Column]
        public Guid PersonId { get; set; }

        [Column]
        public string PoNumber { get; set; }

        [Column]
        public DateTime CreatedOn { get; set; }

        [Column("CreatedUser")]
        public string CreatedBy { get; set; }

        [Ignore]
        public List<OrderLine> Items { get; set; }

    }

```

```c#
    [TableName("OrderLines")]
    [PrimaryKey("Id")]
    public class OrderLine
    {
        [Column]
        public int Id { get; set; }

        [Column]
        public int OrderId { get; set; }

        [Column(Name = "Qty")]
        public short Quantity { get; set; }

        [Column]
        public decimal SellPrice { get; set; }

        [ResultColumn]
        public decimal Total { get; set; }
    }

```


