<!DOCTYPE html>
<html>
<head>
<title>Confirmação de presença ⋆.ೃ࿔*:･ Jantar de aniversário</title>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.2.0/css/bootstrap.min.css">
<script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js"></script>
<script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.2.0/js/bootstrap.min.js"></script>
<style>
body {text-align:center; background:#fafafa; font-family:Arial,sans-serif;}
.card {background:white;padding:20px;border-radius:12px;box-shadow:0 2px 8px rgba(0,0,0,0.1);margin:20px auto;max-width:600px;}
button {padding:12px 20px;font-size:16px;border:none;border-radius:8px;cursor:pointer;margin:5px;}
.yes {background:#4caf50;color:white;}
.no {background:#f44336;color:white;}
.reset {background:#ff9800;color:white;}
#resposta {margin-top:20px;font-size:18px;font-weight:bold;}
.gif-container img {width:100%;max-width:600px;border-radius:12px;}
</style>
</head>
<body>

<div class="gif-container">
  <img src="https://64.media.tumblr.com/eee2bb0aceb96f4d255a5055e2c2deb0/def4b130b10466fb-c9/s1280x1920/702a18f72e2da8f93cc0161409ba08b9386107b1.gifv" alt="Aniversário GIF">
</div>

<div class="card">
  <h2>Confirmação de presença  ⋆.ೃ࿔*:･ Jantar de aniversário</h2>
  <p>Querido(a) convidado(a), tenho o prazer de o(a) convidar para o meu jantar de aniversário e peço a gentileza de informar o seu nome:</p>
  <input id="nome" type="text" placeholder="Nome" class="form-control" style="margin-bottom:15px;" />
  <p>O jantar terá lugar no dia <strong>19 de dezembro</strong>, em local a confirmar.<br>Terá a amabilidade de confirmar a sua presença?</p>
  <button class="yes" onclick="registrar('Sim')">Sim</button>
  <button class="no" onclick="registrar('Não')">Não</button>
  <p id="resposta"></p>
  <p>Nota: O aniversário desta que vos escreve é no dia 16 de dezembro, mas as festividades, por motivos de força maior (aka algumas pessoas terem de trabalhar durante a semana) só ocorrerão no dia 19.</p>
  <p>𝒟𝓇𝑒𝓈𝓈 𝒞❀𝒹𝑒 : <a href="#">BLACK TIE</a> 🥂</p>
</div>

<div class="card">
  <h3>Lista de seres humaninhos 𝓿𝓮𝓻𝔂 𝓲𝓵𝓾𝓼𝓽𝓻𝓮𝓼</h3>
  <button onclick="mostrarRespostas()" class="btn btn-default">Carregar respostas</button>
  <button onclick="resetRespostas()" class="reset">Limpar lista 𓇼𓏲*ੈ✩‧₊˚</button>
  <p><em>Somente quem possuir a senha poderá reiniciar a lista.</em></p>
  <table id="tabelaRespostas" class="table" style="margin-top:15px;">
    <tr><th>Nome</th><th>Resposta</th><th>Data</th></tr>
  </table>
</div>

<script>
const HOST_PASSWORD = '12345'; // Esta é a senha do anfitrião

function registrar(resposta){
    var nome = document.getElementById('nome').value.trim();
    if(!nome){alert('Por favor, insira o seu nome.'); return;}
    var msg = resposta==='Sim' ? 'Wow, ' + nome + 'SUPER TOP!!' : 'OK, ' + nome + '! Talvez na próxima...️';
    document.getElementById('resposta').innerText = msg;
    var respostas = JSON.parse(localStorage.getItem('respostasJantar')||'[]');
    respostas.push({nome:nome,resposta:resposta,data:new Date().toISOString()});
    localStorage.setItem('respostasJantar',JSON.stringify(respostas));
}

function mostrarRespostas(){
    var tabela = document.getElementById('tabelaRespostas');
    tabela.innerHTML='<tr><th>Nome</th><th>Resposta</th><th>Data</th></tr>';
    var respostas = JSON.parse(localStorage.getItem('respostasJantar')||'[]');
    respostas.forEach(function(r){
        var row=document.createElement('tr');
        row.innerHTML='<td>'+r.nome+'</td><td>'+r.resposta+'</td><td>'+new Date(r.data).toLocaleString()+'</td>';
        tabela.appendChild(row);
    });
}

function resetRespostas(){
    var senha = prompt('Insira a senha do anfitrião para limpar a lista:');
    if(senha === HOST_PASSWORD){
        localStorage.removeItem('respostasJantar');
        mostrarRespostas();
        document.getElementById('resposta').innerText = '';
        alert('Lista de presenças deletada com sucesso.');
    } else {
        alert('Senha incorreta. Apenas o anfitrião pode limpar a lista.');
    }
}
</script>

</body>
</html>
