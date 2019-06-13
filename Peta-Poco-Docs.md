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



## Save an entity
```c#
var article = new Article { Title = "Our first entry", DateCreated = DateTime.UtcNow(), Content = "Some content..." };

db.Save("Articles", "Id", article);
// With more advanced mapping, you could have called db.Save(article);
```


## Mapping Your POCOs

By default no mapping is required. It will be assumed that the table name will be the class name and the primary key will be 'Id' if its not specified.


Basic mapping is done via attributes. The most used ones are:

**TableName**

This takes a `name` parameter which indicates the table for which the Poco class will be mapped to.

```c#
[TableName("OrderLines")]
```


**PrimaryKey**

This has a `columnName` parameter which takes the column name of the primary key for the table. Multiple primary keys can be specified by separating the columns with a comma. There is also an `autoIncrement` property which is used to indicate whether the primary key column is auto incremented e.g. identity column in Sql Server. By default this is true. For Oracle there is also a `sequenceName` property which will be used when inserting data with Oracle.

```c#

 [PrimaryKey("Id")]

// or

[PrimaryKey("Id", autoIncrement=false)]

// or (Multiple primary keys)

[PrimaryKey("Id,RowId", autoIncrement=false)]

```


**ExplicitColumns**

Is an attribute which, when applied to a Poco class, states all columns must be explicitly mapped using either the `Column` or `ResultColumn` attribute.

```c#
[ExplicitColumns]
```


**Column**

This attribute can decorate a Poco property to mark the property as a column. It may also optionally supply the DB column name. This attribute is usually used if the column name does not match the property name.


```c#

[Column]
public int Id { get; set; }

// or

[Column("NOS")]
public float Quantity { get; set; }


```

**ResultColumn**

Is an attribute which can decorate a Poco property as a result only column. A result only column is a column that is only populated in queries and is not used for updates or inserts operations.

Note: By default, `ResultColumns` are not included in auto-generated SQL. To read a `ResultColumn` from the databasebuild the SELECT statement yourself and specify the columns you want.


```c#

[ResultColumn]
public int Name{ get; set; }

// or

[ResultColumn("Name")] // Result column
public string ProductName { get; set; }

```



**Ignore**

Is an attribute which can decorate a Poco property to ensure PetaPoco does not map column and therefore ignores the column.

```c#
[Ignore]
public List<OrderItem> Items { get; set; }
```

## Example Pocos/Mappings

```c#

    [TableName("PRODUCTS")]
    [PrimaryKey("ID",autoIncrement=false)]
    class Product
    {

        
        public int Id { get; set; }

        public string Name { get; set; }

        public float Price { get; set; }

        public float Stock { get; set; }
               
        
    }


    [ExplicitColumns]
    [TableName("ORDERITEMS")] // table name
    [PrimaryKey("ID, ORDID", autoIncrement = false)] // composite primary key
    class OrderItem
    {


        [Column("ORDID")]
        public int OrderId { get; set; }

        [Column("ID")]
        public int RawId { get; set; }

        [Column("PRDID")]
        public int ProductId { get; set; }

        [ResultColumn("Name")] // Result column
        public string ProductName { get; set; }

        [Column("NOS")]
        public float Quantity { get; set; }

        [Column("PRICE")]
        public float Price { get; set; }

        [Column("AMOUNT")]
        public float Amount { get; set; }

    }


        
    [TableName("ORDERS")]
    [PrimaryKey("ID", autoIncrement = false)]
    class Order
    {

        [Column("ID")]
        public int Id { get; set; }

        [Column("ORDERNO")]
        public int OrderNo { get; set; }

        [Column("ORDERDATE")]
        public DateTime OrderDate { get; set; }

        [Column("CUSTOMER")]
        public string Customer { get; set; }

        [Column("ORDERDUEDATE")]
        public DateTime DueDate { get; set; }

        [Column("ORDERAMOUNT")]
        public float Amount { get; set; }

        [Ignore]  // ignore property
        public List<OrderItem> Items { get; set; }             

    }

```

## Query Single Object

Selecting an object from the database can be done in a few different ways.


### Single\<T>
_Throws an exception if none or more than one record is returned._

```c#

// using id/primary key
var p = db.Single<Product>(1);

// where with parameter
p = db.Single<Product>("WHERE Name=@0", "Bolt");

// where with named parameter 
p = db.Single<Product>("WHERE Name=@Name", new { Name = "Bolt" });


// complete select 
p = db.Single<Product>("select * from PRODUCTS where Name=@0", "Bolt");

// result column and multiple parametsr
var o = db.Single<OrderItem>("select  ORDERITEMS.*, PRODUCTS.Name from ORDERITEMS inner join PRODUCTS on ORDERITEMS.PRDID =  PRODUCTS.ID where ORDID=@OID AND ID=@RID", new { OID = 100, RID = 1 });

            
```


### SingleOrDefault\<T>

Returns `default(T)`, most likely `null`, if none or more than one record is returned.

```c#
// using id/primary key
var p = db.SingleOrDefault<Product>(1);

// where with parameter
p = db.SingleOrDefault<Product>("WHERE Name=@0", "Bolt");

// where with named parameter 
p = db.SingleOrDefault<Product>("WHERE Name=@Name", new { Name = "Bolt" });

// result column and multiple parametsr
var o = db.SingleOrDefault<OrderItem>("select  ORDERITEMS.*, PRODUCTS.Name from ORDERITEMS inner join PRODUCTS on ORDERITEMS.PRDID =  PRODUCTS.ID where ORDID=@OID AND ID=@RID", new { OID = 100, RID = 1 });

```

### First\<T>

_* Throws an exception if none is returned._
_* Returns the first record._

```c#

// fetch usind id/pk is not available 

// where with parameter
var p = db.First<Product>("WHERE Name=@0", "Bolt");

// where with named parameter 
p = db.First<Product>("WHERE Name=@Name", new { Name = "Bolt" });

// result column and multiple parametsr
var o = db.First<OrderItem>("select  ORDERITEMS.*, PRODUCTS.Name from ORDERITEMS inner join PRODUCTS on ORDERITEMS.PRDID =  PRODUCTS.ID where ORDID=@OID AND ID=@RID", new { OID = 100, RID = 1 });

```


### FirstOrDefault\<T>

_* Returns `default(T)`, most likely `null`, if no record is returned._
_* Returns the first record_

```c#

// fetch usind id/pk is not available 

// where with parameter
var p = db.FirstOrDefault<Product>("WHERE Name=@0", "Bolt");

// where with named parameter 
p = db.FirstOrDefault<Product>("WHERE Name=@Name", new { Name = "Bolt" });

// result column and multiple parametsr
var o = db.FirstOrDefault<OrderItem>("select  ORDERITEMS.*, PRODUCTS.Name from ORDERITEMS inner join PRODUCTS on ORDERITEMS.PRDID =  PRODUCTS.ID where ORDID=@OID AND ID=@RID", new { OID = 100, RID = 1 });


```


## Query List

There are two methods for retrieving records `Query` and `Fetch`

```c#

// select all 
List<Product> pList = db.Fetch<Product>("");

// select all using Query<T>
IEnumerable<Product> pList2 = db.Query<Product>("");

            
// where condition
pList = db.Fetch<Product>("where name like @0","Box%");

// where condition using Query<T>
pList2 = db.Query<Product>("where name like @0", "Box%");


// where condition with named parameters
pList = db.Fetch<Product>("where name like @Name", new { Name = "Box%"});

// where condition with named parameters using Query<T>
pList2 = db.Query<Product>("where name like @Name", new { Name = "Box%" });



// result column 
List<OrderItem> ol = db.Fetch<OrderItem>("select  ORDERITEMS.*, PRODUCTS.Name from ORDERITEMS inner join PRODUCTS on ORDERITEMS.PRDID =  PRODUCTS.ID where ORDID=@OID order by ID", new { OID = 100});

// result column  using Query<T>
IEnumerable<OrderItem> ol2 = db.Query<OrderItem>("select  ORDERITEMS.*, PRODUCTS.Name from ORDERITEMS inner join PRODUCTS on ORDERITEMS.PRDID =  PRODUCTS.ID where ORDID=@OID order by ID", new { OID = 100 });



```


### Query vs Fetch

The Database class has two methods for retrieving records `Query` and `Fetch`. These are pretty much identical except `Fetch` returns a `List<>` of POCO's whereas `Query` uses yield return to iterate over the results without loading the whole set into memory.




### Automatic Select clauses

When using PetaPoco, most queries start with SELECT * FROM table. Given that we can now grab the table name from the POCO object using the TableName attribute, there's no reason we can't automatically generate this part of the select statement.

If you run a query that doesn't start with SELECT, PetaPoco will automatically put it in. So this:

```c#
// Get a record
var a = db.SingleOrDefault<article>("SELECT * FROM articles WHERE article_id=@0", 123);
```

can be shortened to this:

```c#
// Get a record
var a = db.SingleOrDefault<article>("WHERE article_id=@0", 123);
```

PetaPoco doesn't actually generate SELECT *... rather it picks the column names of the POCO and just queries for those columns.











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







## To query a scalar:

```c#
long count = db.ExecuteScalar<long>("SELECT Count(*) FROM articles");
```



## Or, to get a single record:

```c#
var a = db.SingleOrDefault<article>("SELECT * FROM articles WHERE article_id=@0", 123))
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



## IsNew and Save Methods

Sometimes you have a POCO and you want to know if it's already in the database. Since we have the primary key all we need to do is check if that property has been set to something other than the default value.

So to test if a record is new:

```c#
// Is this a new record 
if (db.IsNew(a))
{
    // Yes it is...
}
```

And related, there's a Save method that will work out whether to Insert or Update

```c#
// Save a new or existing record
db.Save(a);
```


## Querying Explained 

PetaPoco supports a few LINQ inspired query methods. These methods are for commonly used LINQ counterparts that are easily adapted to a traditional database.

**Single<T>**

_Throws an exception if none or more than one record is returned._

```c#
var person = db.Single<Person>(12); // The person or an exception
result = db.Single<Person>((object)"JohnSmith"); // Need to cast a string key to object to get the right overload

person = db.Single<Person>("WHERE Id = @0", 12); // Same as above; the person or an exception

person = db.Single<Person>("WHERE FirstName LIKE '%@0%'", "PetaPoco"); // The person or an exception if none or more than one record is returned
```


**SingleOrDefault<T>**

_Returns default(T), most likely null, if none or more than one record is returned._

```c#
var person = db.SingleOrDefault<Person>(12); // The person or NULL
result = db.SingleOrDefault<Person>((object)"JohnSmith"); // Need to cast a string key to object to get the right overload

person = db.SingleOrDefault<Person>("WHERE Id = @0", 12); // Same as above; the person or NUll

person = db.SingleOrDefault<Person>("WHERE FirstName LIKE '%@0%'", "PetaPoco"); // The person or NULL if none or more than one record is returned
```






## Transactions

Transactions are pretty simple:

```c#
var db = new Database();

try
{
    db.BeginTransaction();

    // Some transactional DB work

    db.CompleteTransaction();
}
catch (Exception e)
{
    db.AbortTransaction();
}

```
or

```c#
using (var scope=db.Transaction)
{
    // Do transacted updates here

    // Commit    
    scope.Complete();
}
```

Transactions can be nested, so you can call out to other methods with their own nested transaction scopes and the whole lot will be wrapped up in a single transaction. So long as all nested transcaction scopes are completed the entire root level transaction is committed, otherwise everything is rolled back. Note: for transactions to work, all operations need to use the same instance of the PetaPoco database object. So you'll probably want to use a per-http request, or per-thread IOC container to serve up a shared instance of this object. 
var db = new Database();

**Nested Transactions**

```c#
try
{
    db.BeginTransaction();

    // Some transactional DB work

    try
    {
        db.BeginTransaction();

        // Some transactional DB work

        try
        {
            db.BeginTransaction();

            // Some transactional DB work

            db.CompleteTransaction();
        }
        catch (Exception e)
        {
            db.AbortTransaction();
        }

        db.CompleteTransaction();
    }
    catch (Exception e)
    {
        db.AbortTransaction();
    }

    db.CompleteTransaction();
}
catch (Exception e)
{
    db.AbortTransaction();
}
```


