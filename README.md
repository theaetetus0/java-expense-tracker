# Expense Tracker

A Java Swing desktop app for tracking personal expenses. You can add, edit and
categorize expenses, see your spending broken down by category in a live pie
chart, and save your data to JSON so it's still there next time.

## Features

- **Manage expenses:** add, remove, rename and recategorize expenses, change
  their cost, and mark them paid or unpaid.
- **Spending breakdown:** a custom pie chart, drawn with Java 2D, shows what
  share of your spending goes to each category. It redraws whenever the data
  changes.
- **Summary info:** see how many expenses you have and what they cost in total.
- **Save and load:** your expense list is saved to and loaded from a JSON file.
- **Event log:** every change is recorded with a timestamp, and the full log
  is printed to the console when you close the app.

## Tech stack

| Area | Tools |
|------|-------|
| Language | Java |
| UI | Swing, Java 2D (`Graphics2D`) |
| Persistence | `org.json` |
| Testing | JUnit 5 |
| Code quality | Checkstyle, JaCoCo |

## Design

![UML class diagram](UML_Design_Diagram.jpg)

The code is split into three packages:

- **`model`**: the domain classes (`Expense`, `ExpenseList`) and the event
  log. These have no UI code, so they can be unit tested on their own.
- **`persistence`**: `JsonReader` and `JsonWriter`, plus a `Writable`
  interface for classes that can turn themselves into JSON.
- **`ui`**: the Swing GUI (`ExpenseTrackerGUI`), the custom `PieGraph`
  component, and an earlier command-line version (`ExpenseTracker`).

Some of the design choices:

- **Singleton event log.** `EventLog` is a singleton, so model classes can log
  changes without needing a reference to the UI.
- **Command-style actions.** Each menu and button action is its own
  `AbstractAction` subclass, so each behaviour lives in one small class.
- **Separate persistence.** `Writable` keeps the JSON code out of the domain
  logic, so you could swap the storage format without changing the model.

## Getting started

You'll need JDK 17 or newer. The required libraries are already in `lib/`, so
you don't need a build tool.

```sh
# Compile
javac -d bin -cp "lib/*" $(find src -name '*.java')

# Run the app
java -cp "bin:lib/*" ui.Main

# Run the tests
java -jar lib/junit-platform-console-standalone-1.10.2.jar execute \
  -cp "bin:lib/json-20250517.jar:lib/JacocoExcludeFromReportAnnotation.jar" \
  --scan-classpath
```

On Windows, use `;` instead of `:` to separate classpath entries.

## Using the app

- The table on the left lists your expenses. It scrolls if the list gets long.
- Use **Add Expense** and **Remove Expense** to change the list.
- Open the **Edit Expenses** menu to rename an expense, change its category or
  cost, or change whether it's paid.
- Open the **Expense Info** menu to see how many expenses you have and what
  they cost in total.
- Once you've added at least one expense, the pie chart on the right shows
  your spending by category.
- **Save Expenses** and **Load Expenses** write your list to and read it from
  `data/ExpenseList.json`.

### Sample event log

This is what gets printed to the console when you close the app:

```text
Fri Nov 28 13:53:44 PST 2025
Added expense, Name: McDonalds, Category: Food, Cost: 10.0, Payment Status: true

Fri Nov 28 13:53:56 PST 2025
Removed expense, Name: Swimming Pass, Category: Recreation

Fri Nov 28 13:54:07 PST 2025
Changed Expense Cost, Name: Rock, Previous Cost: 8.0, New Cost: 10.0

Fri Nov 28 13:54:32 PST 2025
Saved expense list
```

## Testing

The `model` and `persistence` packages have JUnit 5 tests, including
save-and-reload tests that use the JSON files in `data/`. The UI classes are
left out of the JaCoCo coverage report.

## Future improvements

- Move each GUI panel (the expense table, the buttons and the chart) into its
  own class, so that `ExpenseTrackerGUI` is less tightly coupled and each
  panel is easier to test.
- Replace the separate `ExpenseList` methods that loop over the list with one
  query method that takes a parameter.
- Add date tracking so you can see spending by month.

---

Built as the term project for UBC CPSC 210 (Software Construction).
