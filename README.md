# TaskHub

A feature-rich, modern task management application built with HTML, CSS, and JavaScript. TaskHub includes advanced functionality for task management with a beautiful, responsive design and dark mode support.

## ✨ Features

### Core Functionality
- **Add, Edit, Delete Tasks**: Full CRUD operations for task management
- **Mark as Done**: Toggle task completion status
- **Priority Levels**: Low, Medium, and High priority with color coding
- **Due Dates**: Set and track task deadlines
- **Categories**: Organize tasks by Work, Personal, Shopping, Health, or Other

### Advanced Features
- **🔍 Search & Filter**: Search tasks by name, filter by priority and category
- **📊 Progress Tracker**: Visual progress bar showing completion percentage
- **🌙 Dark Mode**: Toggle between light and dark themes (saves preference)
- **📋 Subtasks**: Add checklists within tasks with individual completion tracking
- **🔔 Notifications**: Real-time alerts for overdue tasks and upcoming deadlines
- **📱 Responsive Design**: Optimized for desktop, tablet, and mobile devices
- **🔄 Sorting Options**: Sort by due date, priority, name, or creation date
- **💾 Local Storage**: All data persists between sessions

### User Experience
- **Modern UI**: Clean, intuitive interface with smooth animations
- **Keyboard Support**: Use Enter key to add tasks and subtasks
- **Visual Feedback**: Hover effects, transitions, and status indicators
- **Overdue Alerts**: Clear visual indicators for overdue tasks
- **Task Selection**: Click to select tasks for editing or deletion

## 🚀 Usage

### Getting Started
1. Open `index.html` in your web browser
2. Start adding tasks using the input form
3. Use the search and filter options to find specific tasks
4. Toggle dark mode using the moon/sun icon in the header

### Adding Tasks
1. Enter task name in the main input field
2. Set a due date (optional)
3. Choose priority level (Low, Medium, High)
4. Select a category
5. Add subtasks if needed (optional)
6. Click "Add Task" or press Enter

### Managing Tasks
- **Select**: Click on any task to select it
- **Edit**: Select a task and click "Edit Task" to modify it
- **Complete**: Select a task and click "Mark as Done"
- **Delete**: Select a task and click "Remove Task"

### Subtasks
- Add subtasks using the subtask input field
- Check off individual subtasks as you complete them
- View progress with "X/Y completed" counter

### Search & Filter
- **Search**: Type in the search box to filter by task name
- **Priority Filter**: Show only tasks of a specific priority
- **Category Filter**: Show only tasks from a specific category
- **Sort**: Choose how to sort your tasks (Date Created, Due Date, Priority, Name)

## 🎨 Design Features

### Color Scheme
- **Low Priority**: Green
- **Medium Priority**: Yellow
- **High Priority**: Red
- **Overdue Tasks**: Red warning indicators

### Responsive Breakpoints
- **Desktop**: Full layout with all features visible
- **Tablet**: Adjusted grid layouts for medium screens
- **Mobile**: Single-column layout optimized for touch

### Dark Mode
- Automatic theme switching with smooth transitions
- Persistent preference storage
- Optimized color schemes for both themes

## 📱 Browser Compatibility

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🛠️ Technical Details

### Technologies Used
- **HTML5**: Semantic markup and modern structure
- **CSS3**: Flexbox, Grid, CSS Variables, animations
- **JavaScript ES6+**: Classes, arrow functions, modern syntax
- **Font Awesome**: Icons for enhanced UI
- **Local Storage**: Data persistence

### Code Structure
- **Modular Design**: Clean, organized code with separation of concerns
- **Object-Oriented**: Uses ES6 classes for better organization
- **Event-Driven**: Responsive to user interactions
- **Error Handling**: Graceful handling of edge cases

## 🔧 Customization

### Adding New Categories
To add new task categories, modify the `category` select options in both HTML and JavaScript files.

### Styling Changes
The app uses CSS custom properties (variables) for easy theming. Modify the `:root` and `[data-theme="dark"]` sections in `styles.css`.

### Feature Extensions
The modular code structure makes it easy to add new features like:
- Task sharing
- Export/import functionality
- Cloud synchronization
- Advanced analytics

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🤝 Contributing

Feel free to contribute by:
1. Forking the repository
2. Creating a feature branch
3. Committing your changes
4. Opening a pull request

## 🙏 Acknowledgements

- Font Awesome for the beautiful icons
- Modern CSS techniques for responsive design
- Local Storage API for data persistence
