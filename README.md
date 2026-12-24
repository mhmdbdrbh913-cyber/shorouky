# shorouky

from flask import Flask, render_template_string

app = Flask(__name__)

pages = {
    "home": {
        "title": "إلى شروق ❤️",
        "sub": "في ناس مهما بعدت بتفضل في القلب",
        "message": """مش عارف إذا كان الكلام ده هيوصلك بنفس الإحساس
اللي أنا كاتبه بيه، بس حبيت أعمل حاجة تفضل
معبرة عن كلام يمكن مقدرتش أقوله.

حبيت أقولك إنك مش من الناس اللي بتتنسى بسهولة،
وإن مهما عدّى وقت، في حاجات وذكريات
بتفضل عايشة جوانا.

ودي مجرد رسائل من شخص لسه فاكر
ومقدّر كل حاجة كانت بينكم. ❤️""",
        "button": "كملي واقري اللي جوايا",
        "next": "/apology"
    },

    "apology": {
        "title": "كلام كان لازم أقوله",
        "sub": "من غير تبرير ولا إنكار",
        "message": """يمكن حصل بينا كلام كتير،
ويمكن في كلام اتقال وجع.

بس ده مش معناه إن كل اللي كان بينا
يختفي أو يبقى ملوش قيمة.

أنا مقدّر إني ممكن أكون زعلتك في وقت،
ومش بنكر أي حاجة حصلت.

بس حبيت تعرفي إن عمري ما اعتبرت وجودك
في حياتي حاجة عادية،
وإن في حاجات كان نفسي أكون اتصرفت فيها بشكل أحسن.

وفي النهاية، كل واحد فينا يستحق راحة باله. ❤️""",
        "button": "فاكرة الذكريات؟",
        "next": "/memories"
    },

    "memories": {
        "title": "أنا لسه فاكر ❤️",
        "sub": "في تفاصيل مبتتنسيش",
        "message": """لسه فاكر تفاصيل كتير،
يمكن إنتِ نسيتي بعضها ويمكن لأ.

فاكر الضحك والكلام والمواقف الصغيرة
اللي مكنتش محتاجة سبب عشان تبقى حلوة.

فاكر الأيام اللي كان فيها وجودك
كفاية يخلي اليوم مختلف.

مش بقول الكلام ده عشان أرجع الزمن،
لكن عشان الذكريات الحلوة تستاهل تتذكر بحب.

وفي حاجات مهما عدّى عليها وقت،
بتفضل ليها مكانها جوانا.""",
        "button": "في كلام تاني ليكي",
        "next": "/thanks"
    },

    "thanks": {
        "title": "شكراً يا شروق 🌷",
        "sub": "ممتن لكل حاجة كانت بينا",
        "message": """شكراً على كل لحظة حلوة عيشتها معاكي.

شكراً على كل ضحكة،
وكل كلمة، وكل اهتمام،
وكل موقف كان ليه معنى عندي.

حتى الكلام الصعب اللي حصل بينا،
علّمني حاجات كتير.

ومهما اختلفت النهايات،
مش هقلل أبداً من قيمة الأيام اللي كانت حلوة،
ولا من مكانتك في فترة من حياتي.

أنا ممتن إنك كنتِ جزء من حكايتي. ❤️""",
        "button": "آخر رسالة",
        "next": "/final"
    },

    "final": {
        "title": "من غير ندم على الذكريات ❤️",
        "sub": "رسالة أخيرة ليكي",
        "message": """يا شروق...

مش كل الناس اللي بنقابلها بتعدّي من حياتنا
من غير أثر.

في ناس بتسيب جوانا تفاصيل وذكريات
بتفضل مهما اتغيرت الظروف.

وأنا ممتن إن طريقنا اتقابل،
وممتن لكل حاجة حلوة كانت بينا.

مش ناسي، ومش منكر،
ومش ندمان إني عشت لحظات جميلة معاكي.

مش لازم كل الحكايات تكمل
عشان تكون كانت جميلة.

أتمنالك من قلبي كل الخير والفرحة
وراحة البال، وتفضلي دايماً بخير.

You will always be a beautiful memory. ❤️""",
        "button": "",
        "next": "#"
    }
}

HTML = """
<!DOCTYPE html>
<html lang="ar" dir="rtl">

<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">

<title>{{ page.title }}</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;900&display=swap');

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    min-height: 100vh;
    font-family: 'Cairo', sans-serif;
    color: white;
    background:
    radial-gradient(circle at top, #85335e 0%, transparent 45%),
    linear-gradient(135deg, #10091d, #40152f, #7b2450);
    overflow-x: hidden;
}

nav {
    display: flex;
    justify-content: center;
    align-items: center;
    flex-wrap: wrap;
    gap: 10px;
    padding: 22px 10px;
    position: relative;
    z-index: 5;
}

nav a {
    text-decoration: none;
    color: #ffe5f0;
    border: 1px solid #ffffff45;
    background: #ffffff10;
    padding: 9px 15px;
    border-radius: 30px;
    font-size: 13px;
    transition: .4s;
}

nav a:hover, nav a.active {
    background: #ff4e91;
    box-shadow: 0 0 20px #ff4e9180;
    transform: translateY(-3px);
}

.container {
    width: 90%;
    max-width: 760px;
    margin: 55px auto;
    padding: 40px 25px;
    text-align: center;
    border-radius: 30px;
    background: #ffffff12;
    border: 1px solid #ffffff35;
    backdrop-filter: blur(15px);
    box-shadow: 0 15px 60px #0005;
    position: relative;
    z-index: 2;
    animation: appear 1s ease;
}

.heart {
    font-size: 85px;
    display: inline-block;
    animation: beat 1.4s infinite;
}

h1 {
    color: #ffb4d0;
    font-size: clamp(27px, 6vw, 43px);
    margin: 15px 0;
}

h2 {
    color: #ffd7e8;
    font-size: 19px;
    margin-bottom: 25px;
}

.letter {
    white-space: pre-line;
    background: #ffffff12;
    border: 1px solid #ffffff15;
    border-radius: 22px;
    padding: 28px 20px;
    line-height: 2.5;
    font-size: 18px;
    color: #fff0f6;
    margin-bottom: 30px;
}

.next {
    display: inline-block;
    text-decoration: none;
    background: linear-gradient(45deg, #f3377e, #ff8db8);
    color: white;
    padding: 13px 28px;
    border-radius: 35px;
    font-family: inherit;
    font-weight: bold;
    font-size: 16px;
    transition: .4s;
}

.next:hover {
    transform: scale(1.07);
    box-shadow: 0 0 30px #ff4d9180;
}

.footer {
    margin-top: 38px;
    color: #ffb6d3;
    font-size: 14px;
}

.floating {
    position: fixed;
    bottom: -50px;
    pointer-events: none;
    z-index: 1;
    animation: floatUp linear forwards;
}

@keyframes beat {
    50% { transform: scale(1.18); }
}

@keyframes floatUp {
    to {
        transform: translateY(-110vh) rotate(360deg);
        opacity: 0;
    }
}

@keyframes appear {
    from {
        opacity: 0;
        transform: translateY(30px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.last-message {
    color: #ffb6d3;
    font-size: 22px;
    margin-top: 25px;
    font-weight: bold;
}

.progress {
    display: flex;
    justify-content: center;
    gap: 9px;
    margin-bottom: 25px;
}

.dot {
    width: 9px;
    height: 9px;
    border-radius: 50%;
    background: #ffffff35;
}

.dot.active {
    background: #ff77aa;
    box-shadow: 0 0 12px #ff77aa;
}

@media(max-width:600px) {
    .container {
        margin: 30px auto;
        padding: 28px 16px;
    }

    .letter {
        font-size: 16px;
        line-height: 2.3;
        padding: 20px 13px;
    }

    nav {
        gap: 7px;
    }

    nav a {
        padding: 7px 10px;
        font-size: 12px;
    }
}
</style>
</head>

<body>

<nav>
    <a href="/" class="{{ 'active' if current == 'home' else '' }}">البداية ❤️</a>
    <a href="/apology" class="{{ 'active' if current == 'apology' else '' }}">كلامي</a>
    <a href="/memories" class="{{ 'active' if current == 'memories' else '' }}">الذكريات</a>
    <a href="/thanks" class="{{ 'active' if current == 'thanks' else '' }}">الامتنان</a>
    <a href="/final" class="{{ 'active' if current == 'final' else '' }}">الأخيرة</a>
</nav>

<main class="container">

    <div class="progress">
        {% for i in range(5) %}
        <div class="dot {{ 'active' if i == number else '' }}"></div>
        {% endfor %}
    </div>

    <div class="heart">💗</div>

    <h1>{{ page.title }}</h1>
    <h2>{{ page.sub }}</h2>

    <div class="letter">{{ page.message }}</div>

    {% if current != 'final' %}
    <a class="next" href="{{ page.next }}">
        {{ page.button }} →
    </a>
    {% else %}
    <div class="last-message">
        شكراً إنك كنتِ جزء من الحكاية 🌷
    </div>
    {% endif %}

    <div class="footer">
        A little piece of my heart, for Shorouk ❤️
    </div>

</main>

<script>
setInterval(() => {
    const heart = document.createElement("div");

    heart.className = "floating";

    const symbols = ["❤️", "💗", "💕", "💖", "🌸"];

    heart.innerHTML = symbols[
        Math.floor(Math.random() * symbols.length)
    ];

    heart.style.left = Math.random() * 100 + "vw";

    heart.style.fontSize =
        (16 + Math.random() * 25) + "px";

    heart.style.animationDuration =
        (5 + Math.random() * 5) + "s";

    document.body.appendChild(heart);

    setTimeout(() => heart.remove(), 10000);

}, 400);
</script>

</body>
</html>
"""

@app.route("/")
def home():
    return show_page("home")

@app.route("/<name>")
def show_page(name):
    if name not in pages:
        return "الصفحة غير موجودة", 404

    names = list(pages.keys())
    number = names.index(name)

    return render_template_string(
        HTML,
        page=pages[name],
        current=name,
        number=number
    )

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=10000)
