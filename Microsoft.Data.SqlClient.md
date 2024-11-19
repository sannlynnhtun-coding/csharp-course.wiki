### Microsoft.Data.SqlClient
> **Microsoft.Data.SqlClient** provides data access for Microsoft SQL Server and Azure SQL Database.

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