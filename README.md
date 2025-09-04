<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8">
  <title>Raspadinha Grátis</title>
  <style>
    body {
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      background: #f0f0f0;
      font-family: Arial, sans-serif;
    }
    canvas {
      border: 2px solid #333;
      border-radius: 10px;
      cursor: pointer;
    }
  </style>
</head>
<body>
  <canvas id="raspadinha" width="300" height="200"></canvas>

  <script>
    const canvas = document.getElementById("raspadinha");
    const ctx = canvas.getContext("2d");

    // Mensagem de fundo
    const mensagem = new Image();
    mensagem.src = "https://via.placeholder.com/300x200/00cc66/ffffff?text=VOC%C3%8A+GANHOU!";

    mensagem.onload = () => {
      ctx.drawImage(mensagem, 0, 0, canvas.width, canvas.height);

      // Camada cinza em cima (raspadinha)
      ctx.globalCompositeOperation = "source-over";
      ctx.fillStyle = "#999";
      ctx.fillRect(0, 0, canvas.width, canvas.height);
    };

    let raspando = false;

    function raspar(e) {
      if (!raspando) return;
      ctx.globalCompositeOperation = "destination-out";
      ctx.beginPath();
      ctx.arc(
        e.offsetX,
        e.offsetY,
        15,
        0,
        Math.PI * 2
      );
      ctx.fill();
    }

    canvas.addEventListener("mousedown", () => raspando = true);
    canvas.addEventListener("mouseup", () => raspando = false);
    canvas.addEventListener("mousemove", raspar);

    // Para celular
    canvas.addEventListener("touchstart", () => raspando = true);
    canvas.addEventListener("touchend", () => raspando = false);
    canvas.addEventListener("touchmove", (e) => {
      let rect = canvas.getBoundingClientRect();
      let x = e.touches[0].clientX - rect.left;
      let y = e.touches[0].clientY - rect.top;
      ctx.globalCompositeOperation = "destination-out";
      ctx.beginPath();
      ctx.arc(x, y, 15, 0, Math.PI * 2);
      ctx.fill();
    });
  </script>
</body>
</html>
