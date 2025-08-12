<!DOCTYPE html>
<html lang="uk">
<head>
<meta charset="UTF-8" />
<title>Стопчик фортуни</title>
<style>
    body {
        font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        text-align: center;
        background: transparent;
        color: white;
        margin: 0;
        padding: 0;
        user-select: none;
        height: 100vh;
        display: flex;
        justify-content: center;
        align-items: center;
    }
    h1 {
        font-size: 2.2rem;
        margin-bottom: 15px;
        text-shadow: 0 0 10px #00aaff;
        font-weight: 700;
    }
    .container {
        background: rgba(10, 25, 47, 0.85);
        padding: 20px 25px;
        border-radius: 15px;
        box-shadow: 0 0 20px #00aaffaa;
        max-width: 350px;
        width: 90%;
        position: fixed; /* Фіксуємо контейнер на одному місці */
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
    }
    #controls {
        display: flex;
        flex-direction: column;
        gap: 12px;
        margin-top: 15px;
    }
    #optionInput {
        width: 100%;
        padding: 12px 15px;
        font-size: 1rem;
        border-radius: 10px;
        border: 2px solid #00aaff;
        background: #122b47;
        color: white;
        box-shadow: inset 0 0 6px #00557788;
        transition: border-color 0.3s ease, box-shadow 0.3s ease;
        outline: none;
        user-select: text;
        box-sizing: border-box;
    }
    #optionInput::placeholder {
        color: #99cceeaa;
        font-style: italic;
    }
    #optionInput:focus {
        border-color: #00d4ff;
        box-shadow: 0 0 8px #00d4ffaa, inset 0 0 6px #00d4ffcc;
    }
    .buttons-row {
        display: flex;
        gap: 12px;
    }
    button {
        background: #00aaff;
        border: none;
        border-radius: 10px;
        color: white;
        font-weight: 600;
        font-size: 1rem;
        padding: 12px 0;
        cursor: pointer;
        box-shadow: 0 3px 8px #0088ccaa;
        transition: all 0.2s ease;
        flex: 1;
    }
    button:hover {
        background-color: #00cfff;
        box-shadow: 0 4px 12px #00b0ffcc;
    }
    button:active {
        transform: translateY(1px);
        box-shadow: 0 2px 5px #0077aaaa;
    }
    #list {
        height: 300px; /* Збільшена висота для 18 рядків */
        overflow-y: auto;
        overflow-x: hidden;
        border: 2px solid #00aaff44;
        border-radius: 10px;
        background: rgba(10, 25, 47, 0.7);
        box-shadow: 0 0 15px #00aaff88;
        font-size: 14px;
        margin: 0 auto;
        scroll-behavior: smooth; /* Плавна прокрутка */
    }
    .item {
        height: 30px;
        line-height: 30px;
        border-bottom: 1px solid #00aaff33;
        color: white;
        padding: 0 12px;
        box-sizing: border-box;
        white-space: nowrap;
        overflow: hidden;
        text-overflow: ellipsis;
        transition: all 0.2s;
        user-select: none;
    }
    .highlight {
        background: #00d4ffcc;
        color: #001a26;
        font-weight: 600;
    }
    .winner {
        background: #00ff8aee;
        color: #004422;
        font-weight: 700;
        animation: winnerPulse 1s infinite alternate;
        position: sticky;
        top: 50%;
        transform: translateY(-50%);
    }
    @keyframes winnerPulse {
        from { box-shadow: 0 0 5px #00ff8a; }
        to { box-shadow: 0 0 15px #00ff8a; }
    }
    
    /* Стилі для скроллбару */
    #list::-webkit-scrollbar {
        width: 6px;
    }
    #list::-webkit-scrollbar-track {
        background: rgba(0, 170, 255, 0.1);
        border-radius: 3px;
    }
    #list::-webkit-scrollbar-thumb {
        background: rgba(0, 170, 255, 0.5);
        border-radius: 3px;
    }
    #list::-webkit-scrollbar-thumb:hover {
        background: rgba(0, 170, 255, 0.7);
    }
</style>
</head>
<body>

<div class="container" id="stopchyk">
    <h1>Стопчик фортуни</h1>
    <div id="list"></div>
    <div id="controls">
        <input type="text" id="optionInput" placeholder="Введи варіант призу" autocomplete="off" />
        <div class="buttons-row">
            <button onclick="addOption()">Додати</button>
            <button onclick="startSpin()">Крутити</button>
        </div>
    </div>
</div>

<script>
    let options = [];
    let spinning = false;

    function renderList(highlightIndex = -1, winnerIndex = -1) {
        const list = document.getElementById('list');
        list.innerHTML = '';
        
        // Додаємо порожні елементи, якщо варіантів менше 18
        const displayItems = options.length < 18 ? 
            [...options, ...Array(18 - options.length).fill('')] : 
            options.slice(0, 18);
        
        displayItems.forEach((opt, i) => {
            const div = document.createElement('div');
            div.className = 'item';
            if (i === highlightIndex && opt) div.classList.add('highlight');
            if (i === winnerIndex && opt) div.classList.add('winner');
            div.textContent = opt || '...';
            list.appendChild(div);
        });
        
        // Прокручуємо до виділеного елемента
        if (highlightIndex >= 0 || winnerIndex >= 0) {
            const index = winnerIndex >= 0 ? winnerIndex : highlightIndex;
            const items = list.querySelectorAll('.item');
            if (items[index]) {
                items[index].scrollIntoView({ behavior: 'smooth', block: 'center' });
            }
        }
    }

    function addOption() {
        const input = document.getElementById('optionInput');
        const text = input.value.trim();
        if (text) {
            options.push(text);
            renderList();
            input.value = '';
            input.focus();
        }
    }

    function startSpin() {
        if (options.length === 0) {
            alert("Додайте призи перед запуском!");
            return;
        }
        spin();
    }

    function spin() {
        if (spinning) return;
        spinning = true;

        let index = 0;
        let delay = 100;
        let spins = Math.floor(Math.random() * 10) + 20;

        function step() {
            renderList(index % options.length);
            index++;
            if (spins > 0) {
                spins--;
                delay += 20;
                setTimeout(step, delay);
            } else {
                let winner = (index - 1) % options.length;
                renderList(-1, winner);
                spinning = false;
            }
        }
        step();
    }
    
    // Обробка натискання Enter в полі вводу
    document.getElementById('optionInput').addEventListener('keypress', function(e) {
        if (e.key === 'Enter') {
            addOption();
        }
    });
</script>

</body>
</html>
