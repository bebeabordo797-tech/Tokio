<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Empresa Seguros | Proteção completa</title>

<meta name="description" content="Empresa especializada em seguros auto, residencial e empresarial. Faça sua cotação online.">

<link rel="stylesheet" href="css/style.css">
</head>

<body>

<header class="topo">
    <h1>Empresa Seguros</h1>
    <p>Segurança, confiança e tranquilidade</p>
</header>

<nav class="menu">
    <a href="#inicio">Início</a>
    <a href="#servicos">Serviços</a>
    <a href="#cotacao">Cotação</a>
    <a href="#contato">Contato</a>
</nav>

<section class="banner" id="inicio">
    <h2>Faça sua cotação agora</h2>
    <p>Seguro rápido e sem burocracia</p>
    <button onclick="scrollCotacao()">Cotar Agora</button>
</section>

<section id="servicos">
    <h2>Nossos Seguros</h2>

    <div class="cards">
        <div class="card">
            <h3>Seguro Auto</h3>
            <p>Proteção completa para seu veículo.</p>
        </div>

        <div class="card">
            <h3>Seguro Residencial</h3>
            <p>Segurança para sua casa e família.</p>
        </div>

        <div class="card">
            <h3>Seguro Empresarial</h3>
            <p>Soluções sob medida para empresas.</p>
        </div>
    </div>
</section>

<section id="cotacao">
    <h2>Solicite sua Cotação</h2>

    <form id="formCotacao">
        <input type="text" id="nome" placeholder="Nome completo" required>
        <input type="email" id="email" placeholder="E-mail" required>
        <input type="tel" id="telefone" placeholder="Telefone" required>

        <select id="seguro" required>
            <option value="">Tipo de seguro</option>
            <option>Auto</option>
            <option>Residencial</option>
            <option>Empresarial</option>
        </select>

        <button type="submit">Enviar Cotação</button>
    </form>
</section>

<section id="contato">
    <h2>Contato</h2>
    <p>Email: contato@empresaseguros.com.br</p>
    <p>WhatsApp: (11) 99999-9999</p>
</section>

<footer>
    © 2025 Empresa Seguros – Todos os direitos reservados
</footer>

<script src="js/script.js"></script>
</body>
</html>
