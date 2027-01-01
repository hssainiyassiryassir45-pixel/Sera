<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>حبيبتي — Made of Stars</title>
<link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@500;700&family=Playfair+Display:ital,wght@0,400;0,600;1,400&family=Poppins:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --bg1: #160c24;
    --bg2: #07040c;
    --seal: #d62f78;
    --pink: #ff85b3;
    --paper: #fcfaf7;
    --paper-edge: #ebe4d8;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }

  body {
    background: radial-gradient(circle at 50% 25%, var(--bg1), var(--bg2) 72%);
    color: #fff;
    font-family: 'Poppins', sans-serif;
    min-height: 100vh;
    overflow: hidden;
    display: flex;
    align-items: center;
    justify-content: center;
    position: relative;
  }

  /* Falling Snowflakes */
  #snow {
    position: fixed;
    inset: 0;
    pointer-events: none;
    z-index: 1;
    overflow: hidden;
  }
  .flake {
    position: absolute;
    color: rgba(255, 255, 255, 0.5);
    user-select: none;
    animation: fall linear infinite;
  }
  @keyframes fall {
    0% { transform: translateY(-10vh) rotate(0deg); opacity: 0; }
    15% { opacity: 0.75; }
    85% { opacity: 0.75; }
    100% { transform: translateY(110vh) rotate(360deg); opacity: 0; }
  }

  /* Screens */
  .screen {
    position: fixed;
    inset: 0;
    z-index: 10;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 24px 18px;
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.8s cubic-bezier(.4, 0, .2, 1), transform 0.8s cubic-bezier(.4, 0, .2, 1);
    transform: translateY(14px);
  }
  .screen.active {
    opacity: 1;
    pointer-events: auto;
    transform: translateY(0);
  }

  /* ================= 1. INTRO SCREEN ================= */
  .intro-text {
    font-family: 'Playfair Display', serif;
    font-size: 28px;
    text-align: center;
    line-height: 1.4;
    color: #fff;
    text-shadow: 0 0 24px rgba(255, 133, 179, 0.45);
    animation: pulseGlow 2.4s ease-in-out infinite;
  }
  @keyframes pulseGlow {
    0%, 100% { opacity: 0.85; transform: scale(1); }
    50% { opacity: 1; transform: scale(1.03); }
  }

  /* ================= 2. ENVELOPE SCREEN ================= */
  .env-stage {
    position: relative;
    width: 310px;
    height: 210px;
    perspective: 1200px;
    cursor: pointer;
    margin-bottom: 26px;
  }
  .envelope {
    position: relative;
    width: 100%;
    height: 100%;
    background: #ece6dc;
    border-radius: 6px;
    box-shadow: 0 25px 60px rgba(0, 0, 0, 0.65);
    transform-style: preserve-3d;
  }
  .env-back {
    position: absolute;
    inset: 0;
    background: #dfd7cb;
    border-radius: 6px;
    z-index: 1;
  }

  /* Letter sliding out inside envelope */
  .env-paper-slip {
    position: absolute;
    left: 16px;
    right: 16px;
    bottom: 12px;
    height: 175px;
    background: var(--paper);
    border-radius: 4px;
    z-index: 2;
    box-shadow: 0 4px 16px rgba(0,0,0,0.15);
    transition: transform 0.9s cubic-bezier(.22, 1, .36, 1) 0.45s;
    display: flex;
    align-items: center;
    justify-content: center;
    color: #b48a9c;
    font-family: 'Dancing Script', cursive;
    font-size: 22px;
  }

  .env-front {
    position: absolute;
    inset: 0;
    z-index: 3;
    pointer-events: none;
  }
  .env-front::before {
    content: '';
    position: absolute;
    inset: 0;
    background: linear-gradient(135deg, #f5f0e8, #e9e1d5);
    clip-path: polygon(0 0, 50% 54%, 100% 0, 100% 100%, 0 100%);
    border-radius: 6px;
  }
  .env-front::after {
    content: '';
    position: absolute;
    inset: 0;
    background: linear-gradient(0deg, #e5ddd1, #f2ece3);
    clip-path: polygon(0 100%, 50% 48%, 100% 100%);
    border-radius: 6px;
  }

  .env-flap {
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 118px;
    background: linear-gradient(180deg, #faf6f0, #ebe4d8);
    clip-path: polygon(0 0, 100% 0, 50% 100%);
    transform-origin: top center;
    transition: transform 0.75s cubic-bezier(.4, 0, .2, 1);
    z-index: 4;
    border-radius: 6px 6px 0 0;
    backface-visibility: hidden;
  }

  /* Realistic Wax Seal */
  .wax-seal {
    position: absolute;
    top: 52%;
    left: 50%;
    transform: translate(-50%, -50%);
    width: 60px;
    height: 60px;
    border-radius: 50%;
    background: radial-gradient(circle at 30% 30%, rgba(255,255,255,0.35), transparent 45%), var(--seal);
    box-shadow: 0 6px 18px rgba(0,0,0,0.45), inset 0 0 0 4px rgba(0,0,0,0.14);
    z-index: 5;
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: 'Playfair Display', serif;
    font-size: 26px;
    font-weight: 600;
    color: rgba(255,255,255,0.92);
    transition: transform 0.45s cubic-bezier(.4,0,.2,1), opacity 0.45s ease;
  }

  .env-to-name {
    position: absolute;
    bottom: 22px;
    left: 50%;
    transform: translateX(-50%);
    z-index: 4;
    font-family: 'Dancing Script', cursive;
    font-size: 30px;
    color: #3a2335;
    letter-spacing: 0.5px;
    transition: opacity 0.4s ease;
  }

  /* Opening states */
  .env-stage.opening .wax-seal {
    transform: translate(-50%, -50%) scale(0.4);
    opacity: 0;
  }
  .env-stage.opening .env-to-name { opacity: 0; }
  .env-stage.opening .env-flap {
    transform: rotateX(180deg);
    z-index: 1;
  }
  .env-stage.opening .env-paper-slip {
    transform: translateY(-135px) scale(1.04);
  }

  .env-hint {
    font-family: 'Dancing Script', cursive;
    font-size: 24px;
    color: rgba(255, 255, 255, 0.85);
    transition: opacity 0.3s;
  }

  /* ================= 3. LETTER SCREEN ================= */
  .letter-perspective {
    perspective: 1400px;
    width: 100%;
    max-width: 420px;
    max-height: 76vh;
    display: flex;
    flex-direction: column;
    align-items: center;
  }
  .letter-card {
    width: 100%;
    background: var(--paper);
    color: #2f1f2b;
    border-radius: 10px;
    padding: 26px 22px;
    box-shadow: 0 24px 60px rgba(0, 0, 0, 0.65);
    position: relative;
    overflow-y: auto;
    max-height: 62vh;
    transform-origin: center center;
    transform: rotateX(82deg) scale(0.85);
    opacity: 0;
    transition: transform 0.95s cubic-bezier(.16, 1, .3, 1), opacity 0.65s ease;
  }
  .screen.active .letter-card {
    transform: rotateX(0deg) scale(1);
    opacity: 1;
  }

  .letter-card::before, .letter-card::after {
    content: '❄';
    position: absolute;
    font-size: 56px;
    color: rgba(214, 47, 120, 0.14);
    pointer-events: none;
  }
  .letter-card::before { top: -8px; right: 2px; }
  .letter-card::after { bottom: -10px; left: 2px; }

  .letter-title {
    font-family: 'Dancing Script', cursive;
    font-size: 28px;
    color: #b8336a;
    margin-bottom: 14px;
  }
  .letter-body {
    font-family: 'Dancing Script', cursive;
    font-size: 21px;
    line-height: 1.58;
    white-space: pre-wrap;
  }
  .letter-card.classic .letter-body {
    font-family: 'Playfair Display', serif;
    font-size: 15.5px;
    line-height: 1.72;
  }
  .letter-sign {
    margin-top: 20px;
    text-align: right;
    font-family: 'Dancing Script', cursive;
    font-size: 25px;
    color: #8c2d57;
    font-weight: 700;
  }

  .letter-actions {
    width: 100%;
    margin-top: 16px;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 10px;
  }
  .font-row {
    display: flex;
    gap: 10px;
  }
  .mini-btn {
    padding: 5px 14px;
    border-radius: 20px;
    border: 1px solid rgba(255,255,255,0.2);
    background: rgba(255,255,255,0.08);
    color: #fff;
    font-size: 12px;
    cursor: pointer;
  }
  .mini-btn.active {
    background: var(--pink);
    color: #210915;
    border-color: transparent;
    font-weight: 600;
  }

  .pink-btn {
    width: 100%;
    max-width: 320px;
    padding: 14px 26px;
    border: none;
    border-radius: 30px;
    background: linear-gradient(90deg, #ff7eb3, #ffb3c6);
    color: #240917;
    font-size: 15.5px;
    font-weight: 600;
    cursor: pointer;
    box-shadow: 0 10px 28px rgba(255, 126, 179, 0.42);
    transition: transform 0.2s cubic-bezier(.4,0,.2,1);
  }
  .pink-btn:active { transform: scale(0.95); }

  /* ================= 4. GALAXY SCREEN ================= */
  #screen-galaxy {
    justify-content: space-between;
    padding: 30px 16px 36px;
  }
  .canvas-wrap {
    position: relative;
    width: 100%;
    max-width: 420px;
    flex: 1;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  #galaxyCanvas {
    width: 100%;
    height: 100%;
    max-height: 460px;
  }
  .galaxy-footer {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 8px;
    z-index: 20;
    width: 100%;
  }
  .galaxy-name {
    font-family: 'Dancing Script', cursive;
    font-size: 42px;
    color: #fff;
    text-shadow: 0 0 22px rgba(255, 133, 179, 0.85);
    line-height: 1.1;
  }
  .galaxy-sub {
    font-family: 'Dancing Script', cursive;
    font-size: 20px;
    color: rgba(255,255,255,0.78);
    margin-bottom: 6px;
  }
</style>
</head>
<body>

<div id="snow"></div>

<!-- 1. INTRO -->
<section class="screen active" id="screen-intro">
  <div class="intro-text">Sara, this one is for you ✨</div>
</section>

<!-- 2. ENVELOPE -->
<section class="screen" id="screen-envelope">
  <div class="env-stage" id="envStage" onclick="openEnvelope()">
    <div class="envelope">
      <div class="env-back"></div>
      <div class="env-paper-slip">For my love...</div>
      <div class="env-front"></div>
      <div class="env-flap"></div>
      <div class="wax-seal">S</div>
      <div class="env-to-name">Sara</div>
    </div>
  </div>
  <div class="env-hint" id="envHint">open it, beautiful</div>
</section>

<!-- 3. LETTER -->
<section class="screen" id="screen-letter">
  <div class="letter-perspective">
    <div class="letter-card" id="letterCard">
      <div class="letter-title">My dearest Sara, ❤️</div>
      <div class="letter-body">I have loved you for so long, and I still pray to God that He makes you mine, that He never lets your heart belong to someone who doesn't know your worth, and that He never lets someone undeserving take you away from me. 🤍

We shared a beautiful past, filled with unforgettable moments, but we also went through painful things that left their marks on us. How many times have I said I would never come back, that it was the last time? Yet somehow, something always brought us back to each other: a thread of attachment and a love that everything we went through could never completely extinguish. 🫂❤️

Now, as we welcome a new year, my wish is for us to leave behind everything that weighed on our hearts and start again, with purer hearts and a more mature love. To accept each other through the sweet and the bitter, through days of happiness and days of hardship, without allowing the mistakes of the past to steal the beauty of what lies ahead. ✨💫

I don't want a perfect year. I just want a year in which you remain close to my heart, and in which we become better for each other, no matter what life brings. 🥺

Happy New Year, my love. May you always be the prayer I hope God will answer. 🤲🏻❤️
I love you, Sarah, more than words could ever describe. ♾️❤️</div>
      <div class="letter-sign">— Yassir</div>
    </div>

    <div class="letter-actions">
      <div class="font-row">
        <button class="mini-btn active" id="btnScript" onclick="setFont('script')">Script</button>
        <button class="mini-btn" id="btnClassic" onclick="setFont('classic')">Classic</button>
      </div>
      <button class="pink-btn" onclick="goToGalaxy()">Open my New Year gift 🎁</button>
    </div>
  </div>
</section>

<!-- 4. GALAXY & PORTRAIT -->
<section class="screen" id="screen-galaxy">
  <div class="canvas-wrap">
    <canvas id="galaxyCanvas"></canvas>
  </div>

  <div class="galaxy-footer">
    <div class="galaxy-name">Sara</div>
    <div class="galaxy-sub">Happy New Year, my love</div>
    <button class="pink-btn" id="tapBtn" onclick="toggleMorph()" style="max-width:200px;">Tap!</button>
  </div>
</section>

<script>
  // Embedded original photo directly as Base64
  const SARA_PHOTO_DATA = "data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/2wBDAAgGBgcGBQgHBwcJCQgKDBQNDAsLDBkSEw8UHRofHh0aHBwgJC4nICIsIxwcKDcpLDAxNDQ0Hyc5PTgyPC4zNDL/2wBDAQkJCQwLDBgNDRgyIRwhMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjL/wAARCAFoAUADASIAAhEBAxEB/8QAHwAAAQUBAQEBAQEAAAAAAAAAAAECAwQFBgcICQoL/8QAtRAAAgEDAwIEAwUFBAQAAAF9AQIDAAQRBRIhMUEGE1FhByJxFDKBkaEII0KxwRVS0fAkM2JyggkKFhcYGRolJicoKSo0NTY3ODk6Q0RFRkdISUpTVFVWV1hZWmNkZWZnaGlqc3R1dnd4eXqDhIWGh4iJipKTlJWWl5iZmqKjpKWmp6ipqrKztLW2t7i5usLDxMXGx8jJytLT1NXW19jZ2uHi4+Tl5ufo6erx8vP09fb3+Pn6/8QAHwEAAwEBAQEBAQEBAQAAAAAAAAECAwQFBgcICQoL/8QAtREAAgECBAQDBAcFBAQAAQJ3AAECAxEEBSExBhJBUQdhcRMiMoEIFEKRobHBCSMzUvAVYnLRChYkNOEl8RcYGRomJygpKjU2Nzg5OkNERUZHSElKU1RVVldYWVpjZGVmZ2hpanN0dXZ3eHl6goOEhYaHiImKkpOUlZaXmJmaoqOkpaanqKmqsrO0tba3uLm6wsPExcbHyMnK0tPU1dbX2Nna4uPk5ebn6Onq8vP09fb3+Pn6/9oADAMBAAIRAxEAPwDtNRm8q2bkdOleSeM70yXCwIRtUY4r0zX2YfZ4Vxuc7jnsBXj/AIhmSfVpin3FJArGivfNLmWp/dMpPOKrA5A+hqSJsyFcjBqMA44rvWhIhPQEcVA+c4qRjhgc1E3X2poTLULARgZpzt8w9zUMZ249KdJk4PvSKWxZBKzAjjnit+wzwK5+L95JknpzXQWi4jVvXkVzV9jWBvWGRIR6jIrprNSqLz2rlrJis4z0IrqbXHlqAe1ebPc6kzTi44NW41z9KqQtgVbRh1rMZOBg08DIpgcU9DmqQDscc80h+U56ipNwpjHNOwkRbEWQsnGak3c5qL1pO1K5VifzMDNNa4QDLHFU55jGpI6Cs+5vCsJbPznp7U9xNGx9sU5APT3qCbV4YFJd0AHXLYxXG3esOuQjkKODjua5y91YyMyAkDP3vStoU2zGUrHZ6n4rWDIjYE9QTXIXuuXOonMkny5456VjPM13kb2wDwfWporWRkxjr0FdUYqO5i23sWo2MkuCoPPU1Y+ySyJ8kYQMc7ixFaWjaDu2POQzHoOwrs7bTLZEUADcO5qJVUnoVyO12eX3enTQFXcjnjg5rnJZGW5eNyTg+le13+jQXIcKikt1YivK9f0o2187AZIOD9RWtKqm7MlwaMSMZZuORzircbAYx3qlExV85xnirMOCcZ57VvJGZoxucK/foa67w/fFP3RbtlQf1rjoMZdG9OK19GuViuYy3TII9q5ai0GeoW11mAMG5XBFV9QnvQ4MYaVCM5L4xVOwkG/Zzg5ArWJVgAeaw5VuBi+fdN9+SCP82NADP966kPsigU7Vc6fF58FsZVz8wXqKxf7V1K5GIbCTGf4uKduwzZjtYifnR5P+ujVOsSLykcSmsJU8QzLnZDED/ebkVKmj6pKQZ78KM9EFFrAX/FOorDc3E28fu4CqD/aNeP3EjFznrXdeNbpY5GiB+Yvk/QCuAmbcxJrqw8VuQyMNiVfankbXIzxmoGbawNXJEAQMDmunqCdyq/JqE1Ix5qIjmqsJky8gU5zgDmo1NDmkNFq2f5+OB0ro7Bx5H0NcpDJtNaNrfbFIzWFaDktDSEjr7ab94pJA5rqLWUKnWvN4NWjV1yQADnJNdHZa/CVC+YCfUmuCrSkjohNHaR3AFWkuOoDVyq6xAVGHXj3qVNXjJ4fHviuflZpzI6tLjJ5NWEm965qG/DHrWhDd5HApbD3NvfxkGkLcdaopPuHWpw2cEUXHYkYmmFjg0EnHamMCAaBlK8kYIQTxXO3906lgBg4wK3bw8E1zl8p3sx59KuLIZgXSO46nAFZ5tzI2BWzKmAS1Qw4L4A61uqlkQ6dyKz0/aFG3pW/DYqke4AUyzhC4JrQdgsdZSm5FqCRpWaLEFAA6da0ROu2ueF/DEOZPYVBLrKJna+foakpI6gzAsAGx7iuJ8WQL9pLZ3Bxnkd6uR60G+8wBrK127FyUbdnaOa0p3TInFWOGli2OTjgHFOHyyKemavXcOWcD61QY4iGe1eipXRxtWZcRjv3H8auI3lTKwyOc/hVBWyMjnIzVgH92rdcH8qiSA9CsLgvbpMh5Chvx7iuljIYAg9RmuC0WYmF42yFPQ+lddp03m268528VzWEzSO3FZGp39ppSLJOxCu2BtGa0DxXKeM4mnhto0BJDFjimkm9RXJX8Y2C/6uKV/rgVTl8aP/yxtFHoWfNc/FpkgALgKP8AaYCrAtrSMZkuYF9t+f5VXLEabIvGUoOpSJvJIfGM9OK5CRhk1seI7kXOtXMqElS2Aaw3OPxrspRtFEsYeTV5JA1s394VSOKsLxGR61o0JFduWJpvWlPBwKQiqEx44prnpSg8Ckfmkx9BM0oyD0NOjTeRWrBajbgqGqZTUSoxbMrBPFWEDADkir409Hk4GPYVYGlDaCCazlVgWoMoR3E8XQnFX7XVZVPJz7Gj7ARwc0LY4OQcVlJ05FqMjestXLY42+uK3rO+PrkVyNvHs44JrRgmaNsg1wVILodEWzs4LkHoxrUhlzjHeuRtLk8Enmt6ynywrn2NTcUZFBj4NOtvnANW/KGO1Va5DZg3cYYc8Vh3kA2EkV2FzbAjjGa5rU4WVWxkU0mh7nMyx7yR2pY4UhG4nOKkxhj9aqz+ZMfLQ4B6mqKHSaixk8q3Uu/oKkW1upWU3k5ijYgHZ2zU9qLbToudobGcnvXOat4heV7iCD7j4wc9MVrCDk7IynUsdTe6VpFsIN7NI7gsxeQ5wMdh7mretaNodpb7YiFuCMqqS9B3J9AK82jMl88r3V6YnWMlS+47yOijHSksbKa+aVUlkDgZYZzuFdXsLLVmHtHc3XgltUSdG8yGUFk3cNtHGajaQzR7iO9ZMl7fWz+XMxkHABfngdB9KuxXcflxou5m7sw6k1MqTWo1NvRjJUO9geeODWbLHtLp15rXdSZOetVb23ZCrj7pA5q6crOxEkUoH2xrnjHWrit8m3qCcf4VUKbQ3fJzUyEtEecHitWZnR6FOXjMZ6kZwPY11ekTlJmifOSTjj0rhNIufLuoWOCu7nPvXY28jLLkdUfJ965pqzA6TdmuI8bG48yGWNz5aDDKPfvXaZ+QGuf1iFbkSxtyCMUQ0dwZ56ZyRyc1CTTruI20jqwxtODVBrrnAFdSjfYVx12zmZt/3snIqm3JxVq5cyzyOepJNVSeprWOxLG/xAVPnCiohjNOc80xojb71J2oY5pOcVRI4fdFI3aigihlJl2yjy4OK3o4wB0rJseMZFapkCrXFWd5HTBJIfbIDcNWkqqBisWG7CSMQM1ZF3K4GwVzzi2y00aTwgrnNV2iFRol7KpxxTGW7Q/Mcn3FSk+4yQKVqQNiqpu2U4kTHuKlWQNyOlKSZSZpW1wFxzg1uWN0C6gmuVWTa1atrJ096wnEq56JpsyttGRXSQxJIgHGcdQK4fRZ8KncV3Vi6tCPYY61VLXQmasULqI8hhlh14xXOapCGQgDmuxuox2rCurbLnim1qCZ51dIySsMEYNQBljRmbt3rudR8PDyBcLgD+IntXA6swNz5UKMIQcE460KLuVzdioLeXWrzZyIF4YisPU9PNnqE6IMKPug+ldtpk8FmBGYpM+yGo9cskv2E8CFZAMEMMZrqpzUXY5pps4HZ5ksKxeZuON27gD1rqPDFuE19TnCiFi9FvoM0mGmZEQ9CDkj1OK1rWxgt1lS1E778B5SMN9R2x7VtKqmtDJU2UPEFpbLOzxRbmk4AHQe9UItPT5CgORwQfWurj0ffIPtBdmByGDVcvNJEbhwowVGSB1+tc8qllobRicVPamOZgagvUzYFRnjrXT3dmJYmAwHXp71gSAfNGw4PBFRCd2mXKOhzxzhcdDTtxVGHUg06UYOP7p60nRgexruumcz3J7Fzkj0rvrRmYKxHDRK3515/bErdKFPU13OmzFoY1YnIXb+VYVRHRwS7oFz1xzWXccsx96vq+1GUdMVQkHWoiBwvi+ERPHKvWQ4I9xXK11PjR8XNtGOylq5au6kvdRDJmbqKhx6085pOwFUAiikYjODTjgA1EeapAJgGg/pSikFMQN0GKevLCmcmnpywpMaNS2ICippZc8dqpwybBzTLifPQ8VzOF5G/NoXbRGmcgDgfrWrFf2NkR5vzKfTqK5xbltvlR5yTkY7VuaVoiTgyztvfGcE0SppfEJz7En/AAlAt7l/s8O6JsYD1ND4mkuJ0R7ITknhFByfyrDvLVo76UFejYxTDI0QLh/LkT7vYmj2MH0I9ozZfUrO7m/doY+20nOKljgZgWj5X1HSsKzjV72FnHEhGQe+a6Ga1m05t0MhK9dtY1IKOxvCdxrxumMgitC0fcAKhtbp7zMc0I3jkHtVu1iCMRjpXLPzNUdLos2zauOAa7nT5wYh9K8809wkgHSu10t8pwaxhobNaG+0gcYzVSaIHNSRtmnOueorUzsZ8lybeM7k3qByp71zc4sZLj7R9k2nP3R2rrTFyOKZNpkUvzBQD34ocmyNEzkJrqKZgTGoAzwOD+dVZ4xKhEZYD0JBroLvQkY524Oe1Zr6EyP8kh4qXc0SRkpYoZFdpQuTz8tXUiso1bcJZGJG07sD8hWrD4eDON7kjGetadro0EGMxBj6mmmxNIo2FmJVBEaqp9K1pNOR7fbt+bHGRWjCFiUKIxxUhG7npVWuRc84v7IwXEikYwP0rktbtRC3mx8A9a9a1axSbedvJWvPtXtTh4WGVPTPapjpI1tzROAnGX3AcEVASWUkdVOcVbuYGikZD1ViMVVIHm5PRl5r0Y6o4p7kkJxMrdq7HRpjJMhIPl+ZxketcaOGHtXXaO5aCIA42s3T6ZrOqiDpg33RnqCp+oNQSCkaUFEPRt5JpzcjNZoTPN/F8m/WiufuIBisCtLxBN5+uXT9t20fhWbXpQVopEErLjimkHHStL7CqASSn/gOeaoz4LsRjaPSpTT0KsQM2OKYTSnBPFIetWJhjikFKetIfagQdKmhGearluKsWp3cUpbFR3LGzI61DKrEdKvom4VILUPxisfaWLcboo2GyKQFgCTXZ6LcQ4wTXLnTiHzjg1pWsBiIC5yazqtS6jSNjVtLFw/2q3AYj7yeorMOm/aWAjgZv95cYq7CtyRgOwB4wDWxb2zI0bMxGOCDzmsPauJcadyro3hYTTq9wyjb0C9veutbw1o7RYkeR2Xlm3cVTgGCArdeoH9a27S0PlncOCOhrGVVyNVTUTnpLa0t42WCIDHAOOaz0ixzjrW3dQbJHQjGDWe6be1c7kaJWI4H2TDPTNdnpUo2jkdK4gn5uK6LRrngKe1JOzNVqjtYcZAJ61OwxVSxcSKrnGQelaEg+XOPxFbdLmbepEADUqL2qLoaekg34pIhjnjVhyKqtaKXY4HIx0q4xpu7I4ptCRTEfl8EZx3qTryDUrBWzng1GUKHcvOOwpWLSJI0bI6VZWMYGWqvHLxyenFSebhSAcn3q0KzKlyAJyP9muL8Q2iht4XvmuvnkzL2+71rB1xC9rIeuBmoZtFHkesxbdQLADD9qxZMjHtXS69GBcRNjjdXOzHbI2RnJOa7qL0OOqrMaW4rpdAm3IwzjBHauZzx9K1NEmMd8FxkNxirmtDA7ifCOFzwDUhP7gt6DNMmUNgg54DfpUN5MItKncn7sbH9KySuK55XeN5l7M/95yf1qDb70hYsxPvR2rvWxBv3r5QrEh56vWLKMcAdKu3F0VBB6seB2FUCckis4KxbIiKD1p+M80w1oiWIRTaU9M1GxpktiMas2R5NU+tTWz7JQOxpS2HB6m/bjIFaUUWccVn2rDAzW5ZxbytedVlZnZFXJY7QOBxVyKzHXbz7Vo2lllQxrYtrFCQMZrkdRmygYdvZSEYRCa1bPRJ5W/eNtWt22tQmRgY9BV6GHZ60rtj22KlppcNuBhQxrQEQA6VIqdqD0p3Fa5z+qQhWDdzWHOK6DVWyQK5+59ax6lpaFFuGrU01ijjn2rLz8+PetixUDH50M0gjr9Pm+QCt9cSoMcYFcvY521s2srZ24yBW1N6WInAncYOKhLYPWrssLJGCwHI7VUkTIoaaZCsyRZhjnBqNpMHg4HtVOWVoTycCoftJOckY7YqeYagaKzHGM59M0LKSehHrVBZwwzUyTEjg8+9UmXyFzG1gR3pTIAME/hVbfwM/pQWBqrj5Rko/eE+1Z2orvt5PUritFmBJ5zVG7P7t/oalsrY8p8RJgrk8hulcrMQZGx612HiYATbc9zXFyEFjjOa7aHwnFX+IXGAeeoqzp8rR3MTg4ZTxVY/cB/Cnw/e6mt3sc56NZuZoN/UlQMVm6/IIPD92ST8y4H41Z0CZZdPUjtwRWT4ulK6MqZ+9JjH0rKHxJEM4LuaTFKRSYNdpJLIdzEnvTCaQtzRjbzjNIsVjhcCoyaf25qFmzTRLEZs1G1LTTVENiUoYqwI7UlFAjobFw6KQetdNpp5FcZpUxyUPUV1tg+CDXmYlWZ6NB3R2FqSyLmty1woGK5mznxjmt61m+XrXB1O3l0NmPA571YVvUYrPjlJFWUfNFyHEsMc02SQjk9KarZ4psgGCc0CsYuoPulODxWNcmtO45dj71lXbHnFQh2M8kiTPateylAxWQR3NWYJQppsqOh2lhLuAxzn0rah3KRxj61yOmagI5F/nmt/+1olUHIzWsO4pp9DopbjfCFbqKpNIu4c1k/2o03es+/1uPTwpmY72+6o6mnKXMzNQsb96iy27EHkCsEl42wen1qxpupNfkjYQpHer0liJFyOv86hq6uWny6MoxvnGDVmNsHrVdrd4mIp69Me1StDTcuhzinBiR0H1qBTwBUoPFXclsU9TVK74RvereeuaoX0u1G9AOTQiGzzTxThbp+uK4yV+AQOK6zxRMHaVh6HFcpgbAPYV6FD4bnHWd5AOYCD68CnoCFx3pkZHckfhSx5OR1I5rcxOq8LXH+sgJ681R8ayFWhhHqTVXSbo296uGwARkHvTPGE6vqoUHO1QfzqYL3yGc99aQ01nwcYpu/2rpJJmh8o4f73p6Uznp2pxOWJJ5NRvJjgdaSuUNZqhPJp5puMVaRDY0+lJR/EaMUEiUUUUwJLeUwzq49ea7TT51ZFIPWuGFb+hXWf3THlen0rkxVPmjc6cNOzsd1ayjjnmtu0mwBXL2zggYPNbFtNjjvXkNHrQd0dNDIT0q6jnisS2lDAc81pROPWpKaNBT1qOeYpGwOMHpQkgB7VX1BwAoHem9iEtTMmJP1rNu14NaDZPWq0o3VA5Iy8dqildU6uF/Gp7hGjJKjPtWNPIzPzCfrWsY3M3I0orokgI4P0NaENzIFyWNc9CGZhhdv0rXtRMflzx2yKclYqMjbtL0xgs54qpMs+o3fmCNnc8KAOlamk6R5wDTkkeldbaWMUOAiBcegoUSZVEitoOmNa2a+agEjct7VtmNdvT8qbGADjBqXdgVdklYwbu7lKa0DDIrPkt9p4Fa7SYGDVaTac1DSKjJmd0PNSBhSyoAeKiBxUbGlyRiOtZd+2VfPTFaLcrzWTqbhLVz3K1SEeZeI23mQeprmz1b610Gtyb0b1Z8CucYnoB3r0aHwHHV1lckjA5OehpbcfPn14/SjgRnoM09IiiBtp+vrWtzIltwVvQMdVBxVHWWaS+aRsnIAB/SrszFJ4HXHTnFVtQHnRF1zuXk+4px+K4mZBwGOaQ4pW9xSda6EZj3PbrUZ5pe9C+9ACKgY/McL3NMdsngYHYVI5yrL2U5piimIi70tDD5qSmSFBoooAKkt5mt51kXsajq5p1ib15mJ2xW8Rmlb0A/wATgUp2tqNNp3R1+n3QliR1PBFbkEvTmuB0bUPLnELnCH7o9K7G3lyoOeleNXpOEj1qFVSR0UEuMc1owTfN1rBgl960YpflHNcx0XN1ZgVBzVa6m3yD2qqtzhetRmXcc5qWBI7VEaQuCcZ4paRLZDIgbr2qjJbKWPHetCQgDiq3PeqTaJZBHbDzPuit7SdN80mRhwPaqEEe9wMdeprsNOjijgVMgU07sV9CvbSi3n2dq6C3cFAwrGntY/O3hgMGqt5r6aaBGjBiOoq4u24OHNsdYHprvXDN4ykY9h9DVmHxrbFQsowe5Bp3E6E0dPLJzVGS6UZBfBrLm8Waf5ZJlUcd65C+8XCa7KWivIo6vjgVNmw5bbnfLdI5IJpV68HINcdaanO5DOpAPNdVZyCaNW9RmpsDVizJwua57XrhUtTtbk9q3JSD8uTgdea4/wAUz4iKr1A4qo9iWcFq0p3IvJ3EsKx92XPoD1q5qcpafPZF2jHrVWJeFJFenTVoo457kjj5OTV6EMLcqSWKHI9qoM+9iMcKRitSzBlWXacEim9EQV7tVVYzzwTz7YqkGypzyKvXhG1Oeims2NsZ5qorQRTniG9tp5Hb1HrUHQ1evVG0OpORxVE88963i7kvQTuMU4qRg01eWqx5ZZSaokgx8zD1FMTpV25QLBE469DxVFD8231pgMf71NqaRfkLelQ0yWFFFFAgzXQ+GZEew16xLbZbqxPlcZ3MjBsfiAa56pLe4ltbiOeFiksbblYdjUzjzIa3IwSCCOCORXWaHqPnQhWI3r1rBu5bS9kM6L9mlbl0AyhPcj0+lQ2s32ScSK4OOOO9ZVYe0ia0puEvI9JgmOQa0IpSD1rm9PvBNGr5zmtmCXOOK8ecGmelGd0agl9qUygVUDH1pxJIrKxdyZZCWz2qbzeKo7sDNNkuQi5JwKOViuXGkyOKieRI/mdgB1rLl1e2jBzKMgdAaxbrVGu5MqH2j0q40mwOhl1soSsGQD/FVY6vehsrcOPxrDSVyf8AVtUuLmXAVMD3rRQSN42NxNZuz8rzMQfeo5LtWJLk59Saz4dPvpm2oGP+6tbmm+GGlAe4LHJHy0rI1UUZ63IdsRI0h/2RmtTTdButQk/ebbdTz8x5NdVY6JbW4iBComcNggGrd9ewwgRwBQqjAYDqKqyWonK+iMePwxp8G7cnmnGSznOK1dO0iyjtmAto9rHj5RVC3eS8n8tGOwHLmukiwqBQOBUuXRHPUM+XTo1X5UCqOgAqONjB8oz+FaUzADBrNlcK2e9ZvUzJJpdsfXmuA8SXuZX54711Oq3wggbnBxXm+tXZ3bWb525wK2ow5pGc3oYUztNITjvnipYx5ak5yTUcZEsuB8qDqfWh3LykLyOn0r0raWORjo0aQluMCtrTAY3kbgnGBms22QFhHkDvWtaKP9WpOGJJqKhJl34wH/HFZsJ5z69a2dZCRRouDubJFY0YOeK0hrERNJhoyD+FZh649K0uqHjtWc4wxq4CaBB8xNW7dDK+zgfWqqc8VZiJWTcOtaMkdMu61cDsc1mIfnB7g1qn/lop49KzANspoQmiVhugc+hqpV7paTD6GqNMligZzSUucChiM5oEJSUtBpgJmgUUUAauj3/kSeU5+Unj2rsLe4yoI6GvOuQciuh0fVs4hlbnoD61xYmhf3kdVGr0Z20M24dauKNwrDt58dDWnbz54zXlyjZncnctMmBVG4tvNzk/hV7zAVoCgmknYZzlzpCZ3ouCKgiQJwRXUSxAjIrPubFJRwNreorVVG9GOOhVt1RnBPTNb1nDZllJIPFc5JbXFvggbh7U+K9lj4Kn8qTXY6oSR6BHKiBFQDYvIwP4hUK3uwyrwAWOK5OLVJwOM49KeLm5mPPHuaWpd4o6e41WPYAGBxzWctxJeS7UzgnlsVRhgLP+8O7+VblhanjC8e1S2zOVWNrI1LBFijCp1/nWgsxHSq0FuwXoasLBhs+1I5mxS/PzdTWfcsvzMSPQCr7gAZJwRWNqt15UDHeB7CmkS2c1rd7zs4AHJ5rgbp2u71mYjrgDNamvaiDIyI53s3PtWGi/Nnt3PrXoYeHKrs5qkrseSqgJHhuOTSKViHXLt+lDMEj9z0qFcvJz610IxZpKPLaGXsyY5+tb8UaJZx7R85bGfasXbGHhIIIyOK6F43+zhwMAEAD3rGbJMDxI4Fzbr6RZP4msVWwema0dflWfUZcDhcKPas8cANxyMYHrW8VaIEyt+5Ynj0rPcgt+FTTybYwO5qBhhRiqiiZMdHy3FWVX5xk8HrVeIfnmrXf8KtsB0xCYIGeap3EYU57NU7szAL6mkkIkgI7gZBp3BjAv/Etlfr0FZ9aGf+JSR0y1Z9NGbA0vBWgUq8dqYhtJTmGDTaACiiigAoBKkMDgiiigZvabre0CKc89A1dNa3auAQwx7V53Whp2oy20yoWzGTjB7Vx1sMnrE6aVdrRno8dzle1WIpRkZrnYLohRk8HvWnBOrY5rzJwaZ3KVzW3ZFQtjNJHJkU7q1Z2GNaIMDTPI9s1cjAIqzDbb2AUZJNFxozFtWPAWtCz0Se5Pyggd2NbtlpkYOZRuPpW7DEqKAAAPSmncHJmfp3hy2t0DOPNk9WrXFmiYAQDHoKeh2jFSiU+lUrEO5AYAO1Mk2jtUzue9VZpAAeaTGV7yVI4ScDp3rzrxLrCxQsVPzHpXReItVW3gYBgMD1ryjVr03cpdnGAeF7mt6FPnZnUlyooHfI7Svznkk01pO38PU03c23B70xwduO1emo2ORsfuMhLN+HtUkYHr36VFGD0zViNR+FDEi8hBmjYL8u9R9K7O8Xy7QbcjC5z7YrjIv+PZsHAOD+IroL+/EumAs235ABz1rCSu0Bxl27STyOTzuNRxZOQfu96WRlkc8n2Ap2GAAwTj9BXSIhmIdunSo3xtGKdOBvyDyeoqI8DrVIzZPGeRx2qyeXjIGMjBqvEMsPoasO4CIFHTrSKIWbazDHNNQH7O3qv602ckzbh0/lRGchh61QEmVXTipGWLevSs7oav3A2woB3GapPjdQiJCYz0pRQvFKOtMQ04JINIaU9aSmISilxSUAFO25+tNpwJBzQxoQgjtRzUwcMMGmtHjnORU3KceqNjStQ3oLeVvmH3Se9dFHFMgDR/N7VwisY3Dg4INd5ol+lxagkjPQj0rgxUOXVHXQnzKz3LUF2VO1sg981fjuA3Oagls/PG9etQGOW3PzA49a4bJnUjYik5471tWk6qnQZ71y8E+e/NX4Lkjis3GxaVzrra5U4ORWlHMGXOa4+C6wQefpWhHfso4OBQPlOgNyFJGc0ouxng1zjX/OS2fxqJtUCKQCDQHKdNJdqB96sPWNcitInLMOBxWBqHiVbdGCnL9gDXG6lf3F+++VjjsPStadNyepnOSWwzWtbm1KdjuIj7D1rnwS8nJwM1anAHTPNQIAMk9v516dOKjGyOObbYmOTikxlsHjNSqCcZ6n0pFXLjOB9a0uRYEULyDTt23p0pygMpwR60zaRJjqKTHYvQsBBgkZJyKW5tZLlECbjjjbnjFII91sCMZHIHpWpaSAhcrtyOD71k5WNIwTepgSafPbnJAyelRzxSIAQM8du1dmBFIiowB55yORTH06FiXEO1h97PNCqvqdjy5y1izhShI5BzUTA9q7iFIVufJljjIYZQ44qnqOivPLvs4lCkfMnTB9q0jVM6mWzjHmTuc0mV3Y6kU8cmkxkZFJu5JrU88ic5Jp8AycdqiY/MasQDHzdhzTewkJdnMgAHCjFVnQFRjrU84PBPfmmYG2mhNXK2DTlFP2Eg+op8URdHI/hGTQ2TYqnrRQaKokMUUUu3AyOlACUuKBzS4pDsKBTwcDB6U2nYyKm5ohpxmrmmXrWVx1JRuCKpleKbzjmplFSVmJNxdz1nSZkmhHOa1ZrNZU+7muE8K6p+78p2+ZP1Fd7a3KOvWvDqwdOVj0oS5lcwb3SpEBeBijfpWJ/bNxazmK4iIZT1FehSQeYpwBXN61oLzx+YifvF7DvVUqkdpFyTtoULfxHGOWVvyq3/AMJHbsOrD8K5oRAHBGCOKcIwDW7pwJ55G9Jr6EfIrE+9Z8+p3NwSAdo9BVLpShsUKCWwOTBwWILHmopTkYxTyc801+lXHchlF4y5OeBUAZc8dB7VYncqjKOKpx8g46muuGxzy3Juj8f/AK6ZyN3HXtVuOEmUEjOBkikuo1E8bAAK3J207kEdsN0bUjpskPy5B9exqSAGM4zxnNWZV2gOOmcYPrSvqUW9PVHhdmGCo6HvVkYCjjMZGPoahgA+YqMKy5+lOUMu5c8HpWUtzahZuzLMMi/aFUNhgOjdDWnk7N6DLgcj1HpWBNG7RCWPIdPbrU1jetN8hJSRe3rU69D2qEpU9OhLqdvuCyxcMDmrGn3KXUe4Yyflb2b1/Gg+ei4IDK561lpusr8lchW+8p9KDqUuV3OdAwKa4xFnuTT264FMuCQqHNdqPkSuRxmpwTHbjkZao41EknJ+UcmllO5qpkoHO6JQe1M7U/H7v3ph6UASRn5x71Jnalwx6txgDFRRc5xUs64t8Z5Y1L3DoZlFKwwaStDIKcB8pFN6mpduFpNlRVxsYBNSFeaIUzU/l84IrNyOiFNuJBj1pasNDwOKjKEUc1xypSiMxkVGy4NTUxhTRlKJJY3RtbtHBwM4NeteEpbe7i2vhiD3rx04HNd94Iu2FxEQc5GD+FcWMgmuY3w0vsnslrpltImClTv4etpFwMipdMcGMH2rYjAK1xKMWjZyaZ5D418Fyaah1O1G+H/lqoH3feuGzX0tPbR3NvJBMgaORSrKe4NeEeJfDsug63JakEwud0L+q/8A1q2WiBSuc+Rxmm1p3VosMKg/eNUDFimmO5FjrShcjFbOmeGdQ1RgYIsRn+N+BXYWHwxVgGurpz7RjH60c6QHkl599VHeksLW5mdvs8EkvH8CFq94t/hnocbq8ls0zL08xiR+VdPaaJb2iKkECRqOAFGK1VeyskZOKe584xxPBc7ZkZCeNrAg1DdLtmAPAXoPY19Gaz4XsNYs2huIV34+SQD5kPqDXg/ivQrzw/qLW9ypwfuPjhx61dOpzOxny2MXGGYA5H0rWtYlms5N5AyAQT61jxn5lkH3TwfargmMYZMcY+YA9j3rSSGXbdxCg4PynnP6ip5UDrlSA69vUe1VbKbeWR2UHHOf4hVpSIZgf4ceueKzkXRkozVxsUwaTYw2knI9DUV5bMjLcRDEi9eOGFS3IUXG9OmM1LJ+9hXBxx1/lUp2Pcpu8bE9hdpdWwDg+hx1HvTL+284ZT/WryDjrWfFK9rd9DhuG7Aj1rbcERrIpyRySPShHVD342kef5OacGEyFMc9qJepx3OKfbqYJEZu5wtdp8gQujQDZ+ZqE896mm3JMynseQe9RsF3ZUY9qaegMXOV9qaelPTlDntTG6cUCCPOcetTzH7i+i1HApZxjt1pH5Yn3pdRrYpycOabUkgyxNNxVoye4ijJqwVISmQx7nHNW5F2qAamTOilD3bjbOFn4Hc1pR2W4gMSKish/qgPWugjiG0nGRjmuapJ3PXwmHjKKuZj6bJGMqQ6H86hOn5XO7GexFbpgOxSmQKZL8w24+ftxUczO6WFg0c3NZMhyBwfyNVHTacHpXVyWiNb4VeepFYN7beSM9jWsJ30Z5mKwvJqjMZfyNdX4HbbeEdgwrlmroPCMmy/dc9cHrSxKvTZwUVaoe+6VKDEtdBC4wMGuK0a5/dqM9q6i2mGBzXl02dFRGtkYzWD4m0SLW9PKYUXEZ3RMR0PpWi1yEXJOKoT6mhyseXPtWrkkZpM8durOf7Y8MqMrodrKR3rodB8JCVxPdpkZyqH+tde9lFdXIuJYU8zscc1owCOLHAGKzvfQ1JbHT0iRQFAx0ArYigAA4rOW/jj9/pUn9rxgYVGJqo2Rm1JmqI1HakJUelY7alcPnYgUH15pvnXT9X/AEqnNE8j6msXT2rF8R+HbDxHp7Wt5FuB5Vl4ZT6g1IFuSQd5/KpA10vofrRzMfLY8R8TfD668PxSXFrI1xaDrkfMnufUVxiAlsA4YDg/0r6WvoJb63eCWNNrgqfpXlviT4d3Wn27X1kROsYyyhcMB6+9b06/SQciep5+GYEOjbXTtWvbTC8i3L95eq9xVARCZd4Ybh1GKrHzbO4VxkZrbSWg6lJpXNuN9rFXGSvB+lSxEC4ZRnA5HpiqxO9YpW43fKTUiFtnIyyHg+orOWjO3CVujH3EO+NmUcjkGp9MuAyCF2HTAz1+lPjHynpg/lmqezypyVOMnNCPYWmqOX2/IZH4ReB9aijkLuHbJweKbNIZSAOFXgD+tKmFUY9a7bHx4t0wadmHeoR1pznLZpnegLj4z976U080qYCFjQq5wTTuIkQbIy3fFRk8VK+BHtNQHGKIjZE3J4HFNxin00rVEEttgPVidgUFVIzhx6Zq3OdycCs5bnVTfuMv6YuSvsDxXQQliu3Aye1c9YodkZU4JzW7aueN5Ofauab949zAu0S4/CkbQAOwqMJuG5up6e1OZmZwCflHr3qTeoBGR0qD0VqQgEpjuOlVLy1SezbcBuGavKpGSRw3NMZAqHcc7ulNETgpRaZw8q7WI7Vc0S4+zapGSeGO0029hKzPxjBqmjGORXHVTkV0P3oWPl6kfZ1D2/RrnMY57V0ceobE+90rz7SL3NpG4P3gDWnd6kREIoz878GvF1TOpq6OmN/JfSbI2IjzjPrWtb2yxpmua0NugPaulebbHwaE+5LVglnWMEniqq3TzPhBxVOeRppMZOM1oWKqpFJN3C2hYjikwCRVlIT3pXmSMcGqh1DdIVT5jVk7mpHEM81bjiGKyYrib0FWVvZwMbFqk0Q0zUEajrSkKPSshry6bgBV/CmYuJD80jfTNXzC5GazBDUMkYII65qisDj+NvwNS4nQZEhPsaXMFjxfxj4e/sbX5jEm22uSZEx0B7iubmiWW28twSwPysO1e4eItF/t+zWGXbHIjbkkA5Fee674Ru9Ki87b5sR4Lp2PuK2hM64yUocr3OPtZfmNrKwAI+ViO9WSrKwUnnGeKp3lm4JK8svp2NPhvA6gScMODnt7/Stn7yOdxlSlc1o8GAMBkDg/WorkgIJck7T8wpbJirEHGxh+dSSqFYow+VhjipTPboVVOCZwsp2tgYyfSlxtUU1vmcn3pzfriu4+WI8EmlPBpyocULgtyOlAWGgFjt7U4NlsDpScU4CgBHbJqJqe1MNNAxADQc04HjA703BL96ZNhvSrBbdDx2qA85p8XIYUmXTlbQ1NObaycEntWwM+ZuJwe2KwrN9uD6HNbCs8hU/wmuWotT3MHL3DURlf+H5sc5qVQixnHU9arIEU4JOR0NWY3+Qgjn0rM9aL01F5CA9eelR7g2VHJ/WnbSxHPXtTtvlj5eueT60ylqc7q8OyU5UAEcCsNlxmup1iINErnnng1zcgw5WtKb0PBx1K07naaUSmmW/rtFaUAMt0D6Vn2uPs0KjsorWsU6cV5c9zJM6XSztA+la7THbjvWJZkgVoo248ms0DJANvJq3BMAvWqM7EcU1ZCq4z1pbAW7u7JBCmjTz1Jqm3I9atWh28dKetwsdBbAPjitFIBjpWdY9Aa1kbjHWtoq5lIh8gZpwg5zVgDJp2MCtOUhyIfLAHSkKCleXYKg+0AnqKTsCTHNEDVa4to5YXjkUMrDBB7ipjMD3qFrlQ23vSdilc8T8RaUdJ1mW1KlY3+ZG9R2rmbqJkkyflbGBx1FexeP8ASTe6Ut7AmZ7fnjuK818pLqHzsZzwR6V005aXPVhTWIp+ZlWVyyqVOTg9K2d4uIQOp6A471h3dsbKcSKWKHvVyGYlRMrE56iqkuqOSlKVCfJI5jaBwO3U00jkmpQuFzTdoLY7V2HlDQGK8UxjtXA79albIqI8nk0wuMA5p56UqjFDcUCIWJzRQfvUuM0wFjXLChzsyMfMe/pSr8vI7Uj/ADuT60gtoQjOafH94j1pCOfpSDhs0ydmXbc4Ye9bkDN5AOcgGufgbG1umDWrbzERuoBOea56qPVwNS2hsxSL5WWOOe1SKWYZzVCFSwQOe/QVqxxjaABwO9YnuU25EiAYHGDTsbvlHWkMiQqXkZVUdyaxLrxFEkjraqWIH3mHFXFN7FVK9OiveZa1nItVP+1XLTkebxRd6td3nyyv8voBxVaLJJyc1qoWV2eDicVGrP3Ud3ZsGijI/uit2zGGArndJJNrET/dFdFaH5hXkVNGQmblt0q7C2W+lUIT8oxV2DgZrMofIctzUZY9qV25JqMHJNAiyPu1ZtxlutVUORzV+zT5s0x3NiyYqMVqw5rMt0wRWlEcCtoGMmW1IAzTHfrSBuMVE5xzWjISK9zLhGyccVyqa6odlZuQSKl8Xa4mi6e1y+T/AAqB3NeXpqU8uZFk+8c1Fm9TrpQVtT1B9cjRSd+B9ahtNX+2XOVB2jge9edQ3MkzYlcn2JrptIuFjZewqdTX2cbHc4W4gaN+VYYIrx65iOm61dWmPkZ2wD2I/wDrV6xazq68GvPPHdqYNYFygA3gSflwa2pPWxrgZtTsYlzClzbhePmzg+9c3E72tw8L5HOK6ZWJClcbZBkd+ax9atiR9oAwyn5seldK8zXH0HJc8d0Y83yjFQpzkmpJAZJfpTXwBtAxXStj54hc5z71HjJxTznNA71RId6a3NLjHNJnNA7kYpaMYpBzzQIlRSRzUbKVbFTocAUyTl80r6ltKxEy/L71Fmrarmq8i7W5FO5DXUeh+TGa0rSTAPPUVlIeOlWbWQCXB6VNSN0dGGnyzR0sC4SMk9ealu9Vj06AFvmlb7qVCkiJb+YzYVFzmuZu52up2lY59M1zwjzM9utiHSh7u7JpL64vLovNISD27CoHjbHmr2OGHpTV45qxG/lvuxlXGCD3ro22PKlzT1kUXGDkU+AdT6CnsnUflSRAgODQ3dGCjaR2mlHFpEf9kV0NmeRXO6YcWsQ7bRW/ZHLLXi1NzoRuQn5RV6NgExWfFxirSt6VmA9yaRPpQTzTlHFBVyePnFa1quAKzIBlgK14AAAKaEzShzxV1DgVSgB64q4preBlLck31WvLhoYjJt3KOuKmPQnFRscoQRn61dhRPJPidq0N1b29mjAsT5h/lXCabdFF2E8DpzWz48s/sfia7hySrESID2B7VzFs/lyZNbxgvZ2OiLtLyOgFwyyqy/iK3LK/27dykVzqHdtrfs0DxjjkVzTVjsijs9KvmmAUA49apeN41kjtHPX5gfpRpkhTHHeqvi+6Yz2UfGxg2fr2p0tx0I2rKxyMChJGtSe+6JvT2qQxrPAyt977rA+tPuIPNjBQgOOQfQ0sTCWISbcMflce4rr3PWtzKzONX92m89TUBJOSTzT2O5sjpTGOBxXUj4sYSKKTBLe1OxzTAQ9KZ+FPbpSDoKAGP8qZoQcU9l+WhR0+lAkJyDT+tGM05BhM0ihuMU2dMqGqy0eE6UkSiVGjYc9qV7F8t9Ch3p0Z2yCiVDG2KZnkEVe6M4+7I6KZTJpDAccbvrWGI2xnBx710mn/AL20QHBG3pWXqJxcbMAAdhXPB20Pbr01KEZ3KIFShcoPamgVKo+U+tNswjEiZSBmoW+Vsnoat/WoJV5ppmdSFtTr9OGbWIj+6K3LE459KwtO/wCPaMf7IrbtBwDXkVNyTajc7RVmJu9UUPygVcj4FQBYU5qVAcVEgzU6DBAoGi3bpgitSCs+2Ga04h0yKpITZoQ8VZQ8VWQYAqdM1vFaGMnqSjpUMuQvA5qbPFMcZXmrBM8U+KULrr0M2ODCBn6GvP34ORmvVfidEGvLckZHlkD65ry8RbpShHXiuim/dOxwvBNGpZsXjQk/jXR2QYEEdK5XSn+YwseQciupsLgJhHFctVWlY3pyurnT2K8g1k+KB9oufLU/PGgZfY9a1LCdCQCawdYnV9dnC8sMAe/FOirs6KCvUuZ8U/mIrgAB+GHdWpuPJuGBBCvycetDJsuHj/glG5R6MOtDP50W4rhl4NdJ6SZxzqEUDPOMn2qLnFFFdSPiho5PFKOlFFMBMZ4pp+8BRRQIe65TjrSKMYoooGh20nFSqobAJooqWWPd9pC9sVFjDbhxzRRUotbEd0u4bh3qmBgkGiirjsZT3N3R7rbH5R+8vI9xRrCKZklXkMKKKyekj2KEnLD2ZRXGOlSLRRSEhCe9MkGaKKRMtjqdOI+yRfQVuWpxiiivMq/Ec5eVzkCtCI8UUVmDLSVZRdxGKKKaA0rZQMcVpRDkc0UVcRPYuIc4qynSiiuiOxgx3emt0oooA8y+JC77i2GP4DXlpUrMTiiitofCexTV6MRo/c3ayDOAQa34rlFwJGAz0NFFKok1qTRV7o1odVsrS3ecs0pToFPesmS4Fwy3qnDbvm9MGiippRSO6jFJ3LNwheDcmPMXDKPX2pkZRws8edjD5hRRWx19T//Z";

  // Snowflakes
  const snow = document.getElementById('snow');
  const chars = ['❄', '•', '✦', '⋆'];
  for (let i = 0; i < 36; i++) {
    const f = document.createElement('div');
    f.className = 'flake';
    f.textContent = chars[Math.floor(Math.random() * chars.length)];
    f.style.left = Math.random() * 100 + 'vw';
    f.style.fontSize = (Math.random() * 12 + 8) + 'px';
    f.style.animationDuration = (Math.random() * 9 + 7) + 's';
    f.style.animationDelay = (Math.random() * 8) + 's';
    snow.appendChild(f);
  }

  function showScreen(id) {
    document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
    document.getElementById(id).classList.add('active');
  }

  // Auto advance from intro -> envelope after 2.2s
  setTimeout(() => showScreen('screen-envelope'), 2200);

  // Envelope opening sequence
  let opened = false;
  function openEnvelope() {
    if (opened) return;
    opened = true;
    document.getElementById('envHint').textContent = 'opening...';
    document.getElementById('envStage').classList.add('opening');
    setTimeout(() => {
      showScreen('screen-letter');
    }, 1350);
  }

  function setFont(mode) {
    const card = document.getElementById('letterCard');
    card.classList.toggle('classic', mode === 'classic');
    document.getElementById('btnScript').classList.toggle('active', mode === 'script');
    document.getElementById('btnClassic').classList.toggle('active', mode === 'classic');
  }

  function goToGalaxy() {
    showScreen('screen-galaxy');
    setTimeout(initGalaxy, 150);
  }

  // ================= GALAXY + SCANLINE PORTRAIT ENGINE =================
  const canvas = document.getElementById('galaxyCanvas');
  const ctx = canvas.getContext('2d');
  let particles = [];
  let imageLines = null;
  let isMorphed = false;
  let morphProgress = 0;
  let spinAngle = 0;
  let animId = null;

  const WORDS = ['I love you', 'Sara', 'always', 'my love', 'forever', '✦'];

  function initGalaxy() {
    const wrap = canvas.parentElement.getBoundingClientRect();
    canvas.width = Math.min(wrap.width, 400);
    canvas.height = Math.min(wrap.height, 440);

    particles = [];
    const maxR = Math.min(canvas.width, canvas.height) * 0.48;
    const count = 1600;

    for (let i = 0; i < count; i++) {
      const arm = i % 3;
      const r = Math.pow(Math.random(), 1.35) * maxR;
      const swirl = r * 0.05;
      const angle = (arm * (Math.PI * 2 / 3)) + swirl + (Math.random() - 0.5) * 0.65;
      const isText = i % 18 === 0;

      particles.push({
        r,
        baseAngle: angle,
        size: Math.random() * 1.8 + 0.6,
        alpha: Math.random() * 0.65 + 0.3,
        color: Math.random() > 0.35 ? '#ffb3d1' : '#ffffff',
        word: isText ? WORDS[i % WORDS.length] : null,
        tx: 0,
        ty: 0
      });
    }

    buildPortraitFromBase64();
    if (!animId) loop();
  }

  function buildPortraitFromBase64() {
    const img = new Image();
    img.onload = function() {
      const w = 320;
      const h = 360;
      const off = document.createElement('canvas');
      off.width = w;
      off.height = h;
      const octx = off.getContext('2d');
      octx.drawImage(img, 0, 0, w, h);
      const data = octx.getImageData(0, 0, w, h).data;

      const pCanvas = document.createElement('canvas');
      pCanvas.width = w;
      pCanvas.height = h;
      const pctx = pCanvas.getContext('2d');
      pctx.clearRect(0, 0, w, h);

      const stepY = 4;
      for (let y = 0; y < h; y += stepY) {
        for (let x = 0; x < w; x += 3) {
          const idx = (y * w + x) * 4;
          const lum = (data[idx] * 0.299 + data[idx+1] * 0.587 + data[idx+2] * 0.114);
          const norm = Math.min(1, Math.max(0, (lum - 30) / 185));
          if (norm > 0.08) {
            const dx = (x - w / 2) / (w / 2);
            const dy = (y - h / 2) / (h / 2);
            const vignette = Math.max(0, 1 - Math.pow(dx*dx + dy*dy, 1.35));
            const finalAlpha = norm * vignette;
            if (finalAlpha > 0.04) {
              pctx.fillStyle = `rgba(255, ${220 + Math.floor(norm * 35)}, ${235 + Math.floor(norm * 20)}, ${finalAlpha.toFixed(2)})`;
              pctx.fillRect(x, y, 2.6, 1.6);
            }
          }
        }
      }
      imageLines = pCanvas;
    };
    img.src = SARA_PHOTO_DATA;
  }

  function toggleMorph() {
    isMorphed = !isMorphed;
    document.getElementById('tapBtn').textContent = isMorphed ? 'Spin galaxy ✦' : 'Tap!';
  }

  function loop() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    const cx = canvas.width / 2;
    const cy = canvas.height / 2;
    spinAngle += 0.008;

    const targetP = isMorphed ? 1 : 0;
    morphProgress += (targetP - morphProgress) * 0.045;

    ctx.textAlign = 'center';
    for (let i = 0; i < particles.length; i++) {
      const p = particles[i];
      const a = p.baseAngle + spinAngle;
      const gx = cx + Math.cos(a) * p.r;
      const gy = cy + Math.sin(a) * p.r * 0.42;

      const x = gx + (cx - gx) * morphProgress;
      const y = gy + (cy - gy) * morphProgress;

      const fadeOut = imageLines ? (1 - morphProgress * 0.85) : 1;
      ctx.globalAlpha = p.alpha * fadeOut;

      if (p.word && morphProgress < 0.7) {
        ctx.fillStyle = p.color;
        ctx.font = '8px Poppins';
        ctx.fillText(p.word, x, y);
      } else {
        ctx.fillStyle = p.color;
        ctx.fillRect(x, y, p.size, p.size);
      }
    }

    if (imageLines && morphProgress > 0.02) {
      ctx.globalAlpha = Math.pow(morphProgress, 1.4);
      const drawW = Math.min(canvas.width * 0.92, 320);
      const drawH = drawW * (360 / 320);
      ctx.drawImage(imageLines, cx - drawW / 2, cy - drawH / 2, drawW, drawH);
    }

    ctx.globalAlpha = 1;
    animId = requestAnimationFrame(loop);
  }
</script>
</body>
</html>
