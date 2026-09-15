<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lời Chào Cá Nhân</title>
    <style>
        body {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            background: linear-gradient(135deg, #a8edd9, #fed6e3);
            font-family: Arial, sans-serif;
        }
        .card {
            background: white;
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
            text-align: center;
            width: 300px;
        }
        h2 { color: #333; margin-bottom: 20px; }
        input {
            width: 90%;
            padding: 10px;
            margin: 8px 0;
            border: 1px solid #ddd;
            border-radius: 8px;
            font-size: 14px;
        }
        button {
            width: 95%;
            padding: 10px;
            margin-top: 10px;
            background-color: #ff6b6b;
            color: white;
            border: none;
            border-radius: 8px;
            font-size: 16px;
            cursor: pointer;
        }
        button:hover { background-color: #ff5252; }
        .result {
            margin-top: 20px;
            font-size: 18px;
            color: #ff6b6b;
            font-weight: bold;
            display: none;
        }
    </style>
</head>
<body>

    <div class="card">
        <h2> Nhập bừa đi chị  ✨</h2>
        
        <!-- Ô nhập thông tin -->
        <input type="text" id="nameInput" placeholder="Nhập tên của bạn...">
        <input type="number" id="ageInput" placeholder="Nhập tuổi của bạn...">
        
        <button onclick="chaoBan()">Ấn vào đây đi chị nado</button>

        <!-- Nơi hiển thị kết quả -->
        <div id="greetingResult" class="result"></div>
    </div>

    <script>
        function chaoBan() {
            // Lấy giá trị người dùng nhập vào
            const ten = document.getElementById('nameInput').value;
            const tuoi = document.getElementById('ageInput').value;
            const resultDiv = document.getElementById('greetingResult');

            // Kiểm tra xem đã nhập đủ chưa
            if (ten === '' || tuoi === '') {
                alert('Bạn vui lòng nhập đầy đủ cả Tên và Tuổi nhé!');
                return;
            }

            // Tạo lời chào và hiển thị ra màn hình
            resultDiv.innerHTML = `Xin chào chị nado nhé hahahaha 👋 ăn cơm đi chị 🎈`;
            resultDiv.style.display = 'block';
        }
    </script>

</body>
</html>