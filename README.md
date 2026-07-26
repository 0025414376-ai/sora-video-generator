# sora-video-generator
logistic
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sora Video Prompt Generator</title>

    <link rel="stylesheet" href="style.css">

    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
</head>

<body>

<div class="container">

    <header>
        <h1>🎬 Sora Video Prompt Generator</h1>
        <p>Tạo Prompt chuyên nghiệp cho Sora AI</p>
    </header>

    <section class="card">

        <label>Chủ đề</label>

        <select id="topic">

            <option>Logistics</option>

            <option>Thiên tai</option>

            <option>Giao thông</option>

            <option>Giáo dục</option>

            <option>Y tế</option>

        </select>

        <label>Điều kiện khách quan</label>

        <textarea
            id="objective"
            placeholder="Ví dụ:
- Mưa lớn
- Đường trơn
- Ban đêm"></textarea>

        <label>Điều kiện chủ quan</label>

        <textarea
            id="subjective"
            placeholder="Ví dụ:
- Tài xế buồn ngủ
- Chạy quá tốc độ"></textarea>

        <label>Thời lượng</label>

        <select id="duration">

            <option>5 giây</option>

            <option selected>10 giây</option>

            <option>20 giây</option>

            <option>30 giây</option>

        </select>

        <label>Phong cách</label>

        <select id="style">

            <option>Cinematic</option>

            <option>Realistic</option>

            <option>Documentary</option>

            <option>Anime</option>

            <option>3D Animation</option>

        </select>

        <button id="generateBtn">

            🎥 Tạo Prompt

        </button>

    </section>

    <section class="result">

        <h2>Prompt Sora</h2>

        <textarea
            id="output"
            readonly
            placeholder="Prompt sẽ xuất hiện tại đây..."></textarea>

        <div class="buttons">

            <button id="copyBtn">

                📋 Sao chép

            </button>

            <button id="clearBtn">

                🗑 Xóa

            </button>

        </div>

    </section>

</div>

<script src="script.js"></script>

</body>
</html>
