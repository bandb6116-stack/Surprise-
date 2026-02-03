# Surprise-

[vaishnaviii.html](https://github.com/user-attachments/files/25054732/vaishnaviii.html)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Valentine?</title>

  <style>
    body {
      height: 100vh;
      margin: 0;
      display: flex;
      justify-content: center;
      align-items: center;
      background: #ffebf0;
      font-family: -apple-system, BlinkMacSystemFont, sans-serif;
      overflow: hidden;
    }

    .container {
      text-align: center;
      padding: 20px;
    }

    h1 {
      color: #ff4d6d;
      font-size: 24px;
      margin-bottom: 25px;
    }

    button {
      padding: 14px 24px;
      font-size: 18px;
      border: none;
      border-radius: 14px;
      margin: 10px;
      cursor: pointer;
    }

    #yes {
      background: #ff4d6d;
      color: white;
    }

    #no {
      background: #bdbdbd;
      position: absolute;
    }
  </style>
</head>
<body>

  <div class="container">
    <h1>Dear Vaishnavi will you go out with me on Valentine’s Day?🤍</h1>
    <button id="yes" onclick="yesClicked()">Yes 💖</button>
    <button id="no" ontouchstart="moveNo()">No 💔</button>
  </div>

  <script>
    function moveNo() {
      const noBtn = document.getElementById("no");

      const maxX = window.innerWidth - noBtn.offsetWidth;
      const maxY = window.innerHeight - noBtn.offsetHeight;

      const x = Math.random() * maxX;
      const y = Math.random() * maxY;

      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    function yesClicked() {
      document.body.innerHTML = `
        <div style="text-align:center; padding:40px;">
          <h1 style="color:#ff4d6d;">
            OMG YES XOXO 💕🥰<br>It’s a date!!
          </h1>
        </div>
      `;
    }
  </script>

</body>
</html>
