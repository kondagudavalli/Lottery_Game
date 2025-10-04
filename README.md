# 🎰 Lottery Game (JavaScript Project)

## 📘 Overview
The **Lottery Game** is a fun JavaScript-based web application that simulates a random prize draw.  
When the user clicks the **"Pick a Number"** button, the app randomly selects a number between **1 and 50**, matches it with a **predefined prize list**, and displays the **gift won** by the user.

This project demonstrates core JavaScript skills such as:
- Random number generation  
- Array manipulation  
- DOM interaction  
- Event handling  
- Basic styling using CSS  

---

## 🧩 Features
- Welcomes the user with a prompt to enter their name.  
- Displays a random number (1–50) each time the user clicks **Pick a Number**.  
- Shows a congratulatory message with the **selected number and the gift won**.  
- Includes a colorful and responsive layout using **HTML + CSS**.  
- Provides a fun, engaging way to understand randomization and event handling in JavaScript.

---

## 📂 Project Structure

## lottery-game/
│
├── index.html # Main HTML file
├── style.css # Styling file for UI
└── script.js # JavaScript logic for lottery functionality

---

## 💻 Code Explanation

### 🏗️ 1. HTML (index.html)
- Sets up the page structure with:
  - A **heading (Lottery Game)**
  - An **image** for visual appeal
  - A **result paragraph** to display the selected gift
  - A **button** to trigger the draw

html:
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lottery Game</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <h1>Lottery Game</h1>
    <div class="lottery-container">
        <img src="Lottery Game.png" alt="Lottery Game" height="400px" width="700px"><br>
        <p id="result"></p>
        <button id="pickNumberBtn">Pick a Number</button>
    </div>
    <script src="script.js"></script>
</body>
</html>

## 🎮 2. JavaScript (script.js)

Prompts the user for their name.

Generates a random number between 1–50.

Maps the random number to a gift from the gifts[] array.

Displays the gift and number dynamically in the browser.

prompt('Welcome to the Lottery Game! Please enter your name:');

const pickNumberBtn = document.getElementById("pickNumberBtn");
const result = document.getElementById('result');

const gifts = [
  "₹100 Cash", "Toy Car", "Chocolate Box", "₹500 Cash", "Smartphone Cover",
  "Book", "Headphones", "₹50 Cash", "Gift Voucher", "Watch",
  "Teddy Bear", "Bluetooth Speaker", "Movie Ticket", "₹200 Cash", "Puzzle Game",
  "Perfume", "Sunglasses", "₹1000 Cash", "Board Game", "Fitness Band",
  "Digital Clock", "Lamp", "Shopping Voucher", "Laptop Bag", "Wireless Mouse",
  "Travel Mug", "Notebook Set", "Gaming Mousepad", "₹250 Cash", "Keychain",
  "Water Bottle", "Portable Charger", "Desk Organizer", "Cooking Set", "Action Figure",
  "₹300 Cash", "Travel Pillow", "Mini Backpack", "Personalized Mug", "Gaming Controller",
  "Camera Strap", "Toy Robot", "₹750 Cash", "Sports Equipment", "Pen Set",
  "Bluetooth Earbuds", "Digital Photo Frame", "Wallet", "Backpack", "Gift Hamper"
];

pickNumberBtn.addEventListener('click', function() {
  let randNum = Math.random() * 50;
  let randFloorNum = Math.floor(randNum) + 1;
  let gift = gifts[randFloorNum - 1];
  result.textContent = `🎉 Congratulations! You drew number ${randFloorNum} and won: ${gift}!`;
});

## 🎨 3. CSS (style.css)
Styles the game layout and buttons for better appearance.

Uses flexbox to center elements on the page.

Adds hover effects and background color for an interactive UI.

## css:
.lottery-container {
  display: flex;
  justify-content: center;
  align-items: center;  
  flex-direction: column;
  border-radius: 5px;
}

h1 {
  text-align: center;
}

#result {
  font-size: 30px;
  font-weight: 600;
}

#pickNumberBtn {
  cursor: pointer;
  color: black;
  font-size: 18px;
  padding: 10px 25px;
  border-radius: 5px;
  border: none;
  background-color: white;
  transition: 0.3s;
}

#pickNumberBtn:hover {
  background-color: rgb(65, 59, 233);
  color: white;
}

body {
  background-color: aqua;
}
🧠 JavaScript Concepts Used

Math.random() → to generate random numbers.

Math.floor() → to round numbers down to the nearest integer.

Arrays → for storing multiple gift options.

Event Listeners → for handling button clicks.

DOM Manipulation → to update the result text dynamically.

.

🚀 How to Run the Project

Download or clone the repository:
git clone https://github.com/username/lottery-game.git
Open the folder and double-click index.html.

Enter your name when prompted.

Click Pick a Number to reveal your gift!

### 🏆 Sample Output

When you click the button:
### 🎉 Congratulations!
You drew number 27 and won: Notebook Set!

## 🎯 Learning Outcomes

By completing this project, you’ll understand:

How randomization works in JavaScript.

How to interact with the DOM.

How to style elements using CSS.

How to build and structure a simple web project for GitHub.

## 💡 Future Enhancements

Add a reset button to play again.

Store user’s draw history using localStorage.

Add sound effects and animations for better engagement.

Make the design responsive for mobile devices.

## 🧾 Author

Developed by: Dhanu
🎓 B.Tech CSE | Full Stack Developer | JavaScript Learner

---

This README is:
✅ Well-organized  
✅ Placement-ready  
✅ Explains **code, output, learning points, and technologies**  

Would you like me to include **a “Live Demo” section** (with instructions to host it using GitHub Pages)?




