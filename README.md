
<!DOCTYPE html>
<html lang="ur">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Reovex AI Assistant</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;padding:20px;
 font-family:Arial,sans-serif;
 background:#090d16;color:#fff;
}
.container{
 max-width:650px;margin:25px auto;
 background:#151c2b;padding:25px;
 border:1px solid #b58b35;
 border-radius:18px;
 box-shadow:0 0 25px #0008;
}
.logo{font-size:38px;color:#e6bd60;font-weight:bold}
h1{color:#e6bd60;margin-bottom:5px}
.sub{color:#bbb}
.gold{color:#e6bd60}
input{
 width:100%;padding:15px;margin:15px 0;
 border:1px solid #a9853e;border-radius:9px;
 background:#0c1320;color:white;font-size:16px;
}
button{
 padding:13px 20px;border:0;border-radius:9px;
 background:#c69b45;color:#101010;
 font-weight:bold;font-size:15px;cursor:pointer;
}
button:hover{background:#e6bd60}
.answer{
 margin-top:20px;padding:16px;
 background:#0c1320;border-left:3px solid #d2a84d;
 border-radius:8px;text-align:left;line-height:1.8;
 white-space:pre-wrap;
}
.quick{display:flex;gap:8px;flex-wrap:wrap;margin:15px 0}
.quick button{font-size:13px;padding:10px}
a{color:#e6bd60;text-decoration:none}
hr{border-color:#394253;margin:22px 0}
footer{color:#aaa;font-size:13px;line-height:1.8}
</style>
</head>
<body>
<div class="container">

<div class="logo">🦅 REOVEX</div>
<h1>Reovex AI Assistant</h1>
<p class="sub">Your Reovex.io Business Information Guide</p>
<p>خوش آمدید! Reovex کے بارے میں اپنا سوال پوچھیں۔</p>

<div class="quick">
<button onclick="quickAsk('Reovex kya hai?')">Reovex کیا ہے؟</button>
<button onclick="quickAsk('Registration')">Registration</button>
<button onclick="quickAsk('Blockchain')">Blockchain</button>
<button onclick="quickAsk('Withdrawal')">Withdrawal</button>
</div>

<input id="question" type="text"
placeholder="Apna sawal likhein / اپنا سوال لکھیں">

<button onclick="ask()">Ask Question</button>

<div class="answer" id="answer">
السلام علیکم! میں Reovex Assistant ہوں۔
آپ اپنا سوال لکھیں، میں رہنمائی کرنے کی کوشش کروں گا۔
</div>

<hr>

<h3 class="gold">Useful Links</h3>
<p><a href="https://reovex.io" target="_blank">Official Reovex Website</a></p>
<p><a href="https://reovex.io/r/6013" target="_blank">Join Reovex</a></p>

<hr>

<h3 class="gold">Member Support</h3>
<p>Admin Contact: 03376479074</p>
<p>Email: tradeofmind092@gmail.com</p>

<footer>
Reovex AI Assistant | Information & Member Guidance
<br>
Always verify current rules and details through official Reovex sources.
</footer>
</div>

<script>
function quickAsk(q){
 document.getElementById("question").value=q;
 ask();
}

function ask(){
 let q=document.getElementById("question").value.trim().toLowerCase();
 let a="آپ کے سوال کا جواب اس ڈیمو میں موجود نہیں۔ مزید معلومات کے لیے Admin سے رابطہ کریں: 03376479074";

 if(!q){
  alert("Please write your question");
  return;
 }

 if(q.includes("hello")||q.includes("hi")||q.includes("salam")||q.includes("السلام")){
  a="وعلیکم السلام! خوش آمدید۔ آپ Reovex کے بارے میں کیا جاننا چاہتے ہیں؟";
 }
 else if(q.includes("reovex")||q.includes("کیا ہے")||q.includes("what is")){
  a="Reovex.io کے بارے میں معلومات حاصل کرنے کے لیے آفیشل ویب سائٹ دیکھیں: https://reovex.io ۔ کسی بھی پروگرام یا آمدنی کی تفصیل کو آفیشل ذرائع سے ضرور چیک کریں۔";
 }
 else if(q.includes("register")||q.includes("registration")||q.includes("join")){
  a="Reovex میں شمولیت کے لیے یہ لنک کھولیں:\nhttps://reovex.io/r/6013\nرجسٹریشن کی ہدایات آفیشل ویب سائٹ پر دیکھیں۔";
 }
 else if(q.includes("blockchain")||q.includes("بلاک چین")){
  a="Blockchain ایک ڈیجیٹل ریکارڈ سسٹم ہے جس میں معلومات بلاکس کی صورت میں محفوظ ہوتی ہیں۔ BNB Smart Chain ایک blockchain network ہے۔";
 }
 else if(q.includes("withdraw")||q.includes("withdrawal")||q.includes("رقم")){
  a="Withdrawal کی کم از کم حد، طریقہ اور فیس اکاؤنٹ کے موجودہ اصولوں کے مطابق چیک کریں۔ اپنے Reovex Dashboard میں تازہ معلومات دیکھیں۔";
 }
 else if(q.includes("level")||q.includes("لیول")){
  a="Reovex کے Levels، ان کی شرائط اور آمدنی کی تفصیل اپنے آفیشل Dashboard میں چیک کریں۔";
 }
 else if(q.includes("admin")||q.includes("contact")||q.includes("رابطہ")){
  a="Admin Contact: 03376479074\nEmail: tradeofmind092@gmail.com";
 }
 else if(q.includes("wallet")||q.includes("والٹ")){
  a="اپنے اکاؤنٹ میں Wallet کی تفصیل اور موجودہ ٹرانزیکشن اسٹیٹس چیک کریں۔ ضرورت ہو تو Admin سے رابطہ کریں۔";
 }

 document.getElementById("answer").innerText=a;
}
</script>
</body>
</html>
# reovex-ai-assistant