# <!DOCTYPE html>
<html lang="fa">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>اسلام</title>
    <link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@400;700&display=swap" rel="stylesheet">
    <style>
        body {margin:0;font-family:'Vazirmatn',sans-serif;color:#333;}
        .animated-bg {background:linear-gradient(120deg,#ff9a9e,#fad0c4,#a1c4fd,#c2e9fb);background-size:400% 400%;animation:gradientBG 20s ease infinite;min-height:100vh;}
        @keyframes gradientBG{0%{background-position:0% 50%;}50%{background-position:100% 50%;}100%{background-position:0% 50%;}}
        header{text-align:center;padding:60px 20px;background:rgba(255,255,255,0.3);border-bottom:2px solid #fff;animation:fadeInDown 2s ease forwards;}
        header h1{font-size:3.5rem;margin:0;color:#fff;text-shadow:3px 3px 8px #00000050;}
        @keyframes fadeInDown{0%{opacity:0;transform:translateY(-50px);}100%{opacity:1;transform:translateY(0);}}
        main{max-width:900px;margin:50px auto;padding:25px;background:rgba(255,255,255,0.7);border-radius:20px;box-shadow:0 15px 35px rgba(0,0,0,0.25);animation:fadeInUp 2s ease forwards;}
        @keyframes fadeInUp{0%{opacity:0;transform:translateY(50px);}100%{opacity:1;transform:translateY(0);}}
        main h2{text-align:center;color:#333;font-size:2rem;margin-bottom:20px;}
        main p{font-size:1.2rem;line-height:1.9;text-align:justify;}
        .btn{display:inline-block;margin:30px auto 0;padding:15px 30px;background:linear-gradient(45deg,#ff7e5f,#feb47b);color:#fff;font-weight:bold;text-align:center;text-decoration:none;border-radius:12px;transition:all 0.4s ease;box-shadow:0 5px 15px rgba(0,0,0,0.2);}
        .btn:hover{transform:scale(1.1);box-shadow:0 8px 25px rgba(0,0,0,0.3);}
        section{padding:60px 20px;border-radius:20px;margin:40px 0;background:linear-gradient(135deg,#a1c4fd,#c2e9fb);color:#fff;animation:fadeIn 2s ease forwards;}
        @keyframes fadeIn{0%{opacity:0;}100%{opacity:1;}}
        @media(max-width:768px){header h1{font-size:2.5rem;}main h2{font-size:1.7rem;}main p{font-size:1rem;}}
    </style>
</head>
<body>
    <div class="animated-bg">
        <header><h1>اسلام</h1></header>
        <main>
            <h2>داستان کوتاه</h2>
            <p>در شهری کوچک و رنگارنگ، نسیمی آرام و خوشبو از میان باغ‌ها می‌گذشت. مردم با لبخندی گرم به هم نگاه می‌کردند و روزهای خود را با قصه‌ها و مهربانی پر می‌کردند. هر گوشه از شهر داستانی تازه داشت و هر روز پر از شگفتی و لحظه‌های ناب بود. در این مکان، دوستی و همدلی معنای واقعی خود را پیدا کرده بود و زندگی رنگ‌های تازه می‌گرفت.</p>
            <a href="#" class="btn">ادامه داستان</a>
        </main>
        <section>
            <h2>بخش دوم داستان</h2>
            <p>شب هنگام، ستاره‌ها در آسمان می‌درخشیدند و نوری ملایم بر کوچه‌های شهر می‌تابید. صدای خنده و قصه‌های کودکانه از هر خانه به گوش می‌رسید و همه چیز پر از آرامش و زیبایی بود. در این فضای جادویی، هر کس می‌توانست رویای خود را دنبال کند و قلبش را با امید پر کند.</p>
        </section>
    </div>
</body>
</html>
