# Notepad in Java 21 · Command pattern

## Table of contents

- [Requirements](#requirements) · [Class diagram](#class-diagram)
- [01 TextEditor](#01-texteditor) · [02 Command](#02-command)
- [03 TypeCommand](#03-typecommand) · [04 DeleteCommand](#04-deletecommand)
- [05 Notepad](#05-notepad) · [06 Main](#06-main)
- [Dry run](#dry-run) · [One small check](#one-small-check)

## Requirements

Type **Hello Java**, delete the last five characters, then undo twice. Why does the first undo add text while the second removes it?

| Action | Result |
|---|---|
| Type | Append text to the end of one document. |
| Delete | Remove the last N characters and remember what was removed. |
| Undo | Reverse the latest successful edit. Do nothing if there is no history. |

**Core idea** · Each edit is an object that knows how to perform and reverse one action. Notepad only needs to remember the objects in order.

```mermaid
flowchart LR
    A[Main creates an edit] --> B[Notepad executes it]
    B --> C[Command changes text]
    C --> D[Notepad pushes command]
```

## Class diagram

```mermaid
classDiagram
    class Command {
        <<interface>>
        +execute()
        +undo()
    }
    class Notepad {
        -Deque~Command~ history
        +execute(Command command)
        +undo()
    }
    class TextEditor {
        +append(String value)
        +deleteLast(int count) String
        +getText() String
    }
    Notepad "1" o-- "0..*" Command : history
    Command <|.. TypeCommand
    Command <|.. DeleteCommand
    TypeCommand --> "1" TextEditor : edits
    DeleteCommand --> "1" TextEditor : edits
```

| Pattern role | Java type | Responsibility |
|---|---|---|
| Receiver | TextEditor | Stores and changes the document |
| Command | Command | Declares execute and undo |
| Concrete commands | TypeCommand, DeleteCommand | Remember how to reverse one edit |
| Invoker | Notepad | Executes edits and manages history |
| Client | Main | Connects the objects |

Create a Java 21 project with package **notepad** under **src**. Add the six files in order. For test-first practice, write the [small check](#one-small-check) before step 1 and run it after step 5.

## 01 TextEditor

Start with the text itself. When you delete two characters from ABC, the editor keeps A and returns BC. The delete command will save that return value.

**Create `src/notepad/TextEditor.java`**

```java
package notepad;

public class TextEditor {
    private final StringBuilder text = new StringBuilder();

    public void append(String value) {
        text.append(value);
    }

    public String deleteLast(int count) {
        if (count < 1 || count > text.length()) {
            throw new IllegalArgumentException("Invalid delete count");
        }

        int start = text.length() - count;
        String removed = text.substring(start);
        text.delete(start, text.length());
        return removed;
    }

    public String getText() {
        return text.toString();
    }
}
```

## 02 Command

A regular Java interface gives both commands the same two operations.

**Create `src/notepad/Command.java`**

```java
package notepad;

public interface Command {
    void execute();
    void undo();
}
```

## 03 TypeCommand

Typing already knows the string it added. Undo removes exactly that many characters from the end.

**Create `src/notepad/TypeCommand.java`**

```java
package notepad;

public class TypeCommand implements Command {
    private final TextEditor editor;
    private final String value;

    public TypeCommand(TextEditor editor, String value) {
        if (value == null || value.isEmpty()) {
            throw new IllegalArgumentException("Enter some text");
        }
        this.editor = editor;
        this.value = value;
    }

    @Override
    public void execute() {
        editor.append(value);
    }

    @Override
    public void undo() {
        editor.deleteLast(value.length());
    }
}
```

## 04 DeleteCommand

A count alone cannot restore the text. Save the removed string during execute and append it during undo.

**Create `src/notepad/DeleteCommand.java`**

```java
package notepad;

public class DeleteCommand implements Command {
    private final TextEditor editor;
    private final int count;
    private String removed;

    public DeleteCommand(TextEditor editor, int count) {
        this.editor = editor;
        this.count = count;
    }

    @Override
    public void execute() {
        removed = editor.deleteLast(count);
    }

    @Override
    public void undo() {
        editor.append(removed);
    }
}
```

## 05 Notepad

Use a stack because the newest edit must be undone first. The command runs before the push, so a failed deletion never enters history.

**Create `src/notepad/Notepad.java`**

```java
package notepad;

import java.util.ArrayDeque;
import java.util.Deque;

public class Notepad {
    private final Deque<Command> history = new ArrayDeque<>();

    public void execute(Command command) {
        command.execute();
        history.push(command);
    }

    public void undo() {
        if (history.isEmpty()) {
            return;
        }

        Command last = history.pop();
        last.undo();
    }
}
```

### How undo finds the right method

```mermaid
sequenceDiagram
    participant M as Main
    participant N as Notepad
    participant H as History
    participant D as DeleteCommand
    participant E as TextEditor
    M->>N: undo()
    N->>H: pop()
    H-->>N: Most recent command
    N->>D: last.undo()
    D->>E: append(removed)
```

The variable `last` has type `Command`. Java calls the actual object's implementation. There is no need to check which kind of edit it was.

## 06 Main

Use the same editor for every command. Create a fresh command object for each edit so its undo information stays independent.

**Create `src/notepad/Main.java`**

```java
package notepad;

public class Main {
    public static void main(String[] args) {
        TextEditor editor = new TextEditor();
        Notepad app = new Notepad();

        app.execute(new TypeCommand(editor, "Hello"));
        System.out.println(editor.getText());

        app.execute(new TypeCommand(editor, " Java"));
        System.out.println(editor.getText());

        app.execute(new DeleteCommand(editor, 5));
        System.out.println(editor.getText());

        app.undo();
        System.out.println(editor.getText());

        app.undo();
        System.out.println(editor.getText());
    }
}
```

Run **notepad.Main** in IntelliJ or use Windows Command Prompt in the Notepad folder.

```cmd
javac -d out src\notepad\*.java
java -cp out notepad.Main
```

**Verified output**

```text
Hello
Hello Java
Hello
Hello Java
Hello
```

## Dry run

The leading space in `" Java"` counts as one character. The rightmost command in each row is on top of the stack.

| Step | Action | Document | History, oldest first |
|---|---|---|---|
| 1 | Type Hello | Hello | Type Hello |
| 2 | Type a space and Java | Hello Java | Type Hello → Type Java |
| 3 | Delete 5 | Hello | Type Hello → Type Java → Delete 5 |
| 4 | Undo deletion | Hello Java | Type Hello → Type Java |
| 5 | Undo typing | Hello | Type Hello |

**Why the two undo calls differ** · The first pops DeleteCommand and restores the saved text. The next pops TypeCommand and removes the text it added. A third undo would leave an empty document.

## One small check

This optional check covers undoing a deletion, undoing typing and pressing undo with empty history. Enable assertions with `-ea`.

**Create `test/notepad/UndoCheck.java`**

```java
package notepad;

public class UndoCheck {
    public static void main(String[] args) {
        TextEditor editor = new TextEditor();
        Notepad app = new Notepad();

        app.execute(new TypeCommand(editor, "ABC"));
        app.execute(new DeleteCommand(editor, 2));
        assert editor.getText().equals("A");

        app.undo();
        assert editor.getText().equals("ABC");

        app.undo();
        assert editor.getText().isEmpty();

        app.undo();
        assert editor.getText().isEmpty();
        System.out.println("Undo PASS");
    }
}
```

```cmd
javac -d out src\notepad\*.java test\notepad\UndoCheck.java
java -ea -cp out notepad.UndoCheck
```

Expected output is `Undo PASS`.

**Scope** · This is an in-memory console demo. All edits go through Notepad in one thread. The example uses Java string lengths, so multi-unit characters such as emoji require extra care. Closing the program clears the document and its history.
