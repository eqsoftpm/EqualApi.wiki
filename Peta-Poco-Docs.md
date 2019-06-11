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
