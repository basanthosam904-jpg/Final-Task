<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>صفحة ويب بحثية - بسنت</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f0f4f8;
            color: #1e293b;
            line-height: 1.8;
            margin: 0;
            padding: 20px;
            transition: background-color 0.3s;
        }
        .container {
            max-width: 700px;
            margin: auto;
            background: #ffffff;
            padding: 30px;
            border-radius: 12px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
        }
        h1 {
            color: #0f172a;
            font-size: 28px;
            text-align: center;
            border-bottom: 2px solid #3b82f6;
            padding-bottom: 10px;
        }
        .card {
            background-color: #f8fafc;
            border-right: 4px solid #3b82f6;
            padding: 15px 20px;
            margin: 20px 0;
            border-radius: 8px;
        }
        h2 {
            color: #2563eb;
            font-size: 20px;
            margin-top: 0;
        }
        .buttons {
            text-align: center;
            margin-top: 25px;
        }
        button {
            background-color: #2563eb;
            color: white;
            border: none;
            padding: 12px 20px;
            font-size: 16px;
            border-radius: 8px;
            cursor: pointer;
            margin: 5px;
        }
        button.secondary {
            background-color: #0d9488;
        }
        #welcome-msg {
            text-align: center;
            font-weight: bold;
            color: #16a34a;
            margin-top: 15px;
            font-size: 18px;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>الذكاء الاصطناعي وتأثيره على التعليم الحديث</h1>
        <p style="text-align: center; color: #64748b;">إعداد الطالبة: بسنت</p>

        <div class="card">
            <h2>مقدمة البحث</h2>
            <p>يُعد الذكاء الاصطناعي من أهم التقنيات الحديثة التي أحدثت نقلة نوعية في مجالات البحث العلمي والتعليم، حيث يساعد الطلاب والباحثين على تحليل البيانات والوصول للمعلومات بسرعة ودقة عالية.</p>
        </div>

        <div class="card">
            <h2>أهمية التقنية في تطوير الويب</h2>
            <p>تتكامل لغات الويب الأساسية مثل HTML لبناء الهيكل، وCSS لتنسيق الألوان والبطاقات، وJavaScript لإضافة التفاعل والحيوية للمواقع الإلكترونية.</p>
        </div>

        <div class="buttons">
            <button onclick="showWelcome()">اضغط للترحيب</button>
            <button class="secondary" onclick="changeBg()">تغيير لون الخلفية</button>
        </div>
        <p id="welcome-msg"></p>
    </div>

    <script>
        function showWelcome() {
            alert("أهلاً بك في الصفحة البحثية الخاصة بالطالبة بسنت!");
            document.getElementById("welcome-msg").textContent = "مرحباً بك زائرنا العزيز، نتمنى لك قراءة مفيدة!";
        }
        function changeBg() {
            document.body.style.backgroundColor = document.body.style.backgroundColor === "rgb(224, 242, 254)" ? "#f0f4f8" : "#e0f2fe";
        }
    </script>
</body>
</html>
