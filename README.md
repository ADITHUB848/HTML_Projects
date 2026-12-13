# HTML_Projects
<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<meta name="viewport" content="width=device-width, initial-scale=1.0">
	<meta name="theme-color" content="#fff6fb">
	<title>The Little Happiness Club</title>
	<link rel="preconnect" href="https://fonts.googleapis.com">
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
	<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@500;600;700&display=swap" rel="stylesheet">
	<style>
		:root{--ink:#493d5c;--muted:#887d97;--pink:#f5aacb;--lav:#b8a8e8;--cream:#fffaf2;--line:#eee5f2;--shadow:0 18px 50px #7f679219}
		*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;color:var(--ink);font-family:'DM Sans',sans-serif;background:radial-gradient(ellipse at 9% 9%,#f8e9f4 0,transparent 30%),radial-gradient(ellipse at 91% 30%,#eeebff 0,transparent 31%),#fffaf8;min-height:100vh;overflow-x:hidden}
		button{font:inherit;color:inherit;cursor:pointer} .wrap{width:min(1120px,calc(100% - 44px));margin:auto;position:relative;z-index:1}
		.topbar{height:82px;display:flex;align-items:center;justify-content:space-between}.brand{display:flex;align-items:center;gap:11px;font-weight:700;letter-spacing:-.3px}.brand-mark{width:39px;height:39px;border-radius:14px;background:#fff;box-shadow:0 5px 16px #b19dcd26;display:grid;place-items:center;font-size:21px}.brand small{display:block;color:var(--muted);font-size:10px;font-weight:500;letter-spacing:1.2px;text-transform:uppercase;margin-top:3px}.nav{display:flex;gap:27px;font-size:13px;font-weight:600}.nav a{color:var(--muted);text-decoration:none;transition:color .2s}.nav a:hover{color:#bd79a7}.top-note{font-size:12px;color:#987f9b;background:#fff9;padding:9px 14px;border:1px solid #fff;border-radius:30px}
		.hero{display:grid;grid-template-columns:1.12fr .88fr;align-items:center;gap:45px;padding:62px 0 64px;min-height:490px}.eyebrow{display:inline-flex;align-items:center;gap:8px;color:#aa719a;font-size:12px;font-weight:700;letter-spacing:1.3px;text-transform:uppercase}.eyebrow:before{content:'';width:22px;height:1px;background:#d6a5ca}.hero h1{font:600 clamp(48px,6.7vw,78px)/1.04 'Playfair Display',serif;letter-spacing:-2.7px;margin:18px 0 19px}.hero h1 em{color:#bd89c4;font-weight:500}.hero p{color:var(--muted);font-size:16px;line-height:1.8;max-width:475px;margin:0 0 27px}.primary{border:0;border-radius:30px;background:var(--ink);color:#fff;padding:14px 21px;font-weight:600;font-size:13px;box-shadow:0 9px 20px #493d5c27;transition:.2s}.primary:hover{transform:translateY(-2px);box-shadow:0 12px 24px #493d5c35}.primary span{margin-left:8px}
		.garden-scene{height:354px;position:relative;border-radius:47% 47% 35% 35% / 43% 43% 28% 28%;background:linear-gradient(145deg,#f6ebf7,#f7eaf1 55%,#f2eaf9);overflow:hidden;box-shadow:inset 0 0 0 1px #fff9,0 22px 60px #9b76a31c}.sun{position:absolute;width:72px;height:72px;right:55px;top:40px;border-radius:50%;background:#fff7d8;box-shadow:0 0 0 12px #fff5d53c}.hill{position:absolute;bottom:-68px;border-radius:50% 50% 0 0;width:120%;height:174px;left:-10%;background:#d6e5cb}.hill.back{background:#e5d9ec;height:131px;bottom:-48px;left:-28%;width:115%}.flower{position:absolute;z-index:2;bottom:67px;display:flex;align-items:center;flex-direction:column;transform-origin:bottom center;animation:sway 4s ease-in-out infinite alternate}.flower .head{font-size:42px;filter:drop-shadow(0 5px 4px #846f9722)}.flower .stem{width:4px;height:86px;background:#80a77b;border-radius:5px;margin-top:-3px}.flower .leaf{position:absolute;background:#91b78a;width:19px;height:10px;bottom:37px;left:2px;border-radius:100% 0 100% 0;transform:rotate(-25deg)}.flower .leaf.right{left:auto;right:2px;bottom:55px;transform:rotate(70deg) scaleX(-1)}.f1{left:18%;animation-delay:-.5s}.f2{left:39%;bottom:52px;transform:scale(1.23);animation-delay:-2s}.f3{left:65%;animation-delay:-1s}.f4{left:81%;bottom:58px;transform:scale(.84);animation-delay:-3s}.butterfly{position:absolute;font-size:25px;z-index:3;animation:float 5s ease-in-out infinite}.b1{left:27%;top:85px}.b2{right:18%;top:150px;animation-delay:-2s}.scene-caption{position:absolute;bottom:16px;left:0;right:0;text-align:center;color:#718d72;font:italic 13px 'Playfair Display',serif;z-index:3}.sparkle{position:absolute;color:#fff;font-size:19px;animation:twinkle 2.5s infinite}.s1{top:26%;left:13%}.s2{top:45%;right:12%;animation-delay:.9s}.s3{top:19%;right:38%;animation-delay:1.4s}
		.section-head{text-align:center;margin:15px auto 28px}.section-head .eyebrow{justify-content:center}.section-head h2{font:600 36px 'Playfair Display',serif;margin:12px 0 8px;letter-spacing:-.7px}.section-head p{color:var(--muted);font-size:14px;margin:0}
		.cards{display:grid;grid-template-columns:repeat(3,1fr);gap:17px}.card{background:#ffffffc9;border:1px solid #fff;border-radius:21px;padding:22px 22px 20px;box-shadow:var(--shadow);min-height:207px;position:relative;overflow:hidden}.card:after{content:'';position:absolute;width:100px;height:100px;border-radius:50%;background:#f7edf7;right:-42px;bottom:-50px;z-index:0}.card>*{position:relative;z-index:1}.card-icon{width:40px;height:40px;border-radius:14px;display:grid;place-items:center;background:#f8eaf3;font-size:20px;margin-bottom:16px}.card:nth-child(2) .card-icon{background:#f0ecfb}.card:nth-child(3) .card-icon{background:#fbf2df}.card h3{font:600 19px 'Playfair Display',serif;margin:0 0 8px}.card p{color:var(--muted);font-size:13px;line-height:1.65;margin:0 0 16px;min-height:40px}.text-button{border:0;background:none;padding:0;color:#a774a3;font-size:12px;font-weight:700}.text-button:hover{color:#704e7e}.little-thought{background:linear-gradient(120deg,#f7edf8,#fff4f5);border:1px solid #fff;border-radius:22px;padding:26px 30px;margin:17px 0 65px;display:flex;align-items:center;justify-content:space-between;gap:18px}.thought-label{font-size:11px;text-transform:uppercase;letter-spacing:1.2px;color:#a27ba1;font-weight:700}.thought-text{font:italic 20px/1.5 'Playfair Display',serif;margin-top:8px}.thought-date{font-size:11px;color:#9b8ba2;white-space:nowrap}
		.garden-section{padding:10px 0 62px}.garden-box{border-radius:26px;background:#eef4e9;border:1px solid #fff;min-height:215px;position:relative;overflow:hidden;padding:28px;display:flex;align-items:center;justify-content:center;text-align:center}.garden-box:before,.garden-box:after{content:'🌿';position:absolute;bottom:-8px;font-size:78px;opacity:.5}.garden-box:before{left:8px;transform:rotate(-30deg)}.garden-box:after{right:8px;transform:rotate(30deg) scaleX(-1)}.garden-copy{position:relative;z-index:1}.garden-copy h3{font:600 23px 'Playfair Display',serif;margin:0 0 7px}.garden-copy p{font-size:13px;color:#76876f;margin:0 0 17px}.plant-btn{border:1px solid #a9bd9e;border-radius:22px;background:#ffffffa8;padding:10px 17px;font-size:12px;font-weight:700}.plant-btn:hover{background:#fff}.planted{position:absolute;bottom:30px;font-size:32px;animation:pop .5s ease-out;z-index:1}.jar-section{padding:0 0 72px}.jar-panel{display:grid;grid-template-columns:.75fr 1.25fr;gap:35px;align-items:center;background:#fffdf9;border:1px solid #fff;border-radius:25px;padding:30px 34px;box-shadow:var(--shadow)}.jar-art{text-align:center;font-size:76px;filter:drop-shadow(0 13px 10px #d4b8ce45);animation:float 4s ease-in-out infinite}.jar-content h3{font:600 26px 'Playfair Display',serif;margin:0 0 7px}.jar-content>p{font-size:13px;color:var(--muted);margin:0 0 17px}.jar-form{display:flex;gap:8px}.jar-form input{flex:1;min-width:0;border:1px solid var(--line);border-radius:12px;padding:12px 14px;font:13px 'DM Sans',sans-serif;outline:none;background:#fff}.jar-form input:focus{border-color:#c39bcb;box-shadow:0 0 0 3px #f4e8f4}.jar-form button{border:0;border-radius:12px;padding:0 17px;background:#e8d9f0;color:#624e70;font-weight:700;font-size:12px}.memory-list{display:flex;flex-wrap:wrap;gap:7px;margin-top:13px}.memory{font-size:11px;background:#fbf0f5;padding:7px 10px;border-radius:12px;color:#836b83}.mood-section{padding:0 0 78px;text-align:center}.mood-row{display:flex;justify-content:center;flex-wrap:wrap;gap:11px;margin-top:24px}.mood{border:1px solid #eee6f0;background:#ffffffbf;border-radius:30px;padding:10px 15px;font-size:12px;transition:.2s}.mood:hover,.mood.active{background:#f3e7f4;border-color:#dbbfdf;transform:translateY(-2px)}.mood-message{font:italic 17px 'Playfair Display',serif;color:#98759b;min-height:26px;margin:21px 0 0}.footer{border-top:1px solid #efe8ef;padding:21px 0 26px;text-align:center;color:#a398a8;font-size:11px}.footer span{color:#d690b8}.toast{position:fixed;left:50%;bottom:25px;transform:translate(-50%,20px);background:#493d5c;color:#fff;padding:12px 18px;border-radius:30px;font-size:12px;opacity:0;pointer-events:none;transition:.25s;z-index:10;box-shadow:0 8px 25px #493d5c30}.toast.show{opacity:1;transform:translate(-50%,0)}
		@keyframes sway{from{rotate:-4deg}to{rotate:4deg}}@keyframes float{0%,100%{transform:translateY(0) rotate(-5deg)}50%{transform:translateY(-10px) rotate(5deg)}}@keyframes twinkle{50%{opacity:.35;transform:scale(.75)}}@keyframes pop{from{transform:scale(.4);opacity:0}to{transform:scale(1);opacity:1}}
		@media(max-width:760px){.wrap{width:min(100% - 32px,560px)}.nav{display:none}.top-note{font-size:10px}.hero{grid-template-columns:1fr;gap:30px;padding:45px 0 55px;text-align:center}.hero p{margin-left:auto;margin-right:auto}.eyebrow{justify-content:center}.garden-scene{height:300px;width:min(100%,430px);margin:auto}.hero h1{font-size:58px}.cards{grid-template-columns:1fr}.card{min-height:0}.card p{min-height:0}.little-thought{margin-bottom:48px;padding:22px;align-items:flex-start}.thought-text{font-size:18px}.jar-panel{grid-template-columns:1fr;gap:8px;text-align:center;padding:24px 18px}.jar-art{font-size:61px}.jar-form{max-width:440px;margin:auto}.memory-list{justify-content:center}.garden-section{padding-bottom:50px}.section-head h2{font-size:31px}}
		@media(prefers-reduced-motion:reduce){*,*:before,*:after{scroll-behavior:auto!important;animation-duration:.01ms!important;animation-iteration-count:1!important;transition-duration:.01ms!important}}
	</style>
</head>
<body>
	<div class="wrap">
		<header class="topbar">
			<a class="brand" href="#home" style="text-decoration:none;color:inherit"><span class="brand-mark">🌷</span><span>The Little Happiness Club<small>a softer little corner</small></span></a>
			<nav class="nav" aria-label="Main navigation"><a href="#garden">Flower garden</a><a href="#jar">Happiness jar</a><a href="#mood">Mood check-in</a></nav>
			<span class="top-note">☁️ &nbsp; A little more light, every day</span>
		</header>

		<main id="home">
			<section class="hero">
				<div>
					<div class="eyebrow">A tiny reminder for today</div>
					<h1>Happiness lives<br>in the <em>little things.</em></h1>
					<p>Take a breath, stay a while, and let this be your little pocket of sunshine. You deserve a moment that feels soft and kind.</p>
					<button class="primary" onclick="document.querySelector('#garden').scrollIntoView({behavior:'smooth'})">Find a little joy <span>✿</span></button>
				</div>
				<div class="garden-scene" aria-label="A peaceful pastel flower garden illustration">
					<div class="sun"></div><span class="sparkle s1">✦</span><span class="sparkle s2">✧</span><span class="sparkle s3">✦</span>
					<span class="butterfly b1">🦋</span><span class="butterfly b2">🦋</span>
					<div class="hill back"></div><div class="hill"></div>
					<div class="flower f1"><span class="head">🌼</span><span class="stem"></span><i class="leaf"></i><i class="leaf right"></i></div>
					<div class="flower f2"><span class="head">🌷</span><span class="stem"></span><i class="leaf"></i><i class="leaf right"></i></div>
					<div class="flower f3"><span class="head">🌸</span><span class="stem"></span><i class="leaf"></i><i class="leaf right"></i></div>
					<div class="flower f4"><span class="head">🌷</span><span class="stem"></span><i class="leaf"></i><i class="leaf right"></i></div>
					<div class="scene-caption">a quiet place to let your heart bloom</div>
				</div>
			</section>

			<section aria-labelledby="small-joys">
				<div class="section-head"><div class="eyebrow">Your daily dose of lovely</div><h2 id="small-joys">A few little things for you</h2><p>Pick one. Pick them all. This little space is yours.</p></div>
				<div class="cards">
					<article class="card"><div class="card-icon">💌</div><h3>A note just for you</h3><p id="compliment">You make the world a little gentler just by being in it.</p><button class="text-button" onclick="newCompliment()">A different note ↗</button></article>
					<article class="card"><div class="card-icon">☀️</div><h3>Today's bright thought</h3><p id="dailyQuote">You don't have to bloom every day. Rest is part of growing, too.</p><button class="text-button" onclick="newThought()">Another little thought ↗</button></article>
					<article class="card"><div class="card-icon">🌈</div><h3>Little joy reminder</h3><p>Somewhere, someone is having a day made better by your existence.</p><button class="text-button" onclick="showToast('And that someone might be you, too. 💗')">Keep this close ↗</button></article>
				</div>
				<div class="little-thought"><div><div class="thought-label">A gentle thought to carry with you</div><div class="thought-text">“You are allowed to take life one tiny, lovely moment at a time.”</div></div><div class="thought-date" id="today"></div></div>
			</section>

			<section class="garden-section" id="garden">
				<div class="section-head"><div class="eyebrow">Grow a little joy</div><h2>Your tiny flower garden</h2><p>Plant a flower whenever you need a small win. Look at you, growing.</p></div>
				<div class="garden-box" id="gardenBox"><div class="garden-copy"><h3>Every little thing you do counts 🌱</h3><p>Your garden is waiting for its first bloom.</p><button class="plant-btn" onclick="plantFlower()">＋ &nbsp; Plant a happy thought</button></div></div>
			</section>

			<section class="jar-section" id="jar">
				<div class="section-head"><div class="eyebrow">Save the sunshine</div><h2>Your happiness jar</h2><p>Keep the small, lovely moments somewhere safe.</p></div>
				<div class="jar-panel"><div class="jar-art" aria-hidden="true">🫙</div><div class="jar-content"><h3>Today, I'm grateful for…</h3><p>Big or tiny, it belongs in your jar. These memories stay on this device.</p><form class="jar-form" id="memoryForm"><input id="memoryInput" maxlength="100" placeholder="A warm cup of tea, a kind message…" aria-label="A happy memory" required><button type="submit">Save a moment</button></form><div class="memory-list" id="memoryList" aria-live="polite"></div></div></div>
			</section>

			<section class="mood-section" id="mood">
				<div class="section-head"><div class="eyebrow">No pressure, just checking in</div><h2>How's your heart today?</h2><p>Every feeling is welcome here. Choose what feels closest.</p></div>
				<div class="mood-row" role="group" aria-label="Choose your mood"><button class="mood" data-mood="sunny">☀️ &nbsp; Sunny</button><button class="mood" data-mood="hopeful">🌱 &nbsp; Hopeful</button><button class="mood" data-mood="quiet">☁️ &nbsp; A little quiet</button><button class="mood" data-mood="wobbly">🌧️ &nbsp; A bit wobbly</button><button class="mood" data-mood="tired">🧸 &nbsp; Tired</button></div>
				<p class="mood-message" id="moodMessage" aria-live="polite">Whatever you're feeling, you don't have to figure it all out right now.</p>
			</section>
		</main>
		<footer class="footer">Made with <span>♥</span> for the little things. Take what you need, leave a little kindness.</footer>
	</div>
	<div class="toast" id="toast" role="status" aria-live="polite"></div>
	<script>
		const compliments=["You make the world a little gentler just by being in it.","Your best is enough, even when it looks different every day.","You have a lovely way of making ordinary things feel special.","It's okay to be a work in progress and still be wonderful.","You deserve the same kindness you so freely give to others.","There is no one quite like you—and that is a very good thing."];
		const thoughts=["You don't have to bloom every day. Rest is part of growing, too.","Small steps still move you somewhere lovely.","The way forward can be one kind thing at a time.","You are allowed to begin again as many times as you need.","A slow day is still a day you showed up for.","There is beauty in the becoming, not just the arriving."];
		const moodNotes={sunny:"Let that sunshine find its way into the little things today. ☀️",hopeful:"Hold on to that little spark. It doesn't have to be big to be real. 🌱",quiet:"Quiet days count, too. You can simply be here. ☁️",wobbly:"It's okay to feel wobbly. Take one soft breath; that's enough for now. 🌧️",tired:"You don't need to earn your rest. Be gentle with yourself, lovely one. 🧸"};
		function chooseDifferent(list,current){const choices=list.filter(item=>item!==current);return choices[Math.floor(Math.random()*choices.length)]}
		function newCompliment(){const el=document.getElementById('compliment');el.textContent=chooseDifferent(compliments,el.textContent)}
		function newThought(){const el=document.getElementById('dailyQuote');el.textContent=chooseDifferent(thoughts,el.textContent)}
		let toastTimer;function showToast(message){const toast=document.getElementById('toast');toast.textContent=message;toast.classList.add('show');clearTimeout(toastTimer);toastTimer=setTimeout(()=>toast.classList.remove('show'),2600)}
		let blooms=0;const flowerEmojis=['🌷','🌼','🌸','🌻','💐','🌺'];function plantFlower(){if(blooms>=14){showToast('Your garden is wonderfully full! 🌸');return}const box=document.getElementById('gardenBox'),copy=box.querySelector('.garden-copy'),flower=document.createElement('span');flower.className='planted';flower.textContent=flowerEmojis[Math.floor(Math.random()*flowerEmojis.length)];flower.style.left=(7+Math.random()*84)+'%';flower.style.bottom=(23+Math.random()*75)+'px';flower.style.fontSize=(25+Math.random()*17)+'px';box.insertBefore(flower,copy);blooms++;box.querySelector('.garden-copy p').textContent=blooms===1?'Your first little bloom! Look what you grew.':`${blooms} little ${blooms===1?'bloom':'blooms'} and counting. You're doing lovely.`;showToast('A little joy is growing. 🌱')}
		const memoryKey='littleHappinessJar';function getMemories(){try{return JSON.parse(localStorage.getItem(memoryKey)||'[]')}catch{return []}}function renderMemories(){const list=document.getElementById('memoryList');list.replaceChildren();getMemories().slice(-8).reverse().forEach(text=>{const chip=document.createElement('span');chip.className='memory';chip.textContent='✨ '+text;list.appendChild(chip)})}
		document.getElementById('memoryForm').addEventListener('submit',event=>{event.preventDefault();const input=document.getElementById('memoryInput'),text=input.value.trim();if(!text)return;const memories=getMemories();memories.push(text);try{localStorage.setItem(memoryKey,JSON.stringify(memories))}catch{}input.value='';renderMemories();showToast('A lovely moment, safely tucked away. 💗')});renderMemories();
		document.querySelectorAll('.mood').forEach(button=>button.addEventListener('click',()=>{document.querySelectorAll('.mood').forEach(item=>item.classList.remove('active'));button.classList.add('active');document.getElementById('moodMessage').textContent=moodNotes[button.dataset.mood]}));
		document.getElementById('today').textContent=new Intl.DateTimeFormat(undefined,{weekday:'long',month:'long',day:'numeric'}).format(new Date());
	</script>
</body>
</html>

