<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>⚡ 超快速抽獎產生器</title>
    <style>
        body { font-family: 'Microsoft JhengHei', sans-serif; background: #f4f7f6; display: flex; flex-direction: column; align-items: center; padding: 50px; }
        .container { background: white; padding: 30px; border-radius: 15px; box-shadow: 0 10px 25px rgba(0,0,0,0.1); width: 100%; max-width: 500px; }
        textarea { width: 100%; height: 150px; border: 1px solid #ddd; border-radius: 8px; padding: 10px; box-sizing: border-box; font-size: 16px; }
        button { background: #ff4757; color: white; border: none; padding: 15px 30px; border-radius: 30px; font-size: 18px; cursor: pointer; margin-top: 20px; transition: 0.3s; width: 100%; }
        button:hover { background: #ff6b81; transform: scale(1.02); }
        #result { margin-top: 30px; font-size: 24px; color: #2f3542; font-weight: bold; }
    </style>
</head>
<body>

    <div class="container">
        <h1>🎁 幸運抽獎機</h1>
        <p>請輸入參加者名單（一人一行）：</p>
        <textarea id="nameList" placeholder="小明&#10;小美&#10;老王..."></textarea>
        
        <button onclick="pickWinner()">🎉 抽出一位幸運兒！</button>

        <div id="result"></div>
    </div>

    <script>
        function pickWinner() {
            // 1. 取得文字區域的內容
            const text = document.getElementById("nameList").value;
            // 2. 把文字按「換行」切開，變成陣列 (就像 C 語言的 Array)
            const names = text.split('\n').filter(name => name.trim() !== "");

            if (names.length === 0) {
                alert("請先輸入名字喔！");
                return;
            }

            // 3. 隨機邏輯 (這就是 C 語言常用的 rand() % n)
            const randomIndex = Math.floor(Math.random() * names.length);
            const winner = names[randomIndex];

            // 4. 顯示結果
            document.getElementById("result").innerText = "恭喜獲獎者： " + winner;
        }
    </script>

</body>
</html>
