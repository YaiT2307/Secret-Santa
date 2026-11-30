# Secret-Santa
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Agnew Secret Santa 2026</title>

<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;500;600;700&family=Montserrat:wght@300;400;500&display=swap" rel="stylesheet">

<style>

:root{
    --gold:#d4af37;
    --gold-light:#f5d76e;
    --gold-dark:#8c6a03;
    --cream:#f8f5ed;
    --black:#070707;
}

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    overflow:hidden;
    height:100vh;
    background:
        radial-gradient(circle at top,#222 0%,#111 20%,#050505 100%);
    font-family:'Montserrat',sans-serif;
    display:flex;
    justify-content:center;
    align-items:center;
    color:white;
}

.gold-border{
    position:fixed;
    inset:18px;
    border:1px solid rgba(212,175,55,.45);
    pointer-events:none;
}

.gold-border:before{
    content:'';
    position:absolute;
    inset:8px;
    border:1px solid rgba(212,175,55,.15);
}

.container{
    text-align:center;
    width:900px;
    max-width:95%;
    position:relative;
}

.heading{
    opacity:0;
    animation:fadeIn 2s forwards;
}

.heading h1{
    font-family:'Cormorant Garamond',serif;
    font-size:60px;
    color:var(--gold);
    letter-spacing:3px;
}

.heading p{
    margin-top:10px;
    color:#ddd;
    letter-spacing:4px;
    text-transform:uppercase;
    font-size:12px;
}

.line{
    width:0;
    height:1px;
    background:var(--gold);
    margin:20px auto 40px;
    animation:drawLine 2s forwards;
    animation-delay:1s;
}

.envelope-wrapper{
    margin-top:20px;
    position:relative;
}

.envelope{
    position:relative;
    width:430px;
    height:280px;
    margin:0 auto;
    cursor:pointer;
    animation:float 5s ease-in-out infinite;
}

.back{
    position:absolute;
    width:100%;
    height:100%;
    background:linear-gradient(
        145deg,
        #f8f5ed,
        #ece6da
    );
    border-radius:10px;
    box-shadow:
        0 20px 60px rgba(0,0,0,.45);
}

.confidential{
    position:absolute;
    top:55%;
    left:50%;
    transform:translate(-50%,-50%);
    color:#444;
    letter-spacing:6px;
    font-size:14px;
}

.wax{
    position:absolute;
    left:50%;
    top:56%;
    transform:translate(-50%,-50%);
    width:78px;
    height:78px;
    background:
        radial-gradient(circle at 35% 35%,
        #f16f6f,#7d1010);
    border-radius:50%;
    border:2px solid #4f0707;
    display:flex;
    align-items:center;
    justify-content:center;
    font-size:28px;
    z-index:10;
    transition:.8s;
}

.front{
    position:absolute;
    bottom:0;
    width:100%;
    height:100%;
    overflow:hidden;
}

.flap{
    position:absolute;
    top:0;
    width:0;
    height:0;
    border-left:215px solid transparent;
    border-right:215px solid transparent;
    border-top:145px solid #f4eee3;
    transform-origin:top;
    transition:1.6s ease;
    z-index:12;
}

.letter{
    position:absolute;
    width:88%;
    left:6%;
    top:55px;
    height:220px;
    background:white;
    border-radius:6px;
    color:#222;
    padding:30px;
    z-index:4;
    transform:translateY(110px);
    transition:2s ease;
    box-shadow:0 15px 35px rgba(0,0,0,.25);
}

.reveal-title{
    font-family:'Cormorant Garamond',serif;
    letter-spacing:5px;
    color:#888;
    font-size:13px;
}

.recipient{
    margin-top:25px;
    font-family:'Cormorant Garamond',serif;
    font-size:54px;
    color:var(--gold-dark);
    font-weight:700;
    opacity:0;
}

.instructions{
    margin-top:20px;
    font-size:14px;
    color:#555;
    line-height:1.8;
}

.open .flap{
    transform:rotateX(180deg);
}

.open .letter{
    transform:translateY(-115px);
}

.open .wax{
    opacity:0;
    transform:translate(-50%,-50%) scale(.2);
}

.open .recipient{
    opacity:1;
    animation:goldShimmer 2s ease forwards;
    animation-delay:1.2s;
}

.footer-note{
    margin-top:40px;
    color:#b8b8b8;
    font-size:12px;
    opacity:0;
    animation:fadeIn 2s forwards;
    animation-delay:4s;
}

.snow{
    position:absolute;
    top:-10px;
    width:4px;
    height:4px;
    border-radius:50%;
    background:white;
    opacity:.8;
    animation:snow linear infinite;
}

@keyframes snow{
    from{
        transform:translateY(-10vh);
    }
    to{
        transform:translateY(110vh);
    }
}

@keyframes fadeIn{
    to{
        opacity:1;
    }
}

@keyframes drawLine{
    to{
        width:320px;
    }
}

@keyframes float{
    0%,100%{
        transform:translateY(0);
    }
    50%{
        transform:translateY(-12px);
    }
}

@keyframes goldShimmer{

    0%{
        opacity:0;
        text-shadow:none;
    }

    50%{
        text-shadow:
        0 0 12px rgba(212,175,55,.9),
        0 0 28px rgba(212,175,55,.7);
    }

    100%{
        opacity:1;
        text-shadow:
        0 0 8px rgba(212,175,55,.5);
    }
}

.click-text{
    margin-top:25px;
    color:#d4af37;
    font-size:12px;
    letter-spacing:3px;
    text-transform:uppercase;
}

</style>
</head>

<body>

<div class="gold-border"></div>

<div class="container">

    <div class="heading">
        <h1>AGNEW SECRET SANTA 2026</h1>
        <div class="line"></div>
        <p>A Confidential Assignment Awaits</p>
    </div>

    <div class="envelope-wrapper">

        <div class="envelope" id="envelope">

            <div class="back"></div>

            <div class="letter">

                <div class="reveal-title">
                    YOUR GIFT RECIPIENT
                </div>

                <!-- CHANGE THIS NAME -->
                <div class="recipient">
                    BRAYDEN CLARKE
                </div>

                <div class="instructions">
                    Please maintain absolute secrecy.<br><br>

                    Gift Budget: $50<br><br>

                    The less they suspect,<br>
                    the better the surprise.
                </div>

            </div>

            <div class="front">
                <div class="flap"></div>

                <div class="confidential">
                    CONFIDENTIAL
                </div>

                <div class="wax">🎄</div>
            </div>

        </div>

        <div class="click-text">
            Click the envelope to reveal your assignment
        </div>

    </div>

    <div class="footer-note">
        Good luck, Agent Santa.<br><br>
        Santa's Executive Gift Division<br><br>
        This message will self-destruct if disclosed to other Secret Santa participants.*<br><br>
        <small>*Not really. But Santa will be disappointed.</small>
    </div>

</div>

<script>

document.getElementById('envelope')
.addEventListener('click', function(){
    this.classList.toggle('open');
});

for(let i=0;i<90;i++){

    const snow=document.createElement('div');
    snow.className='snow';

    snow.style.left=Math.random()*100+'vw';
    snow.style.animationDuration=(8+Math.random()*8)+'s';
    snow.style.animationDelay=Math.random()*10+'s';

    document.body.appendChild(snow);
}

</script>

</body>
</html>
