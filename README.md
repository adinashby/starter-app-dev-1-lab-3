# Application Development 1 (Desktop) - Lab 3

This template repository is the starter project for Application Development 1 (Desktop) Lab 3. Written in C# using WPF.

### Questions

1. **Build the WPF Interface (XAML GUI)**
   - Create a WPF window with:
     - A `Button` named `LoadButton` with the text **Load Todos**
     - A `Button` named `ClearButton` with the text **Clear**
     - A `TextBox` named `SearchBox` for filtering todos by title
     - A `TextBlock` named `StatusText` to show messages such as `Ready`, `Loading...`, or number of records loaded
     - A `DataGrid` named `TodosGrid` to display the API data

   - The `DataGrid` must show these columns:
     - `Id`
     - `UserId`
     - `Title`
     - `Completed`

   - Use layout containers learned in GUI Programming (`Grid`, `StackPanel`) to keep the interface clean and organized.

2. **Fetch the Web API Data (HttpClient + async/await)**
   - Create a `Todo` class with these properties:
     - `int UserId`
     - `int Id`
     - `string Title`
     - `bool Completed`

   - In the `LoadButton_Click` event:
     - Call the API endpoint: `https://jsonplaceholder.typicode.com/todos`
     - Use `HttpClient` and `await` to fetch the data
     - Use `System.Text.Json` to convert the JSON into a `List<Todo>`

   - Requirements:
     - Do **not** freeze the UI while loading
     - Disable the Load button while the request is running
     - Update `StatusText` when loading starts and when loading finishes

3. **Display and Filter the Data (GUI Interaction)**
   - After loading the API data:
     - Show the todos in `TodosGrid`
     - Show a status message such as: `Loaded 200 todos.`

   - In the `SearchBox_TextChanged` event:
     - Filter the currently loaded list by checking whether the todo `Title` contains the typed text
     - The filtering should be case-insensitive

   - If the search box is empty, show the full list again

4. **Clear + Error Handling**
   - In the `ClearButton_Click` event:
     - Clear the search box
     - Remove all rows from the `DataGrid`
     - Reset the saved list in memory
     - Set `StatusText` to `Cleared.`

   - Add proper error handling in your API-loading code:
     - Handle network errors using `try/catch`
     - If something goes wrong, show a friendly message in `StatusText`
     - Your program should not crash if the API request fails

### Requirements / Hints

- Use `async void` only for WPF event handlers such as button clicks.
- Use `List<Todo>` to store the full set of records after loading.
- Keep one list for all todos, and use a filtered list for searching.
- `Completed` can be shown as:
  - `True / False`, or
  - a `DataGridCheckBoxColumn` if you want a better visual display.

- Do not use console input/output in this lab. Everything should be done through the WPF interface.

### Suggested files

- `MainWindow.xaml`
- `MainWindow.xaml.cs`
- `Todo.cs`

### Bonus (Optional)

- Add a second button: **Show Completed Only**
- Add a second button: **Show Incomplete Only**
- Add a `ComboBox` to filter by `UserId`

### Sample Output

![](Q1_1.png)

![](Q1_2.png)

![](Q1_3.png)
