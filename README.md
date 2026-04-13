<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<title>Tiệm bánh ngọt</title>

<style>
@font-face {
    font-family: 'Object Sans';
    src: url('ObjectSans-Regular.woff2') format('woff2');
}

body {
    margin: 0;
    font-family: 'Object Sans', sans-serif;
}

/* HEADER */
.header {
    background-color: #a4161a;
    color: white;
    display: flex;
    justify-content: space-between;
    padding: 12px 40px;
    align-items: center;
    text-transform: uppercase;
}

.shop-name {
    font-size: 24px;
    font-weight: 700;
}

/* PHONE */
.phone a {
    color: white;
    text-decoration: none;
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 18px;
    padding: 8px 12px;
    border-radius: 6px;
}

/* HOVER GẠCH CHÂN */
.phone a:hover {
    text-decoration: underline;
}

.phone svg {
    width: 20px;
    height: 20px;
    fill: white;
}

/* MENU */
.navbar {
    background-color: #7f1d1d;
}

.navbar ul {
    list-style: none;
    display: flex;
    justify-content: center;
    margin: 0;
    padding: 0;
}

.navbar li {
    position: relative;
}

.navbar a {
    padding: 28px 40px;
    display: block;
    color: white;
    text-decoration: none;
    font-size: 26px;
    text-transform: uppercase;
    transition: 0.3s;
}

.navbar a:hover {
    background-color: #a4161a;
}

/* DROPDOWN */
.dropdown {
    display: none;
    position: absolute;
    background-color: #f8d7da;
    top: 100%;
    left: 0;
    min-width: 220px;
}

.navbar li:hover .dropdown {
    display: block;
}

.dropdown a {
    padding: 15px;
    font-size: 18px;
    color: #7f1d1d;
}

.dropdown a:hover {
    background-color: #dc2626;
    color: white;
}

/* CONTACT */
.contact-section {
    display: none;
    padding: 50px;
    background-color: #fff5f5;
}

.contact-section.active {
    display: flex;
    gap: 40px;
}

.map {
    flex: 1;
}

.contact-info {
    flex: 1;
    font-size: 20px;
}

.contact-info h2 {
    margin-bottom: 20px;
    color: #7f1d1d;
    text-transform: uppercase;
}

.contact-info a {
    display: block;
    margin-bottom: 15px;
    text-decoration: none;
    color: #7f1d1d;
    font-weight: 600;
}

.contact-info a:hover {
    text-decoration: underline;
}
</style>

</head>

<body>

<!-- HEADER -->
<div class="header">
    <div class="shop-name">MIEL CHAT&RENARD PASTRY</div>

    <div class="phone">
        <a href="tel:+84902222980">
            <svg viewBox="0 0 24 24">
                <path d="M6.6 10.8c1.5 3 3.6 5.1 6.6 6.6l2.2-2.2c.3-.3.7-.4 1.1-.3 1.2.4 2.5.6 3.9.6.6 0 1 .4 1 1V21c0 .6-.4-1-1 1C10.1 22 2 13.9 2 3c0-.6.4-1 1-1h3.5c.6 0 1 .4 1 1 0 1.4.2 2.7.6 3.9.1.4 0 .8-.3 1.1l-2.2 2.2z"/>
            </svg>
            0902222980
        </a>
    </div>
</div>

<!-- MENU -->
<div class="navbar">
    <ul>
        <li><a href="#">TRANG CHỦ</a></li>
        <li><a href="#">GIỚI THIỆU</a></li>

        <li>
            <a href="#">MENU</a>
            <div class="dropdown">
                <a href="#">Bánh lạnh</a>
                <a href="#">Bánh sinh nhật</a>
                <a href="#">Bánh nhỏ</a>
            </div>
        </li>

        <li><a href="#">ĐẶT HÀNG</a></li>
        <li><a href="#">KHUYẾN MÃI</a></li>
        <li><a href="#" onclick="showContact()">LIÊN HỆ</a></li>
    </ul>
</div>

<!-- CONTACT -->
<div id="contact" class="contact-section">

    <div class="map">
        <iframe 
            src="https://www.google.com/maps?q=Gia+Thuy,+Long+Bien,+Ha+Noi&output=embed"
            width="100%" height="300" style="border:0;">
        </iframe>
    </div>

    <div class="contact-info">
        <h2>LIÊN HỆ</h2>

        <a href="tel:0902222980">Số điện thoại: 0902222980</a>
        <a href="mailto:12345@gmail.com">Email: 12345@gmail.com</a>
        <a href="https://instagram.com/Chatrenard.patisserie" target="_blank">
            Instagram: Chatrenard.patisserie
        </a>
    </div>

</div>

<script>
function showContact() {
    document.getElementById("contact").classList.toggle("active");
}
</script>

</body>
</html>
