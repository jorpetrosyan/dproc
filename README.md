<!DOCTYPE html>
<html lang="hy">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Yes or No</title>
  <style>
    /* --- ՇՔԵՂ ՆԵՈՆԱՅԻՆ ԴԻԶԱՅՆ (ԿԱՆԱՉ և ԿԱՐՄԻՐ) --- */
    body {
      margin: 0;
      background: radial-gradient(circle at center, #1a1a1f 0%, #0a0a0d 100%);
      color: #ffffff;
      font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      overflow-x: hidden;
    }

    .container {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 20px;
      width: 100%;
      box-sizing: border-box;
    }

    .title {
      font-size: 2.8rem;
      font-weight: 800;
      margin-bottom: 40px;
      text-transform: uppercase;
      letter-spacing: 2px;
      text-align: center;
      background: linear-gradient(45deg, #2ed573, #ff4757);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      filter: drop-shadow(0 2px 10px rgba(255,255,255,0.05));
    }

    /* Անիվի կոնտեյներ և Սլաք */
    .wheel-container {
      position: relative;
      margin-bottom: 40px;
      padding: 10px;
    }

    /* Վերևի ցուցիչ սլաքը */
    .pointer {
      position: absolute;
      top: -5px;
      left: 50%;
      transform: translateX(-50%);
      width: 0;
      height: 0;
      border-left: 18px solid transparent;
      border-right: 18px solid transparent;
      border-top: 32px solid #ffffff; /* Սպիտակ սլաք, որը հիանալի երևում է երկու գույների վրա էլ */
      z-index: 10;
      filter: drop-shadow(0px 4px 10px rgba(255, 255, 255, 0.4));
    }

    /* Գլխավոր Անիվը */
    .wheel {
      width: 340px;
      height: 340px;
      border-radius: 50%;
      position: relative;
      overflow: hidden;
      border: 6px solid #ffffff;
      box-shadow: 0 0 25px rgba(255, 255, 255, 0.08), 
                  0 15px 50px rgba(0, 0, 0, 0.8);
      transition: transform 4s cubic-bezier(0.15, 0.85, 0.15, 1);
    }

    /* Սեգմենտներ */
    .segment {
      position: absolute;
      width: 100%;
      height: 50%;
      display: flex;
      justify-content: center;
      align-items: center;
      font-size: 2.4rem;
      font-weight: 900;
      text-shadow: 0 3px 6px rgba(0,0,0,0.5);
      letter-spacing: 3px;
    }

    /* ԱՅՈ Սեգմենտ - Էլեկտրիկ Կանաչ (Վերևի մաս) */
    .yes {
      top: 0;
      background: linear-gradient(180deg, #10ac3f, #1dd1a1);
      align-items: flex-end;
      padding-bottom: 50px;
      box-sizing: border-box;
    }

    /* ՈՉ Սեգմենտ - Նեոնային Կարմիր (Ներքևի մաս) */
    .no {
      bottom: 0;
      background: linear-gradient(180deg, #ff4d4d, #ee5253);
      align-items: flex-start;
      padding-top: 50px;
      box-sizing: border-box;
    }

    /* ՈՉ-ի տեքստը շրջում ենք, որ միշտ ուղիղ կարդացվի */
    .no span {
      transform: rotate(180deg);
    }

    /* Մեջտեղի դեկորատիվ կլորը */
    .center-circle {
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      width: 54px;
      height: 54px;
      background: radial-gradient(circle, #ffffff 0%, #dfe4ea 60%, #a4b0be 100%);
      border: 4px solid #2f3542;
      border-radius: 50%;
      box-shadow: 0 4px 12px rgba(0,0,0,0.6), inset 0 2px 4px rgba(255,255,255,0.8);
      z-index: 5;
    }

    /* Շքեղ Կոճակ */
    .spin-button {
      background: linear-gradient(135deg, #1dd1a1, #ff4d4d);
      color: white;
      border: none;
      padding: 16px 55px;
      font-size: 1.3rem;
      font-weight: 800;
      border-radius: 50px;
      cursor: pointer;
      box-shadow: 0 6px 25px rgba(29, 209, 161, 0.25);
      transition: all 0.3s ease;
      letter-spacing: 1.5px;
      text-shadow: 0 1px 3px rgba(0,0,0,0.2);
    }

    .spin-button:hover:not(:disabled) {
      transform: translateY(-3px) scale(1.04);
      box-shadow: 0 12px 30px rgba(238, 82, 83, 0.4);
    }

    .spin-button:active:not(:disabled) {
      transform: translateY(1px);
    }

    .spin-button:disabled {
      background: #2f3542;
      color: #747d8c;
      cursor: not-allowed;
      box-shadow: none;
    }

    /* Պատասխանի Նեոնային Էկրան */
    .result-box {
      margin-top: 35px;
      font-size: 1.7rem;
      font-weight: 800;
      padding: 14px 40px;
      border-radius: 14px;
      display: none;
      animation: zoomIn 0.45s cubic-bezier(0.175, 0.885, 0.32, 1.275);
    }

    .result-yes {
      background-color: rgba(29, 209, 161, 0.12);
      border: 2px solid #1dd168;
      color: #1dd1a1;
      box-shadow: 0 0 20px rgba(29, 209, 161, 0.35);
    }

    .result-no {
      background-color: rgba(238, 82, 83, 0.12);
      border: 2px solid #ff4d4d;
      color: #ff4d4d;
      box-shadow: 0 0 20px rgba(238, 82, 83, 0.35);
    }

    @keyframes zoomIn {
      from { opacity: 0; transform: scale(0.7); }
      to { opacity: 1; transform: scale(1); }
    }

    /* Լիարժեք Responsive հեռախոսների համար */
    @media (max-width: 420px) {
      .wheel {
        width: 280px;
        height: 280px;
      }
      .title {
        font-size: 2.2rem;
        margin-bottom: 25px;
      }
      .segment {
        font-size: 1.9rem;
      }
      .yes { padding-bottom: 35px; }
      .no { padding-top: 35px; }
      .spin-button {
        padding: 14px 45px;
        font-size: 1.1rem;
      }
    }
  </style>
</head>
<body>

  <div class="container">
    <!-- <h1 class="title">Ճակատագրի Անիվ</h1> -->

    <div class="wheel-container">
      <div class="pointer"></div>
      <div class="wheel" id="wheel">
        <div class="segment yes"><span>ԱՅՈ</span></div>
        <div class="segment no"><span>ՈՉ</span></div>
        <div class="center-circle"></div>
      </div>
    </div>

    <button class="spin-button" id="spinBtn" onclick="spinWheel()">ՊՏՏԵԼ</button>

    <div class="result-box" id="resultBox"></div>
  </div>

  <script>
    // --- JAVASCRIPT ՏՐԱՄԱԲԱՆՈՒԹՅՈՒՆ ---
    let currentRotation = 0;
    let isSpinning = false;

    function spinWheel() {
      if (isSpinning) return;

      isSpinning = true;
      
      const wheel = document.getElementById('wheel');
      const spinBtn = document.getElementById('spinBtn');
      const resultBox = document.getElementById('resultBox');

      resultBox.style.display = 'none';
      spinBtn.disabled = true;
      spinBtn.innerText = 'Պտտվում է...';

      // 50/50 հավանականություն
      const isYes = Math.random() < 0.5;
      
      // Աստիճանների հաշվարկը ճիշտ կանգառի համար
      const extraDegrees = isYes ? 0 : 180;
      
      // Պտտում ենք նվազագույնը 5 լրիվ պտույտ (1800 աստիճան) + նոր դիրքը
      currentRotation = currentRotation + 1800 + extraDegrees - (currentRotation % 360);

      wheel.style.transform = `rotate(${currentRotation}deg)`;

      // 4 վայրկյան սպասում ենք, որ պտույտը սահուն ավարտվի
      setTimeout(() => {
        isSpinning = false;
        spinBtn.disabled = false;
        spinBtn.innerText = 'ՊՏՏԵԼ';

        resultBox.style.display = 'block';
        if (isYes) {
          resultBox.innerText = 'Պատասխան՝ ԱՅՈ';
          resultBox.className = 'result-box result-yes';
        } else {
          resultBox.innerText = 'Պատասխան՝ ՈՉ';
          resultBox.className = 'result-box result-no';
        }
      }, 4000);
    }
  </script>

</body>
</html>
