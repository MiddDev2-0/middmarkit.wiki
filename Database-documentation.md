## Overview
Middmarkit uses neon.tech as an online database solution.

The database setup utilizes Knex.js, a SQL query builder for Node.js, to manage database migrations and queries. Knex.js provides a flexible and intuitive way to interact with databases, abstracting away the complexities of raw SQL while still allowing for powerful database operations.

The database setup consists of two tables: "User" and "Item".

User Table: This table stores information about users, including their Google ID, first name, last name, email, and reviewer status (whether they are middmarkit admins or not). Each user is uniquely identified by an auto-incremented id field (aka middmarkit id).

Item Table: This table contains details about items listed on the platform. Each item has a name, description, price, and images. It also includes information about the seller, referenced by the sellerId field, which is a foreign key referencing the id field in the "User" table. Additionally, there are fields for date posted, availability status, and admin removal status. An "adminApproved" field has been added, so that items only become listed once they have been approved by a middmarkit admin.



## Migrations
Useful links

- [[Running migrations](http://perkframework.com/v1/guides/database-migrations-knex.html)](http://perkframework.com/v1/guides/database-migrations-knex.html)
- [[Altering columns in tables](https://knexjs.org/guide/schema-builder.html#altertable)](https://knexjs.org/guide/schema-builder.html#altertable)

### Making new migrations

1. `npx knex migrate:make name_of_what_ur_changing`
2. Fill in the created file with your migration
3. `npx knex migrate:latest` will run every migration since the beginning. Migrations are made incrementally

### Seeding migrations locally

1. `npx knex seed:run --env development`

### Running and testing migrations in production mode

1. `npx knex migrate:latest --env production`
2. `npx knex seed:run --env production`
3. `npm run build`
4. `npm run start`

### Deleting migrations locally that you don’t like the changes to WARNING DANGER

1. `npx knex migrate:rollback`
2. delete the migration file
3. `npx knex migrate:latest`