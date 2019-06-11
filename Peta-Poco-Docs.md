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




