# workmak
My productivity app

<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#f5f7f1">
<title>WorkMate</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;padding:24px 18px;
 background:#f5f7f1;color:#39483f;
 font-family:-apple-system,BlinkMacSystemFont,"Helvetica Neue",sans-serif;
}
header{margin:12px 0 25px}
h1{font-size:29px;margin:0;color:#426b58}
header p{color:#84958a;margin-top:7px}
.card{
 background:white;border-radius:20px;padding:20px;
 margin-bottom:18px;
 box-shadow:0 4px 18px #536b5510;
}
h2{font-size:18px;margin:0 0 16px}
input,textarea{
 width:100%;padding:13px;border:1px solid #e1e9df;
 border-radius:12px;font-size:16px;margin-bottom:10px;
 background:#fbfcfa;color:#39483f;
}
textarea{min-height:90px;resize:vertical}
button{
 border:0;border-radius:12px;padding:12px 17px;
 background:#78a98b;color:white;font-size:15px;
 font-weight:600;cursor:pointer;
}
button:active{opacity:.75}
.task{
 display:flex;align-items:center;gap:10px;
 padding:12px 0;border-bottom:1px solid #edf1eb;
}
.task input{width:20px;height:20px;margin:0}
.task span{flex:1;overflow-wrap:anywhere}
.done{text-decoration:line-through;color:#a3afa5}
.small{background:#edf4ed;color:#547761;padding:8px 12px}
footer{text-align:center;color:#a0aaa1;font-size:12px;padding:15px}
</style>
</head>
<body>
<header>
 <h1>🌿 WorkMate</h1>
 <p>毎日の仕事を、もっと軽やかに。</p>
</header>

<section class="card">
 <h2>☀️ 今日のタスク</h2>
 <input id="taskInput" placeholder="今日やることを入力">
 <button onclick="addTask()">＋ タスクを追加</button>
 <div id="tasks"></div>
</section>

<section class="card">
 <h2>✉️ 定型文メーカー</h2>
 <input id="titleInput" placeholder="タイトル（例：お礼メール）">
 <textarea id="textInput" placeholder="定型文を入力してください"></textarea>
 <button onclick="saveTemplate()">定型文を保存</button>
 <div id="templates"></div>
</section>

<footer>WorkMate · Your work, made easier.</footer>

<script>
let tasks=JSON.parse(localStorage.getItem("wm_tasks")||"[]");
let templates=JSON.parse(localStorage.getItem("wm_templates")||"[]");

function save(){
 localStorage.setItem("wm_tasks",JSON.stringify(tasks));
 localStorage.setItem("wm_templates",JSON.stringify(templates));
}

function addTask(){
 const input=document.getElementById("taskInput");
 if(!input.value.trim())return;
 tasks.push({text:input.value.trim(),done:false});
 input.value="";
 save();render();
}

function toggleTask(i){
 tasks[i].done=!tasks[i].done;
 save();render();
}

function deleteTask(i){
 tasks.splice(i,1);save();render();
}

function saveTemplate(){
 const title=document.getElementById("titleInput").value.trim();
 const text=document.getElementById("textInput").value.trim();
 if(!title||!text)return;
 templates.push({title,text});
 document.getElementById("titleInput").value="";
 document.getElementById("textInput").value="";
 save();render();
}

function deleteTemplate(i){
 templates.splice(i,1);save();render();
}

function render(){
 document.getElementById("tasks").innerHTML=tasks.map((t,i)=>`
 <div class="task">
 <input type="checkbox" ${t.done?"checked":""} onchange="toggleTask(${i})">
 <span class="${t.done?"done":""}">${escapeHTML(t.text)}</span>
 <button class="small" onclick="deleteTask(${i})">削除</button>
 </div>`).join("");

 document.getElementById("templates").innerHTML=templates.map((t,i)=>`
 <div class="card" style="background:#f8faf6;padding:14px;margin-top:12px">
 <strong>${escapeHTML(t.title)}</strong>
 <p style="white-space:pre-wrap">${escapeHTML(t.text)}</p>
 <button class="small" onclick="copyTemplate(${i})">コピー</button>
 <button class="small" onclick="deleteTemplate(${i})">削除</button>
 </div>`).join("");
}

function escapeHTML(s){
 return s.replace(/[&<>"']/g,c=>({
 "&":"&amp;","<":"&lt;",">":"&gt;",
 '"':"&quot;","'":"&#39;"
 })[c]);
}

function copyTemplate(i){
 navigator.clipboard.writeText(templates[i].text)
 .then(()=>alert("コピーしました！"))
 .catch(()=>alert("コピーできませんでした。"));
}

render();
</script>
</body>
</html>
