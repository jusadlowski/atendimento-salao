# atendimento-salao
<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Atendimento Automático | Salão de Beleza</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f8f8f8;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
    }
    .box {
      background: #fff;
      padding: 20px;
      width: 100%;
      max-width: 400px;
      border-radius: 10px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
      text-align: center;
    }
    h2 { color: #d63384; }
    input {
      width: 100%;
      padding: 10px;
      margin-top: 10px;
      border-radius: 5px;
      border: 1px solid #ccc;
    }
    button {
      margin-top: 10px;
      padding: 10px;
      width: 100%;
      border: none;
      border-radius: 5px;
      background: #d63384;
      color: #fff;
      font-size: 16px;
      cursor: pointer;
    }
    button:hover { background: #b52b6f; }
    #resposta {
      margin-top: 15px;
      font-weight: bold;
    }
  </style>
</head>
<body>

<div class="box">
  <h2>💅 Atendimento Automático<br>Espaço Lu Soares Beauty Concept</h2>
  <p>Digite sua pergunta abaixo</p>

  <input type="text" id="pergunta" placeholder="Ex: Qual o valor do alongamento?">
  <button onclick="responder()">Enviar</button>

  <p id="resposta"></p>
</div>

<script>
function responder() {
  const pergunta = document.getElementById("pergunta").value.toLowerCase();
  let resposta = "Desculpe, não entendi. Pode reformular sua pergunta?";

  if (pergunta.includes("horário") || pergunta.includes("funciona")) {
    resposta = "Funcionamos de terça a sábado, das 9h às 18h.";
  }
  else if (pergunta.includes("alongamento")) {
    resposta = "O alongamento de unhas custa a partir de R$120 e inclui manutenção.";
  }
  else if (pergunta.includes("cabelo")) {
    resposta = "Trabalhamos com cortes, hidratação, coloração e escova. Valores sob consulta.";
  }
  else if (pergunta.includes("sobrancelha")) {
    resposta = "Design de sobrancelha a partir de R$40.";
  }
  else if (pergunta.includes("cutícula") || pergunta.includes("cutilagem")) {
    resposta = "Cutilagem e esmaltação custam a partir de R$35.";
  }
  else if (pergunta.includes("endereço") || pergunta.includes("local")) {
    resposta = "Estamos localizados no centro da cidade. Fale conosco no WhatsApp para receber o endereço certinho 😊";
  }
  else if (pergunta.includes("agendar") || pergunta.includes("horário disponível")) {
    resposta = "Para agendar, clique no WhatsApp: https://wa.me/559999999999 💖";
  }

  document.getElementById("resposta").innerText = resposta;
}
</script>

</body>
</html>
