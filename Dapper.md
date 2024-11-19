### Dapper
> **Dapper** is a simple object mapper for .NET, making it easy to work with databases.

#### Example
```csharp
using System;
using Dapper;
using System.Data.SqlClient;
using System.Linq;

class Program
{
    static void Main()
    {
        string connectionString = "your_connection_string";
        using (SqlConnection connection = new SqlConnection(connectionString))
        {
            string query = "SELECT * FROM Users";
            var users = connection.Query<User>(query).ToList();
            foreach (var user in users)
            {
                Console.WriteLine($"{user.Id}, {user.Name}");
            }
        }
    }
}

public class User
{
    public int Id { get; set; }
    public string Name { get; set; }
}
```
