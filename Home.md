# Executive Summary

You will create both a client and a database. The client is a simple snake game, sophisticated enough to help expand your C# skills. The database is SQL, and development can be done in the cloud using Azure SQL or locally using SQL installed or running in a container. With this project, you will learn about database schema and structure, as well as the skills to query data and build a leaderboard. In the end, your game is more than just a game, and your database is more than just a store; together, they form a complete solution.

As the project continues, after a basic database and game show the top 10 leaderboard, we can adjust both the game and database to accomplish even more.

**How will you proceed?** This project has a general plan but has the flexibility to let you design the experience and the code in a way that fits your coding and learning style. Here are two possible architectural approaches you might choose from as you begin. Choose wisely, but don't worry, you can always change your mind.

## Two-tier architecture

This is a concise, high-level overview of your potential solution. With these two tiers, you can ensure that user data persists even when the client is uninstalled and reinstalled. Furthermore, it enables you to access the data from other clients, such as an administrative tool, for viewing activity or conducting global reporting.

```mermaid
graph LR
    A[Game] --> B[SQL]
```

## Three-tier architecture

This is somewhat more complex. A three-tier approach provides you with the advantages of a two-tier solution but adds an extra layer (an API layer) in which you can more easily manage security and scalability. This represents a typical large-scale solution, whereas the two-tier approach is more common for smaller or departmental software.

```mermaid
graph LR
    A[Game] --> B[API]
    B[API] --> C[SQL]
```

