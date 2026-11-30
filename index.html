<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>QR Access</title>
    <!-- Thư viện tạo mã QR -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
        }
        body {
            background-color: #34384c;
            color: #ffffff;
            display: flex;
            flex-direction: column;
            min-height: 100vh;
        }
        /* Thanh tiêu đề trên cùng */
        .header {
            background-color: #ffffff;
            color: #111111;
            height: 48px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 0 16px;
            font-size: 17px;
            font-weight: 600;
        }
        .header-icon {
            font-size: 20px;
            color: #333;
            cursor: pointer;
            user-select: none;
        }
        /* Nội dung chính */
        .container {
            flex: 1;
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 24px 20px;
        }
        .user-info {
            font-size: 18px;
            font-weight: 500;
            letter-spacing: 0.5px;
            margin-bottom: 20px;
            text-align: center;
        }
        /* Khung thẻ trắng chứa QR */
        .ticket-card {
            width: 100%;
            max-width: 340px;
            background-color: #ffffff;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 8px 24px rgba(0, 0, 0, 0.25);
            position: relative;
        }
        .ticket-banner {
            background-color: #e6b84c;
            color: #2c2511;
            text-align: center;
            padding: 14px 10px;
            font-size: 14px;
            font-weight: 500;
            position: relative;
        }
        /* Hai vết khuyết hình bán nguyệt ở viền banner */
        .ticket-banner::before,
        .ticket-banner::after {
            content: "";
            position: absolute;
            bottom: -7px;
            width: 14px;
            height: 14px;
            background-color: #34384c;
            border-radius: 50%;
        }
        .ticket-banner::before { left: -7px; }
        .ticket-banner::after { right: -7px; }

        .ticket-body {
            padding: 18px 20px 24px;
            display: flex;
            flex-direction: column;
            align-items: center;
            color: #222222;
        }
        .timestamp {
            font-size: 15px;
            color: #333333;
            margin-bottom: 14px;
            font-variant-numeric: tabular-nums;
        }
        #qrcode {
            width: 230px;
            height: 230px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 16px;
        }
        #qrcode img, #qrcode canvas {
            width: 100% !important;
            height: 100% !important;
        }
        .refresh-btn {
            background: none;
            border: none;
            color: #444444;
            font-size: 14px;
            cursor: pointer;
            margin-bottom: 10px;
            padding: 4px 12px;
        }
        .refresh-btn:active {
            opacity: 0.6;
        }
        .countdown {
            color: #2eb872;
            font-size: 16px;
            font-weight: 600;
            font-variant-numeric: tabular-nums;
        }
        /* Ghi chú an ninh bên dưới */
        .notice {
            max-width: 340px;
            margin-top: 24px;
            font-size: 13px;
            line-height: 1.6;
            color: #d8c28a;
            text-indent: 2em;
        }
    </style>
</head>
<body>

    <div class="header">
        <span class="header-icon">&#8249;</span>
        <span>QR Access</span>
        <span class="header-icon">&bull;&bull;&bull;</span>
    </div>

    <div class="container">
        <div class="user-info" id="userInfo">V23080280 (NGÔ QUÝ THÌN)</div>

        <div class="ticket-card">
            <div class="ticket-banner">将二维码对准扫描器刷码出场</div>
            <div class="ticket-body">
                <div class="timestamp" id="currentTime">2026-11-30 18:10:00</div>
                <div id="qrcode"></div>
                <button class="refresh-btn" onclick="refreshCode()">刷新二维码</button>
                <div class="countdown" id="countdown">01:00:00</div>
            </div>
        </div>

        <div class="notice">
            尊敬的员工您好，您已进入企业涉密区域，出于企业安全考虑，您的手机摄像头将被禁止拍摄。感谢您的配合。
        </div>
    </div>

    <script>
        let remainingSeconds = 3600; // 1 giờ = 3600 giây

        // Cập nhật thời gian thực hiện tại theo định dạng YYYY-MM-DD HH:mm:ss
        function updateCurrentTimestamp() {
            const now = new Date();
            const pad = (n) => String(n).padStart(2, '0');
            const formatted = `${now.getFullYear()}-${pad(now.getMonth() + 1)}-${pad(now.getDate())} ${pad(now.getHours())}:${pad(now.getMinutes())}:${pad(now.getSeconds())}`;
            document.getElementById("currentTime").textContent = formatted;
            return formatted;
        }

        // Tạo chuỗi dữ liệu dài để mã QR dày đặc như ảnh mẫu (2)
        function generateDenseData(ts) {
            const randomToken = Array.from({ length: 64 }, () =>
                Math.floor(Math.random() * 36).toString(36)
            ).join('');
            const extraPadding = "ACCESS_VERIFY_TOKEN_2026_SEC_GATE_CONTROL_MODULE_V23080280_NGO_QUY_THIN_DATA_BLOCK_0123456789ABCDEF";
            return `https://ngoquythin2k-design.github.io/PX/?uid=V23080280&name=NGO_QUY_THIN&ts=${encodeURIComponent(ts)}&token=${randomToken}&sig=${extraPadding}${extraPadding}`;
        }

        // Vẽ mã QR dày đặc
        function renderQR(ts) {
            const qrContainer = document.getElementById("qrcode");
            qrContainer.innerHTML = "";
            const densePayload = generateDenseData(ts);

            new QRCode(qrContainer, {
                text: densePayload,
                width: 230,
                height: 230,
                colorDark: "#000000",
                colorLight: "#ffffff",
                correctLevel: QRCode.CorrectLevel.H // Mức cao nhất giúp mật độ ô dày đặc
            });
        }

        // Làm mới mã QR và đặt lại thời gian
        function refreshCode() {
            const ts = updateCurrentTimestamp();
            renderQR(ts);
            remainingSeconds = 3600;
        }

        // Chạy đồng hồ đếm ngược mỗi giây
        setInterval(() => {
            if (remainingSeconds > 0) {
                remainingSeconds--;
                const hrs = String(Math.floor(remainingSeconds / 3600)).padStart(2, '0');
                const mins = String(Math.floor((remainingSeconds % 3600) / 60)).padStart(2, '0');
                const secs = String(remainingSeconds % 60).padStart(2, '0');
                document.getElementById("countdown").textContent = `${hrs}:${mins}:${secs}`;
            }
        }, 1000);

        // Khởi chạy lần đầu khi tải trang
        refreshCode();
    </script>
</body>
</html>
