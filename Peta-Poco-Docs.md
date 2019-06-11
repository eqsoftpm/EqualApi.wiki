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



## Delete the article

```c#
db.Delete("Articles", "Id", article.Id);
// Or db.Delete("Articles", "Id", article);
// With more advanced mapping, you could have called db.Delete(article);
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

    Synthesizes and executes a query to retrieve the total number of matching 
    Modifies your original query to request just a subset of the entire record set

You now have everything to display a page of data and a pager control all wrapped up in one handy little object!
