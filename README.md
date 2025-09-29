# oddball-code-challenge-repo-1759153351682-sampson-full-stack

# Coding Challenge

## Problem Description
Bryce, for this full stack position, you will be tasked with building a simple web application that allows users to manage a list of tasks. This challenge is designed to assess your abilities at a junior level in both front-end and back-end development.

## Requirements
- Create a RESTful API in Java that allows users to perform CRUD operations on tasks.
- Develop a React front-end that communicates with the API to display the tasks and allow users to add, edit, and delete tasks.
- The application should handle user input validation and display appropriate messages.
- Ensure that the application is responsive and works on both desktop and mobile devices.

## Technical Specifications  
- **Backend:** Java with Spring Boot framework
- **Frontend:** React (create-react-app)
- **Database:** In-memory storage (use a simple list to hold tasks)
- **Time Limit:** 90 minutes

## Starter Files

### File 1: `TaskController.java`
```java
import org.springframework.web.bind.annotation.*;
import java.util.ArrayList;
import java.util.List;

@RestController
@RequestMapping("/api/tasks")
public class TaskController {
    private List<Task> tasks = new ArrayList<>();

    @GetMapping
    public List<Task> getTasks() {
        return tasks;
    }

    @PostMapping
    public void addTask(@RequestBody Task task) {
        tasks.add(task);
    }

    @PutMapping("/{id}")
    public void updateTask(@PathVariable int id, @RequestBody Task task) {
        tasks.set(id, task);
    }

    @DeleteMapping("/{id}")
    public void deleteTask(@PathVariable int id) {
        tasks.remove(id);
    }
}
```

### File 2: `Task.js`
```javascript
import React, { useState, useEffect } from 'react';
import axios from 'axios';

const Task = () => {
    const [tasks, setTasks] = useState([]);
    const [taskName, setTaskName] = useState('');

    useEffect(() => {
        fetchTasks();
    }, []);

    const fetchTasks = async () => {
        const response = await axios.get('/api/tasks');
        setTasks(response.data);
    };

    const addTask = async () => {
        await axios.post('/api/tasks', { name: taskName });
        setTaskName('');
        fetchTasks();
    };

    return (
        <div>
            <h1>Task List</h1>
            <input
                type="text"
                value={taskName}
                onChange={(e) => setTaskName(e.target.value)}
            />
            <button onClick={addTask}>Add Task</button>
            <ul>
                {tasks.map((task, index) => (
                    <li key={index}>{task.name}</li>
                ))}
            </ul>
        </div>
    );
};

export default Task;
```

### File 3: `Task.java`
```java
public class Task {
    private String name;

    public Task() {}

    public Task(String name) {
        this.name = name;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }
}
```

## Sample Data
- Sample Task Data (in JSON format):
```json
[
    { "name": "Task 1" },
    { "name": "Task 2" },
    { "name": "Task 3" }
]
```

## Evaluation Criteria
- Correctness: Does the application meet the specified requirements?
- Code Quality: Is the code clean, well-structured, and easy to understand?
- Functionality: Does the application handle user input and display messages appropriately?
- Responsiveness: Is the application usable on both desktop and mobile devices?

## Submission Instructions
Please submit your project as a zip file containing the source code. Ensure that your project can be run locally with clear instructions in a README file on how to start the application.