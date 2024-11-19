### **Useful .NET Libraries for C# Development**

> .NET offers a wide range of libraries that can help streamline your development process, enhance functionality, and improve performance. Here are some of the most useful .NET libraries for C# development:

### Microsoft.Data.SqlClient
**Microsoft.Data.SqlClient** provides data access for Microsoft SQL Server and Azure SQL Database.

#### Example
```csharp
using System;
using Microsoft.Data.SqlClient;

class Program
{
    static void Main()
    {
        string connectionString = "your_connection_string";
        using (SqlConnection connection = new SqlConnection(connectionString))
        {
            connection.Open();
            string query = "SELECT * FROM Users";
            SqlCommand command = new SqlCommand(query, connection);
            using (SqlDataReader reader = command.ExecuteReader())
            {
                while (reader.Read())
                {
                    Console.WriteLine($"{reader["Id"]}, {reader["Name"]}");
                }
            }
        }
    }
}
```

### Dapper
**Dapper** is a simple object mapper for .NET, making it easy to work with databases.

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

### EFCore
**Entity Framework Core (EFCore)** is an ORM for .NET, helping to manage database interactions.

#### Example
```csharp
using System;
using Microsoft.EntityFrameworkCore;
using System.Linq;

class Program
{
    static void Main()
    {
        using (var context = new AppDbContext())
        {
            var users = context.Users.ToList();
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

public class AppDbContext : DbContext
{
    public DbSet<User> Users { get; set; }

    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        optionsBuilder.UseSqlServer("your_connection_string");
    }
}
```

### Newtonsoft.Json
**Newtonsoft.Json** is a JSON library for .NET, making it easy to work with JSON data.

#### Example
```csharp
using System;
using Newtonsoft.Json;

class Program
{
    static void Main()
    {
        var user = new User { Id = 1, Name = "John Doe" };
        string json = JsonConvert.SerializeObject(user);
        Console.WriteLine(json);

        var deserializedUser = JsonConvert.DeserializeObject<User>(json);
        Console.WriteLine($"{deserializedUser.Id}, {deserializedUser.Name}");
    }
}

public class User
{
    public int Id { get; set; }
    public string Name { get; set; }
}
```

### **HttpClient Example**
Here's how to use `HttpClient` to fetch data from JsonPlaceholder.

#### Fetching Posts
```csharp
using System;
using System.Net.Http;
using System.Threading.Tasks;

class Program
{
    static async Task Main()
    {
        using (HttpClient client = new HttpClient())
        {
            HttpResponseMessage response = await client.GetAsync("https://jsonplaceholder.typicode.com/posts");
            response.EnsureSuccessStatusCode();
            
            string responseBody = await response.Content.ReadAsStringAsync();
            Console.WriteLine(responseBody);
        }
    }
}
```

### **RestSharp Example**
Here's how to use `RestSharp` to fetch data from JsonPlaceholder.

#### Fetching Posts
```csharp
using System;
using RestSharp;

class Program
{
    static void Main()
    {
        var client = new RestClient("https://jsonplaceholder.typicode.com");
        var request = new RestRequest("posts", Method.GET);
        IRestResponse response = client.Execute(request);
        
        Console.WriteLine(response.Content);
    }
}
```

### **Refit Example**
Here's how to use `Refit` to fetch data from JsonPlaceholder.

#### Fetching Posts
```csharp
using System;
using Refit;
using System.Threading.Tasks;
using System.Collections.Generic;

class Program
{
    static async Task Main()
    {
        var apiClient = RestService.For<IJsonPlaceholderApi>("https://jsonplaceholder.typicode.com");
        var posts = await apiClient.GetPosts();
        
        foreach (var post in posts)
        {
            Console.WriteLine($"{post.Id}: {post.Title}");
        }
    }
}

public interface IJsonPlaceholderApi
{
    [Get("/posts")]
    Task<List<Post>> GetPosts();
}

public class Post
{
    public int Id { get; set; }
    public int UserId { get; set; }
    public string Title { get; set; }
    public string Body { get; set; }
}
```

### TextLog and DbLog using Serilog
**Serilog** provides structured logging with multiple sinks, including text files and databases.

#### Example (TextLog)
```csharp
using System;
using Serilog;

class Program
{
    static void Main()
    {
        Log.Logger = new LoggerConfiguration()
            .WriteTo.File("log.txt")
            .CreateLogger();

        Log.Information("This is a log message");

        Log.CloseAndFlush();
    }
}
```

#### Example (DbLog)
```csharp
using System;
using Serilog;
using Serilog.Sinks.MSSqlServer;

class Program
{
    static void Main()
    {
        var logConnectionString = "your_connection_string";

        Log.Logger = new LoggerConfiguration()
            .WriteTo.MSSqlServer(
                connectionString: logConnectionString,
                sinkOptions: new MSSqlServerSinkOptions { TableName = "Logs" })
            .CreateLogger();

        Log.Information("This is a log message");

        Log.CloseAndFlush();
    }
}
```

### **Summary**
- **Microsoft.Data.SqlClient**: Database connectivity for SQL Server.
- **Dapper**: Lightweight ORM for fast data access.
- **EFCore**: Comprehensive ORM for .NET.
- **Newtonsoft.Json**: JSON serialization and deserialization.
- **HttpClient**: Use `HttpClient` to make a GET request and retrieve posts from JsonPlaceholder.
- **RestSharp**: Use `RestSharp` to make a GET request and retrieve posts from JsonPlaceholder.
- **Refit**: Use `Refit` to define an API interface and retrieve posts from JsonPlaceholder in a type-safe manner.
- **Serilog**: Flexible logging with various sinks like TextLog and DbLog.

These examples demonstrate how to use each library to handle various tasks in C# development, from database operations to web requests and logging.