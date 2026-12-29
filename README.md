<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Polycat Nails | Catálogo de Valores</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,500;0,700;1,400&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #fdf6f5;
      --card: #ffffff;
      --primary: #c97a87;
      --primary-dark: #a65c69;
      --soft: #f7e6e8;
      --text: #3d2c2e;
      --muted: #7a6366;
      --border: #eed7da;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
      background: linear-gradient(180deg, #fceef0 0%, #fdf8f7 100%);
      color: var(--text);
      min-height: 100vh;
      padding: 20px 14px 40px;
      line-height: 1.5;
    }

    .container {
      max-width: 480px;
      margin: 0 auto;
    }

    .header {
      text-align: center;
      padding: 28px 20px 22px;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 24px;
      box-shadow: 0 10px 30px rgba(166, 92, 105, 0.08);
      margin-bottom: 18px;
    }

    .badge {
      display: inline-block;
      font-size: 0.72rem;
      font-weight: 700;
      letter-spacing: 1.6px;
      text-transform: uppercase;
      color: var(--primary-dark);
      background: var(--soft);
      padding: 6px 14px;
      border-radius: 999px;
      margin-bottom: 12px;
    }

    h1 {
      font-family: 'Playfair Display', serif;
      font-size: 2rem;
      font-weight: 700;
      color: var(--text);
      margin-bottom: 6px;
    }

    .subtitle {
      font-family: 'Playfair Display', serif;
      font-style: italic;
      font-size: 1rem;
      color: var(--muted);
      margin-bottom: 14px;
    }

    .insta-link {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      text-decoration: none;
      background: var(--primary);
      color: #fff;
      font-size: 0.88rem;
      font-weight: 600;
      padding: 9px 18px;
      border-radius: 999px;
      transition: background 0.2s ease, transform 0.2s ease;
    }

    .insta-link:hover {
      background: var(--primary-dark);
      transform: translateY(-1px);
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 22px;
      padding: 22px 20px;
      margin-bottom: 16px;
      box-shadow: 0 8px 24px rgba(166, 92, 105, 0.06);
    }

    .card-title {
      font-family: 'Playfair Display', serif;
      font-size: 1.35rem;
      color: var(--text);
      margin-bottom: 4px;
    }

    .card-kicker {
      font-size: 0.72rem;
      font-weight: 700;
      letter-spacing: 1.4px;
      text-transform: uppercase;
      color: var(--primary-dark);
      margin-bottom: 14px;
    }

    .price-list {
      list-style: none;
    }

    .price-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 12px 0;
      border-bottom: 1px dashed var(--border);
    }

    .price-item:last-child {
      border-bottom: none;
      padding-bottom: 4px;
    }

    .item-name {
      font-size: 0.96rem;
      font-weight: 500;
      color: var(--text);
    }

    .item-value {
      font-size: 0.98rem;
      font-weight: 700;
      color: var(--primary-dark);
      background: var(--soft);
      padding: 4px 10px;
      border-radius: 10px;
      white-space: nowrap;
    }

    .info-box {
      margin-top: 14px;
      background: #fdf6f6;
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 12px 14px;
      font-size: 0.84rem;
      color: var(--muted);
      text-align: center;
    }

    .info-box strong {
      color: var(--text);
      display: block;
      margin-bottom: 2px;
      font-size: 0.8rem;
      letter-spacing: 0.6px;
      text-transform: uppercase;
    }

    .calc-group {
      margin-bottom: 12px;
    }

    label {
      display: block;
      font-size: 0.82rem;
      font-weight: 600;
      color: var(--muted);
      margin-bottom: 6px;
    }

    select {
      width: 100%;
      padding: 11px 12px;
      border-radius: 12px;
      border: 1px solid var(--border);
      background: #fffafa;
      color: var(--text);
      font-family: inherit;
      font-size: 0.92rem;
      outline: none;
    }

    select:focus {
      border-color: var(--primary);
    }

    .calc-result {
      margin-top: 14px;
      padding: 14px;
      border-radius: 14px;
      background: var(--soft);
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .calc-result span {
      font-size: 0.88rem;
      font-weight: 600;
      color: var(--text);
    }

    .calc-total {
      font-size: 1.25rem;
      font-weight: 700;
      color: var(--primary-dark);
    }

    .footer {
      text-align: center;
      padding: 14px 10px 4px;
      color: var(--muted);
      font-size: 0.86rem;
    }

    .footer p {
      margin-bottom: 4px;
    }

    .footer .tagline {
      font-family: 'Playfair Display', serif;
      font-style: italic;
      font-size: 1rem;
      color: var(--primary-dark);
      margin: 6px 0;
    }
  </style>
</head>
<body>
  <main class="container">
    <header class="header">
      <div class="badge">Cuidados &bull; Beleza &bull; Serviços</div>
      <h1>Polycat Nails</h1>
      <p class="subtitle">Um carinho especial em cada detalhe</p>
      <a class="insta-link" href="https://instagram.com/polycat.nails" target="_blank" rel="noopener noreferrer">
        @polycat.nails
      </a>
    </header>

    <section class="card">
      <h2 class="card-title">Tabela de Valores</h2>
      <div class="card-kicker">Procedimentos</div>
      <ul class="price-list">
        <li class="price-item"><span class="item-name">Fibra de vidro</span><span class="item-value">R$ 110,00</span></li>
        <li class="price-item"><span class="item-name">Gel na tips</span><span class="item-value">R$ 90,00</span></li>
        <li class="price-item"><span class="item-name">Molde F1</span><span class="item-value">R$ 85,00</span></li>
        <li class="price-item"><span class="item-name">Manutenção</span><span class="item-value">R$ 75,00</span></li>
        <li class="price-item"><span class="item-name">Postiça</span><span class="item-value">R$ 55,00</span></li>
        <li class="price-item"><span class="item-name">Banho em gel</span><span class="item-value">R$ 50,00</span></li>
        <li class="price-item"><span class="item-name">Remoção</span><span class="item-value">R$ 30,00</span></li>
      </ul>
    </section>

    <section class="card">
      <h2 class="card-title">Taxas de Deslocamento</h2>
      <div class="card-kicker">Atendimento a domicílio &bull; do menor para o maior valor</div>
      <ul class="price-list">
        <li class="price-item"><span class="item-name">Pituaçu</span><span class="item-value">R$ 5,00</span></li>
        <li class="price-item"><span class="item-name">Boca do Rio</span><span class="item-value">R$ 10,00</span></li>
        <li class="price-item"><span class="item-name">Piatã</span><span class="item-value">R$ 15,00</span></li>
        <li class="price-item"><span class="item-name">Itapuã</span><span class="item-value">R$ 15,00</span></li>
        <li class="price-item"><span class="item-name">Demais bairros</span><span class="item-value">R$ 30,00</span></li>
      </ul>
      <div class="info-box">
        <strong>Atendimento com hora marcada</strong>
        O conforto do seu atendimento, na sua casa.<br>
        A taxa de deslocamento é adicionada ao valor do procedimento.
      </div>
    </section>

    <section class="card">
      <h2 class="card-title">Simular Valor</h2>
      <div class="card-kicker">Estimativa rápida</div>
      <div class="calc-group">
        <label for="procedimento">Escolha o procedimento</label>
        <select id="procedimento" onchange="calcularTotal()">
          <option value="90">Gel na tips — R$ 90,00</option>
          <option value="55">Postiça — R$ 55,00</option>
          <option value="110">Fibra de vidro — R$ 110,00</option>
          <option value="85">Molde F1 — R$ 85,00</option>
          <option value="50">Banho em gel — R$ 50,00</option>
          <option value="75">Manutenção — R$ 75,00</option>
          <option value="30">Remoção — R$ 30,00</option>
        </select>
      </div>
      <div class="calc-group">
        <label for="bairro">Escolha o bairro</label>
        <select id="bairro" onchange="calcularTotal()">
          <option value="5">Pituaçu — R$ 5,00</option>
          <option value="10">Boca do Rio — R$ 10,00</option>
          <option value="15">Piatã — R$ 15,00</option>
          <option value="15">Itapuã — R$ 15,00</option>
          <option value="30">Demais bairros — R$ 30,00</option>
        </select>
      </div>
      <div class="calc-result">
        <span>Total estimado:</span>
        <strong class="calc-total" id="total">R$ 95,00</strong>
      </div>
    </section>

    <footer class="footer">
      <p>Obrigada por fazer parte da nossa história!</p>
      <p class="tagline">Sua unha, do seu jeito!</p>
      <p>Instagram: @polycat.nails</p>
    </footer>
  </main>

  <script>
    function calcularTotal() {
      const procedimento = parseFloat(document.getElementById('procedimento').value) || 0;
      const bairro = parseFloat(document.getElementById('bairro').value) || 0;
      const total = procedimento + bairro;
      document.getElementById('total').textContent =
        'R$ ' + total.toFixed(2).replace('.', ',');
    }
    calcularTotal();
  </script>
</body>
</html>