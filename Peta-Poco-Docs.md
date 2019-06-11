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


## Save an entity
```c#
var article = new Article { Title = "Our first entry", DateCreated = DateTime.UtcNow(), Content = "Some content..." };

db.Save("Articles", "Id", article);
// With more advanced mapping, you could have called db.Save(article);
```

## Query for all articles

```c#
foreach (var a in db.Query<article>("SELECT * FROM Articles"))
{
    Console.WriteLine($"{a.Id} - {a.Title}");
}
```


## Delete the article

```c#
db.Delete("Articles", "Id", article.Id);
// Or db.Delete("Articles", "Id", article);
// With more advanced mapping, you could have called db.Delete(article);
```


