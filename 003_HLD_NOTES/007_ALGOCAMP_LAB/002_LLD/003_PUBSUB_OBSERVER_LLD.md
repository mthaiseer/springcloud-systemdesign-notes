# Cricket score updates with the Observer pattern

## Table of contents

- [Requirements](#requirements)
- [01 Score](#01-score)
- [02 Subscriber](#02-subscriber)
- [03 ScoreDisplay](#03-scoredisplay)
- [04 ScoreProducer](#04-scoreproducer)
- [05 Main](#05-main)
- [Run and trace](#run-and-trace)

## Requirements

Build a Java 21 console application that pushes live cricket scores to subscribed displays. Use two simulated feeds, ICC and BCCI.

1. One producer can notify multiple subscribers.
2. One subscriber can receive updates from multiple producers and identify the source.
3. Registering the same subscriber object twice with one producer must still deliver each update once.
4. Unsubscribing from one feed must leave the other subscriptions intact.

### Example subscriptions

```mermaid
flowchart LR
    I[ICC] --> C[Cricbuzz]
    I --> T[Stadium screen]
    B[BCCI] --> C
```

**Read the arrows in both directions.** ICC sends one score to two displays. Cricbuzz receives scores from two feeds. The stadium screen only follows ICC.

This is the push form of Observer. A producer calls each registered subscriber directly inside the same Java process. No polling, broker, database or external API is needed.

### Build from scratch

Create a Java 21 project in IntelliJ. Under **src**, create the package **cricket**. Add the five files in order. Each file compiles with the preceding files. Run Main at the end.

## 01 Score

**What travels from producer to subscriber?** A snapshot of the match score. The fields are final so every display sees the same values.

**Create `src/cricket/Score.java`**

```java
package cricket;

public final class Score {
    private final String match;
    private final int runs;
    private final int wickets;

    public Score(String match, int runs, int wickets) {
        this.match = match;
        this.runs = runs;
        this.wickets = wickets;
    }

    @Override
    public String toString() {
        return match + " " + runs + "/" + wickets;
    }
}
```

## 02 Subscriber

**How does a producer deliver a score?** Every subscriber exposes the same callback. The source name tells a shared subscriber which feed published the update.

```mermaid
classDiagram
    class Subscriber {
        <<interface>>
        +update(String source, Score score) void
    }
    Subscriber ..> Score : receives
```

**Create `src/cricket/Subscriber.java`**

```java
package cricket;

public interface Subscriber {
    void update(String source, Score score);
}
```

## 03 ScoreDisplay

**Who receives the update?** Both Cricbuzz and the stadium screen display a score. We can create two objects of the same class and give each a different name.

```mermaid
classDiagram
    Subscriber <|.. ScoreDisplay
    ScoreDisplay ..> Score : prints
```

**Create `src/cricket/ScoreDisplay.java`**

```java
package cricket;

public class ScoreDisplay implements Subscriber {
    private final String name;

    public ScoreDisplay(String name) {
        this.name = name;
    }

    @Override
    public void update(String source, Score score) {
        System.out.println(name + " <- " + source + " | " + score);
    }
}
```

## 04 ScoreProducer

**Where do the subscriptions live?** Each producer owns a separate set of subscriber references. A single display object can appear in several sets.

```mermaid
classDiagram
    class ScoreProducer {
        -String name
        -Set~Subscriber~ subscribers
        +subscribe(Subscriber subscriber) void
        +unsubscribe(Subscriber subscriber) void
        +publish(Score score) void
    }
    ScoreProducer "0..*" --> "0..*" Subscriber : notifies
    Subscriber <|.. ScoreDisplay
    ScoreProducer ..> Score : publishes
    Subscriber ..> Score : receives
```

The two `0..*` labels mean **many-to-many**. The arrow shows that the producer stores the references. The subscriber does not need its own list of producers to receive updates.

**Create `src/cricket/ScoreProducer.java`**

```java
package cricket;

import java.util.LinkedHashSet;
import java.util.Set;

public class ScoreProducer {
    private final String name;
    private final Set<Subscriber> subscribers = new LinkedHashSet<>();

    public ScoreProducer(String name) {
        this.name = name;
    }

    public void subscribe(Subscriber subscriber) {
        subscribers.add(subscriber);
    }

    public void unsubscribe(Subscriber subscriber) {
        subscribers.remove(subscriber);
    }

    public void publish(Score score) {
        for (Subscriber subscriber : subscribers) {
            subscriber.update(name, score);
        }
    }
}
```

**Why a loop here?** In Chain of Responsibility, a handler decides whether to call `next`. Here the producer has several independent recipients. The loop belongs in `publish()`. Each display receives the same score and has no forwarding responsibility.

**Why LinkedHashSet?** It keeps registration order and prevents duplicate registration of the same display object. Two separately created displays with the same name are still distinct.

## 05 Main

**What makes the relationship many-to-many?** Look at the two calls that pass `cricbuzz`. They both pass the very same object.

**Create `src/cricket/Main.java`**

```java
package cricket;

public class Main {
    public static void main(String[] args) {
        // 1. Create two independent producers.
        ScoreProducer icc = new ScoreProducer("ICC");
        ScoreProducer bcci = new ScoreProducer("BCCI");

        // 2. Create two subscribers.
        Subscriber cricbuzz = new ScoreDisplay("Cricbuzz");
        Subscriber stadium = new ScoreDisplay("Stadium");

        // 3. ICC has two subscribers.
        icc.subscribe(cricbuzz);
        icc.subscribe(stadium);

        // 4. The same Cricbuzz object also follows BCCI.
        bcci.subscribe(cricbuzz);

        // 5. Each producer notifies its own subscribers.
        icc.publish(new Score("IND vs AUS", 120, 2));
        bcci.publish(new Score("MI vs CSK", 85, 1));

        // 6. Cricbuzz leaves ICC but still follows BCCI.
        icc.unsubscribe(cricbuzz);

        icc.publish(new Score("IND vs AUS", 124, 2));
        bcci.publish(new Score("MI vs CSK", 91, 1));
    }
}
```

## Run and trace

Run **Main** in IntelliJ or execute these commands from the project root in Windows Command Prompt.

```cmd
javac -d out src\\cricket\\*.java
java -cp out cricket.Main
```

### Console output

```text
Cricbuzz <- ICC | IND vs AUS 120/2
Stadium <- ICC | IND vs AUS 120/2
Cricbuzz <- BCCI | MI vs CSK 85/1
Stadium <- ICC | IND vs AUS 124/2
Cricbuzz <- BCCI | MI vs CSK 91/1
```

### Dry run

| Action | ICC subscribers | BCCI subscribers | Who receives the score? |
|---|---|---|---|
| Register both displays | Cricbuzz, Stadium | Cricbuzz | No score yet |
| ICC publishes 120/2 | Cricbuzz, Stadium | Cricbuzz | Cricbuzz and Stadium |
| BCCI publishes 85/1 | Cricbuzz, Stadium | Cricbuzz | Cricbuzz |
| Cricbuzz leaves ICC | Stadium | Cricbuzz | No score sent |
| ICC publishes 124/2 | Stadium | Cricbuzz | Stadium |
| BCCI publishes 91/1 | Stadium | Cricbuzz | Cricbuzz |

**Four publications produce five notifications.** The first ICC update calls `update()` twice. Removing Cricbuzz from the ICC set leaves the BCCI set untouched. The last line proves that Cricbuzz still receives BCCI updates.
