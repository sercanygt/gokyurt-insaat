<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Gökyurt İnşaat | Modern Yapılar</title>

<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700&family=Inter:wght@300;400;500&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
}

body{
font-family:'Inter',sans-serif;
color:#111;
background:#fff;
line-height:1.7;
}

.container{
width:90%;
max-width:1200px;
margin:auto;
}

header{
position:fixed;
width:100%;
top:0;
background:rgba(255,255,255,.95);
backdrop-filter:blur(10px);
z-index:1000;
border-bottom:1px solid #eee;
}

.nav{
display:flex;
justify-content:space-between;
align-items:center;
padding:20px 0;
}

.logo{
font-family:'Montserrat',sans-serif;
font-size:24px;
font-weight:700;
letter-spacing:2px;
}

nav a{
text-decoration:none;
color:#111;
margin-left:30px;
font-weight:500;
}

.hero{
height:100vh;
background:
linear-gradient(rgba(0,0,0,.45),rgba(0,0,0,.45)),
url('https://images.unsplash.com/photo-1600585154340-be6161a56a0c');
background-size:cover;
background-position:center;
display:flex;
align-items:center;
color:white;
}

.hero-content{
max-width:700px;
}

.hero h1{
font-family:'Montserrat',sans-serif;
font-size:60px;
line-height:1.1;
margin-bottom:20px;
}

.hero p{
font-size:20px;
margin-bottom:35px;
}

.btn{
display:inline-block;
padding:14px 30px;
background:#c9a86a;
color:white;
text-decoration:none;
border-radius:50px;
font-weight:600;
margin-right:10px;
}

.btn-outline{
background:transparent;
border:2px solid white;
}

section{
padding:100px 0;
}

.section-title{
font-family:'Montserrat',sans-serif;
font-size:40px;
margin-bottom:20px;
text-align:center;
}

.section-text{
text-align:center;
max-width:800px;
margin:auto;
color:#666;
}

.services{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:25px;
margin-top:60px;
}

.card{
background:#f8f8f8;
padding:35px;
border-radius:20px;
transition:.3s;
}

.card:hover{
transform:translateY(-8px);
}

.card h3{
font-family:'Montserrat',sans-serif;
margin-bottom:10px;
}

.projects{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(350px,1fr));
gap:30px;
margin-top:60px;
}

.project{
overflow:hidden;
border-radius:20px;
}

.project img{
width:100%;
height:300px;
object-fit:cover;
display:block;
}

.project-content{
padding:25px;
background:#fff;
border:1px solid #eee;
}

.why{
background:#f7f7f7;
}

.features{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:20px;
margin-top:50px;
}

.feature{
background:white;
padding:25px;
border-radius:15px;
text-align:center;
font-weight:600;
}

.contact{
text-align:center;
}

.contact-box{
margin-top:40px;
font-size:18px;
}

footer{
background:#111;
color:white;
text-align:center;
padding:40px;
}

.whatsapp{
position:fixed;
bottom:25px;
right:25px;
background:#25D366;
color:white;
padding:16px 22px;
border-radius:50px;
text-decoration:none;
font-weight:bold;
box-shadow:0 10px 20px rgba(0,0,0,.2);
}

@media(max-width:768px){

.hero h1{
font-size:42px;
}

nav{
display:none;
}

}

</style>
</head>
<body>

<header>
<div class="container nav">
<div class="logo">GÖKYURT İNŞAAT</div>

<nav>
<a href="#about">Hakkımızda</a>
<a href="#services">Hizmetler</a>
<a href="#projects">Projeler</a>
<a href="#contact">İletişim</a>
</nav>
</div>
</header>

<section class="hero">
<div class="container hero-content">

<h1>Modern Yapılar.<br>Güçlü Temeller.</h1>

<p>
Bodrum'da kaliteli, estetik ve güvenilir yaşam alanları inşa ediyoruz.
</p>

<a href="#projects" class="btn">Projeleri İncele</a>
<a href="#contact" class="btn btn-outline">İletişime Geç</a>

</div>
</section>

<section id="about">
<div class="container">

<h2 class="section-title">Hakkımızda</h2>

<p class="section-text">
Gökyurt İnşaat olarak Bodrum ve çevresinde villa projeleri,
anahtar teslim yapılar, tadilat ve renovasyon hizmetleri sunuyoruz.
Kalite, güven ve zamanında teslim ilkelerimizle çalışıyoruz.
</p>

</div>
</section>

<section id="services">
<div class="container">

<h2 class="section-title">Hizmetlerimiz</h2>

<div class="services">

<div class="card">
<h3>Villa İnşaatı</h3>
<p>Modern ve özel tasarım yaşam alanları.</p>
</div>

<div class="card">
<h3>Anahtar Teslim</h3>
<p>Tüm süreci profesyonel şekilde yönetiyoruz.</p>
</div>

<div class="card">
<h3>Tadilat</h3>
<p>Eski yapıları modern yaşam alanlarına dönüştürüyoruz.</p>
</div>

<div class="card">
<h3>Mimari Çözümler</h3>
<p>Projelendirme ve uygulama desteği.</p>
</div>

</div>

</div>
</section>

<section id="projects">
<div class="container">

<h2 class="section-title">Projelerimiz</h2>

<div class="projects">

<div class="project">
<img src="https://images.unsplash.com/photo-1613977257363-707ba9348227">
<div class="project-content">
<h3>Modern Villa</h3>
<p>Bodrum merkezli lüks yaşam projesi.</p>
</div>
</div>

<div class="project">
<img src="https://images.unsplash.com/photo-1600607687939-ce8a6c25118c">
<div class="project-content">
<h3>Taş Ev Projesi</h3>
<p>Doğal ve modern mimarinin birleşimi.</p>
</div>
</div>

<div class="project">
<img src="https://images.unsplash.com/photo-1600047509807-ba8f99d2cdde">
<div class="project-content">
<h3>Lüks Konut</h3>
<p>Premium kalite standartlarında üretim.</p>
</div>
</div>

</div>

</div>
</section>

<section class="why">
<div class="container">

<h2 class="section-title">Neden Gökyurt İnşaat?</h2>

<div class="features">

<div class="feature">✓ Güvenilir Hizmet</div>
<div class="feature">✓ Kaliteli Malzeme</div>
<div class="feature">✓ Uzman Kadro</div>
<div class="feature">✓ Modern Mimari</div>
<div class="feature">✓ Şeffaf Süreç</div>
<div class="feature">✓ Zamanında Teslim</div>

</div>

</div>
</section>

<section id="contact" class="contact">

<div class="container">

<h2 class="section-title">İletişim</h2>

<div class="contact-box">

<p><strong>Telefon:</strong> +90 XXX XXX XX XX</p>
<p><strong>E-Posta:</strong> info@gokyurtinsaat.com</p>
<p><strong>Instagram:</strong> @gokyurt_insaat</p>
<p><strong>Adres:</strong> Bodrum / Muğla</p>

</div>

</div>

</section>

<footer>

<h3>GÖKYURT İNŞAAT</h3>

<p>Modern Yapılar • Güçlü Temeller • Kalıcı Değer</p>

<p style="margin-top:10px;">
© 2026 Tüm Hakları Saklıdır.
</p>

</footer>

<a class="whatsapp" href="#">
WhatsApp
</a>

</body>
</html>
