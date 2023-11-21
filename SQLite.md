## Setup connection

First thing you need to do is to setup a connection:

```rust
let conn = sqlite::open("my_database.db");
```

## Define tables

Then you need to define your tables that will be initialized:

```rust
#[derive(Table, Default)]
struct Posts {
    title: String,
    description: String,
}

#[derive(Table, Default)]
struct Categories {
    name: String,
}
```

And then we box our tables and push them to a tables vector:

```rust
let posts_table = Box::<Posts>::default();
let categories_table = Box::<Categories>::default();

let mut tables: Vec<Box<dyn Table>> = vec![table_a, table_b, table_c];
```

## Initialize database with our tables

Now we simply just initialize the database with the init() function by sending in the database connection and tables we created:

```rust
sqlite::init(conn, tables);
```

## Insert data to table

Now we have two tables in our database `Posts` and `Categories`. Lets initialize our Posts struct:

```rust
let table_row: Posts = Posts {
    title: "A post title".to_string(),
    description: "Some description for for a post".to_string(),
};
```

Then we insert the row by passing in the connection again and a reference to the table_row:

```rust
sqlite::insert(conn, &table_row);
```