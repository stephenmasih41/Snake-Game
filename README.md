# 🐍 Snake Game - Day 21 of Python Bootcamp 🎉

Welcome to my **Snake Game** project!  
This is **Day 21** of my Python Bootcamp journey 🚀, where I built the classic Snake Game using the **turtle graphics** module in Python.  

---

## 📖 Project Overview
The game is inspired by the old-school Snake 🐍 game we all loved.  
- 🎮 You control a snake on the screen.  
- 🍏 The snake eats food, grows longer, and increases your score.  
- 🚧 The game ends if you hit the wall or collide with your own tail.  

---

## 🛠️ Files in the Project

### 1️⃣ **main.py**
This is the **entry point** of the game.  
- Sets up the screen (`600x600`, black background).  
- Initializes the **Snake**, **Food**, and **Scoreboard** objects.  
- Handles the **game loop**: moving the snake, detecting collisions, updating the score, and ending the game when necessary.  

🔑 **Highlights**:  
- `screen.listen()` + `screen.onkey()` ➝ controls for snake movement ⬆️⬇️⬅️➡️  
- Detects **collision with food** → grows snake + increases score.  
- Detects **collision with walls** → game over.  
- Detects **collision with tail** → game over.  

---

### 2️⃣ **snake.py**
This file contains the `Snake` class 🐍.  
It manages the snake's body and movement.  

🔑 **Key Features**:
- `create_snake()` ➝ builds the starting snake with 3 segments.  
- `move()` ➝ makes the snake move forward by shifting each segment’s position.  
- `extend()` ➝ adds a new segment whenever food is eaten.  
- Direction methods (`up()`, `down()`, `left()`, `right()`) ➝ ensure snake doesn’t reverse into itself.  

---

### 3️⃣ **food.py**
This file contains the `Food` class 🍎.  
It inherits from `Turtle` and represents the snake’s food.  

🔑 **Key Features**:
- Randomly spawns blue food (`circle` shape, small size) at different positions.  
- `refresh()` ➝ generates a new random location for the food when eaten.  

---

### 4️⃣ **scoreboard.py**
This file contains the `Scoreboard` class 📝.  
It tracks and displays the player’s score.  

🔑 **Key Features**:
- Shows the score at the top of the screen.  
- `increase_score()` ➝ updates the score whenever food is eaten.  
- `game_over()` ➝ displays a "GAME OVER" message at the center when the snake crashes.  

---

## 🎮 Controls
- ⬆️ **Up Arrow** → Move up  
- ⬇️ **Down Arrow** → Move down  
- ⬅️ **Left Arrow** → Move left  
- ➡️ **Right Arrow** → Move right  

---
## 🏆 What I Learned
- How to use **OOP (Object-Oriented Programming)** in Python.
- Managing multiple classes (`Snake`, `Food`, `Scoreboard`) to structure the project.
- Using slicing (`segments[1:]`) to check for tail collisions.
- Handling **events** and **keybindings** with `screen.onkey()`.
- Building a fully functional game loop using `time.sleep()` and `screen.update()`.
---
## 🎯 Bootcamp Progress
✅ Day 21 complete!  
This project was an amazing step forward in my Python journey. More projects coming soon 🚀
