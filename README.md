<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Một Trang Web Thật Vui Vẻ!</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Comic+Sans+MS&display=swap');

        body {
            font-family: 'Comic Sans MS', cursive, sans-serif;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            background-color: #f7f3f9;
            color: #333;
            text-align: center;
            animation: background-color-change 10s infinite alternate;
        }

        @keyframes background-color-change {
            0% { background-color: #f7f3f9; }
            25% { background-color: #ffe6f2; }
            50% { background-color: #e6f7ff; }
            75% { background-color: #f2ffe6; }
            100% { background-color: #f7f3f9; }
        }

        .container {
            background-color: white;
            padding: 40px 60px;
            border-radius: 20px;
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
            border: 5px solid #ff69b4;
            transform: rotate(-3deg);
            transition: transform 0.3s ease-in-out;
        }

        .container:hover {
            transform: rotate(0deg) scale(1.05);
        }

        h1 {
            color: #ff69b4;
            font-size: 3em;
            margin-bottom: 20px;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.2);
        }

        p {
            font-size: 1.2em;
            color: #555;
            line-height: 1.6;
        }

        .cta-button {
            display: inline-block;
            margin-top: 30px;
            padding: 15px 30px;
            font-size: 1.2em;
            color: white;
            background-color: #ff69b4;
            border: none;
            border-radius: 50px;
            text-decoration: none;
            box-shadow: 0 5px 15px rgba(255, 105, 180, 0.4);
            transition: transform 0.2s, background-color 0.2s;
        }

        .cta-button:hover {
            background-color: #e65a9e;
            transform: translateY(-3px);
            box-shadow: 0 8px 20px rgba(255, 105, 180, 0.6);
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Chào mừng đến với thế giới của niềm vui!</h1>
        <p>
            Đây là một trang web được tạo ra để mang lại nụ cười cho bạn. Hãy khám phá và tận hưởng sự đơn giản nhưng đầy màu sắc này.
        </p>
        <p>
            Cuộc sống thật tuyệt vời khi chúng ta biết tìm thấy niềm vui trong những điều nhỏ nhặt nhất.
        </p>
        <a href="#" class="cta-button">Bấm vào đây để cười!</a>
    </div>
</body>
</html>
