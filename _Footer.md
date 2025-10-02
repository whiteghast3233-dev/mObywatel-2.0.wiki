<!DOCTYPE html>
<html lang="pl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>mDowód (mockup)</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
<style>
  body {
    margin: 0;
    font-family: 'Inter', sans-serif;
    background: #f5f7fb;
    height: 100vh;
    display: flex;
    flex-direction: column;
  }

  /* HEADER */
  .header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 12px 16px;
    font-size: 16px;
    font-weight: 600;
    background: #fff;
  }
  .back { font-size: 20px; font-weight: bold; }
  .title { flex: 1; text-align: center; }
  .time { font-size: 14px; color: #666; }

  /* CONTENT */
  .content {
    flex: 1;
    overflow-y: auto;
    padding: 16px;
    display: flex;
    flex-direction: column;
    align-items: center;
  }

  .card {
    width: 100%;
    border-radius: 16px;
    background: linear-gradient(135deg, #e7f3ff, #d9eeff);
    box-shadow: 0 4px 20px rgba(0,0,0,0.05);
    padding: 16px;
    position: relative;
    overflow: hidden;
  }

  /* hologram / orzeł */
  .holo {
    position: absolute;
    top: -30px;
    right: -30px;
    width: 200px;
    height: 200px;
    background: conic-gradient(from 0deg, #d1e9ff, #f0faff, #d9e6ff, #d1e9ff);
    border-radius: 50%;
    opacity: 0.25;
    filter: blur(12px);
    animation: spin 6s linear infinite;
  }
  @keyframes spin {
    from { transform: rotate(0deg);}
    to { transform: rotate(360deg);}
  }

  .person {
    display: flex;
    gap: 16px;
    position: relative;
    z-index: 1;
  }
  .photo {
    width: 100px;
    height: 130px;
    background: #eee;
    border-radius: 8px;
    overflow: hidden;
  }
  .photo img {
    width: 100%;
    height: 100%;
    object-fit: cover;
  }

  .details {
    flex: 1;
  }
  .row { margin-bottom: 6px; }
  .label { font-size: 12px; color: #666; }
  .value { font-size: 16px; font-weight: 700; }

  .flag {
    margin-top: 8px;
    width: 60px;
    height: 40px;
    border: 1px solid #ccc;
    overflow: hidden;
    border-radius: 4px;
  }
  .flag svg { width: 100%; height: 100%; }

  /* falująca flaga */
  @keyframes wave {
    0% { transform: translateX(0); }
    50% { transform: translateX(-10px); }
    100% { transform: translateX(0); }
  }
  .flag svg rect {
    animation: wave 3s infinite ease-in-out;
  }

  .status {
    margin-top: 12px;
    padding: 12px;
    border-radius: 12px;
    background: #fff;
    display: flex;
    align-items: center;
    gap: 10px;
    font-weight: 600;
    color: #2b8a3e;
    position: relative;
    z-index: 1;
  }

  /* BUTTONS */
  .buttons {
    margin-top: 16px;
    width: 100%;
    display: flex;
    flex-direction: column;
    gap: 12px;
  }
  .btn {
    background: #fff;
    padding: 16px;
    border-radius: 12px;
    font-size: 16px;
    font-weight: 600;
    display: flex;
    justify-content: space-between;
    align-items: center;
    box-shadow: 0 2px 8px rgba(0,0,0,0.05);
  }
</style>
</head>
<body>

<div class="header">
  <div class="back">←</div>
  <div class="title">mDowód</div>
  <div class="time">14:33</div>
</div>

<div class="content">
  <div class="card">
    <div class="holo"></div>
    <div class="person">
      <div class="photo"><img src="https://i.imgur.com/ZxZzqQp.png" alt="Zdjęcie"></div>
      <div class="details">
        <div class="row"><span class="label">Imię</span><div class="value">MARTA</div></div>
        <div class="row"><span class="label">Nazwisko</span><div class="value">KOWALSKA</div></div>
        <div class="row"><span class="label">Obywatelstwo</span><div class="value">POLSKIE</div></div>
        <div class="row"><span class="label">Data urodzenia</span><div class="value">14.07.1991</div></div>
        <div class="row"><span class="label">Numer PESEL</span><div class="value">91071427765</div></div>
        <div class="flag">
          <svg viewBox="0 0 300 200">
            <rect width="300" height="100" fill="white"/>
            <rect y="100" width="300" height="100" fill="red"/>
          </svg>
        </div>
      </div>
    </div>
    <div class="status">✔ Dokument ważny</div>
  </div>

  <div class="buttons">
    <div class="btn">Potwierdź swoje dane <span>›</span></div>
    <div class="btn">Dane dokumentu <span>›</span></div>
  </div>
</div>

</body>
</html>
