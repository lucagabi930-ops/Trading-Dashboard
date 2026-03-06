<!DOCTYPE html><html lang="en">
<head>
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Mobile-Ready Trading Dashboard</title>
<style>
:root {
  --bg-dark: #0b0f14;
  --bg-light: #f9f9f9;
  --text-dark: #ffffff;
  --text-light: #0b0f14;
  --profit-color: #62ffb4;
  --loss-color: #ff6e6e;
  --day-bg-dark: #16202b;
  --day-bg-light: #ffffff;
}
body{margin:0;font-family:'Segoe UI',Arial,sans-serif;background:var(--bg-dark);color:var(--text-dark);transition:0.3s;text-align:center;}
h1{margin-top:15px;font-size:28px;}
.controls{margin:10px;display:flex;justify-content:center;flex-wrap:wrap;gap:5px;}
button{padding:10px 18px;border-radius:10px;border:none;background:#1a2330;color:white;font-size:16px;cursor:pointer;transition:0.3s;}
button:hover{background:#2a3647;}
select{padding:8px 12px;border-radius:8px;border:none;background:#1a2330;color:white;font-size:16px;}
.header{display:grid;grid-template-columns:repeat(7,1fr);margin:10px;opacity:0.7;}
.calendar{display:grid;grid-template-columns:repeat(7,1fr);gap:8px;padding:10px;}
.day{background:var(--day-bg-dark);border-radius:14px;padding:12px;cursor:pointer;transition:0.2s;min-height:70px;position:relative;}
.day:hover{transform:scale(1.05);}
.profit{color:var(--profit-color);}
.loss{color:var(--loss-color);}
.note-count{position:absolute;bottom:4px;right:6px;font-size:12px;opacity:0.7;}
.stats{margin-top:10px;font-size:16px;line-height:1.5;text-align:left;padding:0 10px;}
canvas{margin-top:20px;border-radius:10px;max-width:100%;}
#exportBtn{background:#3b3b8f;margin-top:10px;}
#themeToggle{background:#3b8f3b;}
.tooltip{position:absolute;background:#1a2330;padding:6px 10px;border-radius:8px;pointer-events:none;font-size:12px;opacity:0.9;display:none;transition:0.2s;}
</style>
</head>
<body>
<h1 id="monthYear"></h1>
<div class="controls">
<button onclick="prevMonth()">◀</button>
<button onclick="nextMonth()">▶</button>
<select id="yearSelect" onchange="changeYear()"></select>
<button id="themeToggle" onclick="toggleTheme()">Toggle Theme</button>
</div>
<div class="header">
<div>S</div><div>M</div><div>T</div><div>W</div><div>T</div><div>F</div><div>S</div>
</div>
<div class="calendar" id="calendar"></div>
<div class="stats" id="stats"></div>
<canvas id="dailyChart" height="150"></canvas>
<canvas id="monthlyChart" height="150"></canvas>
<canvas id="yearlyChart" height="150"></canvas>
<button id="exportBtn" onclick="exportCSV()">Export CSV</button>
<div class="tooltip" id="tooltip"></div>
<script>
let date=new Date(), month=date.getMonth(), year=date.getFullYear();
const yearSelect=document.getElementById("yearSelect"), tooltip=document.getElementById("tooltip"), themeBtn=document.getElementById("themeToggle");
let darkTheme=true;
for(let y=year-5;y<=year+5;y++){let o=document.createElement("option");o.value=y;o.text=y;if(y===year)o.selected=true;yearSelect.appendChild(o);}
let streak=0;function toggleTheme(){darkTheme=!darkTheme; document.body.style.background=darkTheme?'var(--bg-dark)':'var(--bg-light)'; document.body.style.color=darkTheme?'var(--text-dark)':'var(--text-light)'; document.querySelectorAll('.day').forEach(d=>{d.style.background=darkTheme?'var(--day-bg-dark)':'var(--day-bg-light)';});}

function renderCalendar(){ const cal=document.getElementById("calendar"); cal.innerHTML=""; document.getElementById("monthYear").innerText=date.toLocaleString('default',{month:'long'})+" "+year; let firstDay=new Date(year,month,1).getDay(); let daysInMonth=new Date(year,month+1,0).getDate(); for(let i=0;i<firstDay;i++){cal.appendChild(document.createElement("div"));} let monthlyProfit=0,wins=0,losses=0,chartData=[],streakTemp=0; let monthlyTotals=new Array(12).fill(0),yearlyTotal=0; for(let day=1;day<=daysInMonth;day++){ let div=document.createElement("div"); div.className="day"; let key=year+"-"+month+"-"+day; let val=JSON.parse(localStorage.getItem(key))||[]; let total=val.reduce((a,b)=>a+b.amount,0); monthlyProfit+=total; yearlyTotal+=total; monthlyTotals[month]+=total; div.innerHTML=day; if(total>0)div.classList.add("profit"); else if(total<0)div.classList.add("loss"); if(val.length>0){div.innerHTML=day+"<br>$"+total.toFixed(2)+<div class="note-count">${val.length} note(s)</div>;} if(total>0){wins++; streakTemp++;} else if(total<0){losses++; streakTemp=0;} chartData.push(monthlyProfit); div.onclick=function(){ let note=prompt("Enter profit(+)/loss(-) and optional note/tag. Format: number, note, tag\nExample: 200, scalp trade, swing"); if(note!==null){ let parts=note.split(","); let amt=parseFloat(parts[0]); let text=parts[1]?parts[1].trim():""; let tag=parts[2]?parts[2].trim():""; val.push({amount:amt,note:text,tag:tag}); localStorage.setItem(key,JSON.stringify(val)); renderCalendar(); } }; cal.appendChild(div); } streak=streakTemp; let totalDays=wins+losses; let winRate=totalDays?Math.round((wins/totalDays)*100):0; document.getElementById("stats").innerHTML=Monthly Profit: $${monthlyProfit.toFixed(2)}<br>Record: ${wins}W - ${losses}L<br>Win Rate: ${winRate}%<br>Current Streak: ${streak}<br>Yearly Profit: $${yearlyTotal.toFixed(2)}; drawChart(chartData,"dailyChart","#62ffb4"); drawChart(monthlyTotals,"monthlyChart","#ffb362"); drawChartMonthly(monthlyTotals,"yearlyChart","#62d2ff"); }

function drawChart(data,canvasId,color){ let c=document.getElementById(canvasId),ctx=c.getContext("2d"); ctx.clearRect(0,0,c.width,c.height); let max=Math.max(...data,10), min=Math.min(...data,-10), range=max-min; ctx.beginPath(); for(let i=0;i<data.length;i++){ let x=i*(c.width/data.length),y=c.height-((data[i]-min)/range)*c.height; i===0?ctx.moveTo(x,y):ctx.lineTo(x,y); } ctx.strokeStyle=color; ctx.lineWidth=3; ctx.stroke(); }

function drawChartMonthly(data,canvasId,color){ let c=document.getElementById(canvasId),ctx=c.getContext("2d"); ctx.clearRect(0,0,c.width,c.height); let max=Math.max(...data,10); let barWidth=c.width/data.length-5; data.forEach((v,i)=>{let barHeight=(v/max)c.height; ctx.fillStyle=v>=0?'#62ffb4':'#ff6e6e'; ctx.fillRect(i(barWidth+5),c.height-barHeight,barWidth,barHeight);}); }

function nextMonth(){month++; if(month>11){month=0;year++; yearSelect.value=year;} renderCalendar();} function prevMonth(){month--; if(month<0){month=11;year--; yearSelect.value=year;} renderCalendar();} function changeYear(){year=parseInt(yearSelect.value); renderCalendar();}

function exportCSV(){ let csv="Date,Profit/Loss,Note,Tag\n"; for(let y=year-5;y<=year+5;y++){ for(let m=0;m<12;m++){ let days=new Date(y,m+1,0).getDate(); for(let d=1;d<=days;d++){ let key=y+"-"+m+"-"+d; let val=JSON.parse(localStorage.getItem(key))||[]; val.forEach(e=>{csv+=${y}-${m+1}-${d},${e.amount},${e.note},${e.tag}\n;}); } } } let blob=new Blob([csv],{type:'text/csv'}); let url=URL.createObjectURL(blob); let a=document.createElement("a"); a.href=url; a.download="trading_dashboard_mobile.csv"; a.click(); URL.revokeObjectURL(url); }

renderCalendar(); </script>

</body>
</html>