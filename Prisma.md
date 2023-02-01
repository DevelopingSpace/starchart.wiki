## Overview ##


_Prisma is an open source ORM._

[Object–Relational Mapping](https://stackoverflow.com/questions/1279613/what-is-an-orm-how-does-it-work-and-how-should-i-use-one) is a technique that allows you to query data from a database through an object oriented paradigm. That creates a virtual object database that can be used within the programming language. 

**Basically, Prisma allows you to work with a database using less lines of code, and with more convenient methods.**

## How does it work? ##

### [Schema](https://www.prisma.io/docs/concepts/components/prisma-schema) ###
To set up a virtual database, you will need a [schema file](https://www.prisma.io/docs/concepts/components/prisma-schema). A schema is the main config file for Prisma. It usually is called `schema.prisma`. Here is an example of one:

```prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
}

model User {
  id        Int      @id @default(autoincrement())
  createdAt DateTime @default(now())
  email     String   @unique
  name      String?
  role      Role     @default(USER)
  posts     Post[]
}

model Post {
  id        Int      @id @default(autoincrement())
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  published Boolean  @default(false)
  title     String   @db.VarChar(255)
  author    User?    @relation(fields: [authorId], references: [id])
  authorId  Int?
}

enum Role {
  USER
  ADMIN
}
```

---

Prisma takes the models written in the schema. Then, it generates the SQL migrations and types stored in node_modules/.prisma/client. These types are aware of the relations that are created in the models as well as provide generated code that can be used to query the models. When you query using the client, it takes the queries and passes them to a Query Engine binary that optimizes it and converts it to a database query.

<img src="https://user-images.githubusercontent.com/13803161/215907339-d5758d2b-67e2-42a1-92c4-9df082c46e9a.png" width="70%">

Prisma's engine is something you would not have to interact with ever when working with Prisma, but it helps us understand how Prisma works. All communication to the database layer happens via the engine. 

### [Advantages of Prisma](https://www.prisma.io/docs/concepts/overview/why-prisma) ###
Prisma's main goal is to make application developers more productive when working with databases. Here are a few examples of how Prisma achieves this:

- Thinking in objects instead of mapping relational data
- Queries not classes to avoid complex model objects
- Single source of truth for database and application models
- Healthy constraints that prevent common pitfalls and anti-patterns
- An abstraction that makes the right thing easy ("pit of success")
- Type-safe database queries that can be validated at compile time
- Less boilerplate so developers can focus on the important parts of their app
- Auto-completion in code editors instead of needing to look up documentation

![image](https://user-images.githubusercontent.com/13803161/215904972-71c9190f-cc31-4d91-805c-792ac0c94117.png)

### [Example queries](https://www.prisma.io/docs/concepts/overview/what-is-prisma#import-and-instantiate-prisma-client) ###

- Import and instantiate prisma client
```ts
import { PrismaClient } from '@prisma/client'

const prisma = new PrismaClient()
```
- Retrieve all `User` records from the database

```ts
// Run inside `async` function
const allUsers = await prisma.user.findMany()
```

- Include the posts relation on each returned `User` object
```ts
// Run inside `async` function
const allUsers = await prisma.user.findMany({
  include: { posts: true },
})
```

- Filter all `Post` records that contain `"prisma"`
```ts
// Run inside `async` function
const filteredPosts = await prisma.post.findMany({
  where: {
    OR: [
      { title: { contains: 'prisma' } },
      { content: { contains: 'prisma' } },
    ],
  },
})
```

### [Typical Prisma workflows](https://www.prisma.io/docs/concepts/overview/what-is-prisma#typical-prisma-workflows) ###

With Prisma Migrate, Prisma's integrated database migration tool, the workflow looks as follows:

1. Manually adjust your [Prisma data model](https://www.prisma.io/docs/concepts/components/prisma-schema/data-model)
2. Migrate your development database using the prisma migrate dev CLI command
3. Use Prisma Client in your application code to access your database


![image](https://user-images.githubusercontent.com/13803161/215909382-2d705c94-2ce5-4327-a788-05b4d6e4d5d1.png)

### [What is a database migration?](https://cloud.google.com/architecture/database-migration-concepts-principles-part-1) ###
Database migration is the process of migrating data from one or more source databases to one or more target databases by using a database migration service. When a migration is finished, the dataset in the source databases resides fully, though possibly restructured, in the target databases. Clients that accessed the source databases are then switched over to the target databases, and the source databases are turned down.

![image](https://user-images.githubusercontent.com/13803161/215910392-ced74ca2-a7b6-4ce5-89ba-4785a0dd220b.png)

Database migrations basically track granular changes to your database schema.

## See also: ##
- [Prisma official documentation](https://www.prisma.io/docs)
- [Prisma with REST stack](https://www.prisma.io/docs/concepts/overview/prisma-in-your-stack/rest)
- [Prisma data guide](https://www.prisma.io/dataguide)

---
### Sources: ###
- [What is an ORM, how does it work, and how should I use one?](https://stackoverflow.com/questions/1279613/what-is-an-orm-how-does-it-work-and-how-should-i-use-one)
- [What is an ORM - The meaning of Object Relational Mapping Database Tools](https://www.freecodecamp.org/news/what-is-an-orm-the-meaning-of-object-relational-mapping-database-tools/)

- [What is Prisma?](https://www.prisma.io/docs/concepts/overview/what-is-prisma)
- [Why Prisma?](https://www.prisma.io/docs/concepts/overview/why-prisma)
- [Prisma schema](https://www.prisma.io/docs/concepts/components/prisma-schema)

- [A next-generation ORM: Prisma](https://medium.com/sliit-foss/a-next-generation-orm-prisma-3c3f2b46bd5b)
- [Database migration: Concepts and principles](https://cloud.google.com/architecture/database-migration-concepts-principles-part-1)
- [Database migration: What it is and how to do it](https://www.cloudbees.com/blog/database-migration)
