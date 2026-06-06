# ballet-todo
This custom-built web application transforms an overwhelming school workload into a soft, romanticized, "ballet-core" productivity experience. Designed with a delicate aesthetic, it turns a long list of history and global politics assignments into a beautiful, mindful daily routine.
Here is a complete, single-file website code for your "Ballet Core" inspired To-Do list. It features a soft light pink aesthetic, silk/satin vibes, elegant typography, and interactive checkboxes that cross out items when you complete them.
### How to Use This Code:
 1. **Copy the code** in the box below.
 2. Open a text editor on your computer (like Notepad on Windows or TextEdit on Mac).
 3. Paste the code and save the file as **todo.html**.
 4. **Double-click** the saved file, and it will open perfectly as a gorgeous website in your web browser!
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🩰 My Soft Ballet To-Do List 🩰</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400..700;1,400..700&family=Quicksand:wght@400;600&display=swap');

        :root {
            --ballet-pink: #fbeee6;
            --silk-pink: #f7dcd0;
            --ribbon-pink: #e8b4b8;
            --deep-rose: #6e4c4f;
            --soft-white: #fffdfc;
        }

        body {
            font-family: 'Quicksand', sans-serif;
            background: linear-gradient(135deg, var(--ballet-pink), var(--silk-pink));
            background-attachment: fixed;
            color: var(--deep-rose);
            margin: 0;
            padding: 40px 20px;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }

        .container {
            background-color: rgba(255, 253, 252, 0.85);
            backdrop-filter: blur(10px);
            max-width: 650px;
            width: 100%;
            border-radius: 24px;
            padding: 35px;
            box-shadow: 0 10px 30px rgba(232, 180, 184, 0.3);
            border: 1px solid rgba(255, 255, 255, 0.6);
        }

        header {
            text-align: center;
            margin-bottom: 30px;
            position: relative;
        }

        h1 {
            font-family: 'Playfair Display', serif;
            font-size: 2.2rem;
            font-style: italic;
            font-weight: 600;
            margin: 0 0 10px 0;
            color: var(--deep-rose);
            letter-spacing: 1px;
        }

        .subtitle {
            font-size: 0.9rem;
            text-transform: uppercase;
            letter-spacing: 2px;
            color: var(--ribbon-pink);
            font-weight: 600;
        }

        .stats {
            font-size: 0.85rem;
            margin-top: 10px;
            font-style: italic;
            opacity: 0.8;
        }

        .todo-list {
            list-style: none;
            padding: 0;
            margin: 0;
        }

        .todo-item {
            display: flex;
            align-items: center;
            padding: 14px 18px;
            background-color: var(--soft-white);
            border-radius: 14px;
            margin-bottom: 12px;
            box-shadow: 0 2px 8px rgba(232, 180, 184, 0.1);
            transition: all 0.3s ease;
            border: 1px solid rgba(247, 220, 208, 0.5);
            cursor: pointer;
        }

        .todo-item:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(232, 180, 184, 0.2);
            border-color: var(--ribbon-pink);
        }

        /* Beautiful Custom Checkbox */
        .checkbox-container {
            position: relative;
            margin-right: 15px;
            display: flex;
            align-items: center;
        }

        .real-checkbox {
            opacity: 0;
            position: absolute;
            cursor: pointer;
            height: 0;
            width: 0;
        }

        .custom-checkbox {
            height: 22px;
            width: 22px;
            background-color: var(--soft-white);
            border: 2px solid var(--ribbon-pink);
            border-radius: 50%; /* Ribbon ribbon-loop/ballerina bow vibes */
            display: inline-block;
            position: relative;
            transition: all 0.3s ease;
        }

        .todo-item:hover .custom-checkbox {
            background-color: var(--ballet-pink);
        }

        .real-checkbox:checked ~ .custom-checkbox {
            background-color: var(--ribbon-pink);
            border-color: var(--ribbon-pink);
        }

        .custom-checkbox:after {
            content: "";
            position: absolute;
            display: none;
            left: 7px;
            top: 3px;
            width: 5px;
            height: 10px;
            border: solid white;
            border-width: 0 2px 2px 0;
            transform: rotate(45deg);
        }

        .real-checkbox:checked ~ .custom-checkbox:after {
            display: block;
        }

        /* Text Content Styling */
        .todo-text-container {
            display: flex;
            flex-direction: column;
            flex-grow: 1;
        }

        .todo-text {
            font-size: 1.05rem;
            font-weight: 600;
            transition: all 0.3s ease;
            color: var(--deep-rose);
        }

        .todo-time {
            font-size: 0.8rem;
            color: var(--ribbon-pink);
            margin-top: 2px;
        }

        /* Checked / Completed State */
        .real-checkbox:checked ~ .todo-text-container .todo-text {
            text-decoration: line-through;
            color: #bfa3a5;
            font-weight: 400;
        }

        .real-checkbox:checked ~ .todo-text-container .todo-time {
            color: #d9c5c7;
            text-decoration: line-through;
        }
        
        .real-checkbox:checked ~ .todo-item {
            background-color: rgba(255, 253, 252, 0.5);
        }

        /* Cute decorative bow element at the bottom */
        .footer-bow {
            text-align: center;
            font-size: 1.5rem;
            margin-top: 30px;
            opacity: 0.6;
            color: var(--ribbon-pink);
        }
    </style>
</head>
<body>

    <div class="container">
        <header>
            <h1>🩰 academic prima ballerina 🩰</h1>
            <div class="subtitle">Assignments & Tasks Due</div>
            <div class="stats" id="stats-text">0 / 23 completed</div>
        </header>

        <ul class="todo-list" id="todo-list">
            <script>
                const tasks = [
                    "Iran and the Cold War",
                    "The Israel Gaza Campaign Explained",
                    "The 1948 War and Aftermath",
                    "The Origins of Zionism and Arab Nationalism",
                    "Modern China Test",
                    "China and Corporate Espionage",
                    "The Belt and Road Initiative",
                    "China and the South China Sea",
                    "Iran's Revolution",
                    "Unit 2 Test Part 2",
                    "Unit 2 Review Part 2",
                    "Putin and the Presidents",
                    "The End of the Cold War... and the Start of Another",
                    "The JCPOA (Join Cooperative Plan of Action)",
                    "US Actions and Policy Towards Iran",
                    "Iran and US....Peace?",
                    "Iran v. The US: From Allies to Enemies",
                    "China's Social Credit System",
                    
                    // Items from Image 1 (Bottom/Earlier part of your list)
                    "Final",
                    "Unit 2 Test Part 1",
                    "Unit 2 Part 1 Review",
                    "Nuclear Weapons and the Cold War",
                    "North Korea Choices",
                    "Inside North Korea",
                    "The Korean War Review",
                    "Communism v. Capitalism",
                    "Origins of the Cold War",
                    "Globalization Test",
                    "The End of Globalization?",
                    "Is Wal-Mart Good for America?",
                    "The Upside and Downside of Globalization",
                    "Where is Stuff Made?",
                    "Introduction to the Global Market"
                ];

                const listContainer = document.getElementById('todo-list');
                
                tasks.forEach((task, index) => {
                    const li = document.createElement('li');
                    li.className = 'todo-item';
                    li.onclick = function(e) {
                        // Prevent double triggering if clicking directly on the checkbox label
                        if(e.target.tagName !== 'INPUT' && e.target.className !== 'custom-checkbox') {
                            const cb = this.querySelector('.real-checkbox');
                            cb.checked = !cb.checked;
                            updateStats();
                        }
                    };

                    li.innerHTML = `
                        <label class="checkbox-container">
                            <input type="checkbox" class="real-checkbox" onchange="updateStats()">
                            <span class="custom-checkbox"></span>
                        </label>
                        <div class="todo-text-container">
                            <span class="todo-text">${task}</span>
                            <span class="todo-time">Due 11:59 pm</span>
                        </div>
                    `;
                    listContainer.appendChild(li);
                });

                function updateStats() {
                    const total = tasks.length;
                    const checked = document.querySelectorAll('.real-checkbox:checked').length;
                    document.getElementById('stats-text').innerText = `${checked} / ${total} completed`;
                }
                
                // Initialize stats on load
                window.onload = updateStats;
            </script>
        </ul>
        
        <div class="footer-bow">🎀</div>
    </div>

</body>
</html>

```
