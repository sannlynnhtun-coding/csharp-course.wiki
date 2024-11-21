### Microsoft.Data.SqlClient
> **Microsoft.Data.SqlClient** provides data access for Microsoft SQL Server and Azure SQL Database.

#### Example
```csharp
using System;
using System.Data;
using Microsoft.Data.SqlClient;

public class AdoDotNetExample
{
    private readonly SqlConnectionStringBuilder _sqlConnectionStringBuilder;

    public AdoDotNetExample(SqlConnectionStringBuilder sqlConnectionStringBuilder)
    {
        _sqlConnectionStringBuilder = sqlConnectionStringBuilder;
    }

    public void Read()
    {
        using (SqlConnection connection = new SqlConnection(_sqlConnectionStringBuilder.ConnectionString))
        {
            connection.Open();
            Console.WriteLine("Connection open.");

            string query = "SELECT * FROM tbl_blog";
            using (SqlCommand cmd = new SqlCommand(query, connection))
            using (SqlDataAdapter sqlDataAdapter = new SqlDataAdapter(cmd))
            {
                DataTable dt = new DataTable();
                sqlDataAdapter.Fill(dt);

                foreach (DataRow dr in dt.Rows)
                {
                    Console.WriteLine($"Blog Id => {dr["BlogId"]}");
                    Console.WriteLine($"Blog Title => {dr["BlogTitle"]}");
                    Console.WriteLine($"Blog Author => {dr["BlogAuthor"]}");
                    Console.WriteLine($"Blog Content => {dr["BlogContent"]}");
                    Console.WriteLine("--------------------------------");
                }
            }

            Console.WriteLine("Connection close.");
        }
    }

    public void Edit(string id)
    {
        using (SqlConnection connection = new SqlConnection(_sqlConnectionStringBuilder.ConnectionString))
        {
            connection.Open();

            string query = "SELECT * FROM tbl_blog WHERE BlogId = @BlogId";
            using (SqlCommand cmd = new SqlCommand(query, connection))
            {
                cmd.Parameters.AddWithValue("@BlogId", id);
                using (SqlDataAdapter sqlDataAdapter = new SqlDataAdapter(cmd))
                {
                    DataTable dt = new DataTable();
                    sqlDataAdapter.Fill(dt);

                    if (dt.Rows.Count == 0)
                    {
                        Console.WriteLine("No data found.");
                        return;
                    }

                    DataRow dr = dt.Rows[0];
                    Console.WriteLine($"Blog Id => {dr["BlogId"]}");
                    Console.WriteLine($"Blog Title => {dr["BlogTitle"]}");
                    Console.WriteLine($"Blog Author => {dr["BlogAuthor"]}");
                    Console.WriteLine($"Blog Content => {dr["BlogContent"]}");
                    Console.WriteLine("--------------------------------");
                }
            }
        }
    }

    public void Create(string title, string author, string content)
    {
        using (SqlConnection connection = new SqlConnection(_sqlConnectionStringBuilder.ConnectionString))
        {
            connection.Open();

            string query = @"INSERT INTO [dbo].[Tbl_Blog]
                             ([BlogTitle], [BlogAuthor], [BlogContent])
                             VALUES (@BlogTitle, @BlogAuthor, @BlogContent)";
            using (SqlCommand cmd = new SqlCommand(query, connection))
            {
                cmd.Parameters.AddWithValue("@BlogTitle", title);
                cmd.Parameters.AddWithValue("@BlogAuthor", author);
                cmd.Parameters.AddWithValue("@BlogContent", content);
                int result = cmd.ExecuteNonQuery();

                Console.WriteLine(result > 0 ? "Saving Successful." : "Saving Failed.");
            }
        }
    }

    public void Update(int id, string title, string author, string content)
    {
        using (SqlConnection connection = new SqlConnection(_sqlConnectionStringBuilder.ConnectionString))
        {
            connection.Open();

            string query = @"UPDATE [dbo].[Tbl_Blog]
                             SET [BlogTitle] = @BlogTitle,
                                 [BlogAuthor] = @BlogAuthor,
                                 [BlogContent] = @BlogContent
                             WHERE BlogId = @BlogId";
            using (SqlCommand cmd = new SqlCommand(query, connection))
            {
                cmd.Parameters.AddWithValue("@BlogId", id);
                cmd.Parameters.AddWithValue("@BlogTitle", title);
                cmd.Parameters.AddWithValue("@BlogAuthor", author);
                cmd.Parameters.AddWithValue("@BlogContent", content);
                int result = cmd.ExecuteNonQuery();

                Console.WriteLine(result > 0 ? "Updating Successful." : "Updating Failed.");
            }
        }
    }

    public void Delete(int id)
    {
        using (SqlConnection connection = new SqlConnection(_sqlConnectionStringBuilder.ConnectionString))
        {
            connection.Open();

            string query = @"DELETE FROM Tbl_Blog WHERE BlogId = @BlogId";
            using (SqlCommand cmd = new SqlCommand(query, connection))
            {
                cmd.Parameters.AddWithValue("@BlogId", id);
                int result = cmd.ExecuteNonQuery();

                Console.WriteLine(result > 0 ? "Deleting Successful." : "Deleting Failed.");
            }
        }
    }
}
```