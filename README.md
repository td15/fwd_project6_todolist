# To-Do List Application

A modern, responsive to-do list application built with vanilla HTML, CSS, and JavaScript. This application provides a clean and intuitive interface for managing your daily tasks efficiently.

## Features

### ✨ Core Functionality
- **Add Tasks**: Create new tasks with a simple input field
- **Mark Complete**: Check off completed tasks with checkboxes
- **Edit Tasks**: Modify existing task text inline
- **Delete Tasks**: Remove individual tasks or clear all at once
- **Task Filtering**: View all, active, or completed tasks
- **Task Statistics**: See total, completed, and remaining task counts

### 🎨 User Experience
- **Responsive Design**: Works seamlessly on desktop and mobile devices
- **Modern UI**: Clean, gradient-based design with smooth animations
- **Real-time Updates**: Instant feedback and live statistics
- **Local Storage**: Tasks persist between browser sessions
- **Notifications**: Toast-style notifications for user actions
- **Empty States**: Helpful messages when no tasks exist

### 🔧 Technical Features
- **Vanilla JavaScript**: No external dependencies or frameworks
- **ES6+ Classes**: Modern JavaScript architecture
- **Local Storage API**: Data persistence without server requirements
- **Responsive CSS**: Mobile-first design approach
- **Font Awesome Icons**: Professional iconography

## How to Use

### Getting Started
1. Open `index.html` in your web browser
2. The application will load with sample tasks to demonstrate functionality
3. Start adding your own tasks using the input field

### Adding Tasks
1. Type your task in the input field
2. Press Enter or click the "Add Task" button
3. Your task will appear at the top of the list

### Managing Tasks
- **Complete a Task**: Click the checkbox next to any task
- **Edit a Task**: Click the yellow edit button (pencil icon)
- **Delete a Task**: Click the red delete button (trash icon)

### Filtering Tasks
Use the filter buttons to view different task states:
- **All**: Shows all tasks (default view)
- **Active**: Shows only incomplete tasks
- **Completed**: Shows only completed tasks

### Bulk Actions
- **Clear Completed**: Removes all completed tasks at once
- **Clear All**: Removes all tasks (with confirmation)

## File Structure

```
fswdporject6/
├── index.html          # Main HTML structure
├── style.css           # CSS styling and responsive design
├── script.js           # JavaScript functionality
└── README.md           # This documentation file
```

## Browser Compatibility

This application works in all modern browsers that support:
- ES6+ JavaScript features
- CSS Grid and Flexbox
- Local Storage API
- CSS Custom Properties

## Customization

### Styling
- Modify `style.css` to change colors, fonts, and layout
- The color scheme uses CSS custom properties for easy theming
- Responsive breakpoints are set at 768px for mobile devices

### Functionality
- Edit `script.js` to add new features or modify existing behavior
- The `TodoApp` class is well-structured for easy extension
- Local storage key is 'todos' - change this if needed

### Sample Data
- Sample tasks are included for demonstration
- Remove the sample data section in `script.js` for production use

## Development Notes

### Architecture
- **Class-based Design**: Uses ES6 classes for clean organization
- **Event Delegation**: Efficient event handling for dynamic content
- **Local Storage**: Persistent data storage without external dependencies
- **Responsive Design**: Mobile-first CSS approach

### Performance
- Minimal DOM manipulation
- Efficient event binding
- Smooth animations with CSS transitions
- Optimized rendering with filtered views

## Future Enhancements

Potential features that could be added:
- Task categories/tags
- Due dates and reminders
- Task priority levels
- Export/import functionality
- Dark mode theme
- Task search functionality
- Drag and drop reordering

## License

This project is open source and available under the MIT License.

## Support

For questions or issues, please refer to the code comments or create an issue in the project repository.

---

**Happy Task Managing!** 🎯
