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
