Let's take a look at our potential database. The diagram below shows three tables—each with its respective columns & data types. These three tables are the base for a leaderboard. Much more could be added, but this is the bare minimum. Take a moment to review it.

```mermaid
erDiagram

    game ||--o{ score : "has"
    gamer ||--o{ score : "has"
    
    game {
        int id PK
        varchar name "Required"
    }

    gamer {
        varchar email PK
        varchar name "Optional"
    }

    score {
        int id PK
        datetime date "Default: Now"
        bigint score "Required"
        varchar gamer_email FK
        int game_id FK
    }
```

## Let's review

1. **Games**: A relatively static table that won't see much change. The list of games will be the result of an administrative task you do only once to ensure the game is present and users can store their scores against it.

2. **Gamers**: A dynamic table that will grow as new players join. Ask yourself, will you ever need to remove entries from this table? The table is intended to store the name of the gamer, which you will collect when the game session begins or after the game play is complete. Remember, this project is yours to design and complete.

3. **Score**: This table will store individual scores, each linked to a specific `game` & `gamer`. The number of rows in this table will be larger because a single gamer can have many scores for a single game. With timestamps on each score, you can track a gamer's performance over time or even calculate average scores for specific days.

## About relationships

A table relationship in a database defines how data in one table corresponds to data in another. These relationships enable us to query and perform actions across multiple tables, thereby organizing data in a more coherent & functional manner. There are different types of relationships like one-to-one, one-to-many, and many-to-many.

In our schema, we see one-to-many relationships:

1. `game` & `score`: A game can have multiple scores, but each score belongs to just one game. This is represented by the `game_id` foreign key in the `score` table.

2. `gamer` & `score`: Similarly, a gamer can have multiple scores across games, yet each score is tied to one gamer. This is represented by the `gamer_email` foreign key in the `score` table.

The foreign keys act as a bridge, linking data across tables. This is advantageous for both data integrity & query efficiency. For example, you can easily find out all scores of a specific game or all scores achieved by a particular gamer.