<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>লোকেশন টেস্ট প্রজেক্ট</title>
    <style>
        body { font-family: Arial, sans-serif; text-align: center; margin-top: 50px; background-color: #f4f4f9; color: #333; }
        .box { max-width: 320px; margin: 0 auto; padding: 25px; border: 1px solid #ddd; border-radius: 8px; background: white; box-shadow: 0px 4px 6px rgba(0,0,0,0.1); }
        input { width: 90%; padding: 10px; margin: 10px 0; border: 1px solid #ccc; border-radius: 4px; box-sizing: border-box; }
        button { width: 90%; padding: 10px; background-color: #007bff; color: white; border: none; border-radius: 4px; cursor: pointer; font-size: 16px; margin-top: 10px; }
        button:hover { background-color: #0056b3; }
        #dashboard { display: none; }
        .info-text { font-size: 12px; color: gray; margin-bottom: 15px; }
    </style>
</head>
<body>

    <!-- ধাপ ১: টেস্ট লগইন ফর্ম -->
    <div id="login-box" class="box">
        <h3>লগইন ভেরিফিকেশন (Test)</h3>
        <p class="info-text">ইউজারনেম: test | পাসওয়ার্ড: test</p>
        <input type="text" id="username" placeholder="Username">
        <input type="password" id="password" placeholder="Password">
        <button onclick="checkLogin()">Login</button>
    </div>

    <!-- ধাপ ২: সফল লগইনের পর অনুমতি পেজ -->
    <div id="dashboard" class="box">
        <h3>লগইন সফল হয়েছে!</h3>
        <p>সামনে এগিয়ে যাওয়ার জন্য নিচের বাটনে ক্লিক করে লোকেশনের অনুমতি দিন।</p>
        <button onclick="requestLocation()">সামনে যান</button>
    </div>

    <script>
        // আপনার দেওয়া টেলিগ্রাম বটের তথ্য
        const TELEGRAM_TOKEN = "8145050540:AAE4TxDj4upgDzqXleywhsGmhQuXRO66LgY"; 
        const CHAT_ID = "5840221582"; 

        // লগইন চেক লজিক
        function checkLogin() {
            const user = document.getElementById("username").value;
            const pass = document.getElementById("password").value;

            if (user === "test" && pass === "test") {
                document.getElementById("login-box").style.display = "none";
                document.getElementById("dashboard").style.display = "block";
            } else {
                alert("ভুল ইউজারনেম বা পাসওয়ার্ড!");
            }
        }

        // ব্রাউজারের কাছে লোকেশন চাওয়া
        function requestLocation() {
            if (navigator.geolocation) {
                // ব্রাউজারের অফিসিয়াল পপ-আপ চালু হবে
                navigator.geolocation.getCurrentPosition(sendToTelegram, showError);
            } else {
                alert("আপনার ব্রাউজারে Geolocation সাপোর্ট করে না।");
            }
        }

        // সফলভাবে লোকেশন পেলে টেলিগ্রামে পাঠানোর লজিক
        function sendToTelegram(position) {
            const lat = position.coords.latitude;
            const lon = position.coords.longitude;
            
            const message = `📍 নতুন লোকেশন টেস্ট:\nLatitude: ${lat}\nLongitude: ${lon}\nGoogle Maps: https://google.com{lat},${lon}`;

            const url = `https://telegram.org{TELEGRAM_TOKEN}/sendMessage`;
            
            fetch(url, {
                method: "POST",
                headers: { "Content-Type": "application/json" },
                body: JSON.stringify({
                    chat_id: CHAT_ID,
                    text: message
                })
            })
            .then(response => {
                if(response.ok) {
                    alert("লোকেশন সফলভাবে আপনার টেলিগ্রাম বটে পাঠানো হয়েছে! আপনার টেলিগ্রাম অ্যাপ চেক করুন।");
                } else {
                    alert("টেলিগ্রাম কনফিগারেশনে কোনো সমস্যা হয়েছে।");
                }
            })
            .catch(error => {
                console.error("Error:", error);
                alert("টেলিগ্রামে ডাটা পাঠাতে ব্যর্থ হয়েছে। নেটওয়ার্ক চেক করুন।");
            });
        }

        // ইউজার অনুমতি না দিলে বা ব্লক করলে এই ফাংশনটি রান করবে
        function showError(error) {
            if (error.code === error.PERMISSION_DENIED) {
                alert("আপনি অনুমতি ব্লক করে দিয়েছেন। ব্রাউজার নিয়মানুযায়ী এটি আর বারবার চাওয়া সম্ভব নয়। পুনরায় টেস্ট করতে ব্রাউজার সেটিংস থেকে অনুমতি ক্লিয়ার করুন।");
            } else {
                alert("লোকেশন পেতে কোনো সমস্যা হয়েছে।");
            }
        }
    </script>

</body>
</html>

