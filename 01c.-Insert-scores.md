Data insertion across multiple tables in a database is like playing chess: each move must be carefully made to maintain the integrity of the database. A stored procedure sits in between your client and your tables; it encapsulates SQL logic, thus simplifying client-side interactions.

## Sample proc

To meet your specific requirements, this stored procedure checks for game existence and, if needed, adds a new gamer based on an email. Following this, it inserts the score.

```SQL
CREATE PROCEDURE InsertScore
    @game_id INT,
    @gamer_email VARCHAR(255) = NULL,
    @gamer_name VARCHAR(255) = NULL,
    @score BIGINT
AS
BEGIN
    SET NOCOUNT ON;

    -- Check if game exists
    IF NOT EXISTS (SELECT 1 FROM [dbo].[game] WHERE id = @game_id)
    BEGIN
        RAISERROR('Game does not exist', 16, 1);
        RETURN;
    END
    
    -- Insert or find gamer
    IF @gamer_email IS NOT NULL AND @gamer_name IS NOT NULL
    BEGIN
        INSERT INTO [dbo].[gamer] (email, name)
        VALUES (@gamer_email, @gamer_name);
    END

    -- Insert score
    INSERT INTO [dbo].[score] (gamer_email, game_id, score, date)
    VALUES (@gamer_email, @game_id, @score, GETDATE());
END;
```

To invoke this stored procedure, employ the following SQL command:

```SQL
EXEC InsertScore @game_id = 1, @gamer_email = 'john@email.com', @score = 5000;
```

## Sequence Diagram

```mermaid
sequenceDiagram
    participant Client as Game
    participant Proc as Stored Procedure
    participant Tables as Tables

    Client->>Proc: EXEC InsertScore
    Proc->>Tables: SET NOCOUNT ON
    Proc->>Tables: Validate game ID
    alt Game exists
        Proc->>Tables: Insert or fetch gamer by email
        Proc->>Tables: INSERT INTO [dbo].[score]
        Tables-->>Proc: Inserts completed
        Proc-->>Client: Execution fulfilled
    else Game absent
        Proc-->>Client: RAISERROR('Game does not exist')
    end
```

## Let's Review

Noteworthy SQL elements in this procedure are:

1. `RAISERROR`: Deploys an error message and changes the procedure state.
2. `GETDATE()`: Inserts the current date and time into the `score` table.
3. `SET NOCOUNT ON`: Curtails row count output for performance optimization.
4. `IF NOT EXISTS`: A quintessential sentinel that gatekeeps data insertion.

This example is a proposed guide. Your team is the captain of its ship and may navigate towards different solutions as best suited for your project.