<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Entre Nós | Blog sobre Empatia</title>

<style>
*{
    box-sizing:border-box;
    margin:0;
    padding:0;
}

body{
    font-family:Arial,sans-serif;
    background:#f4faff;
    color:#304656;
}

header{
    background:white;
    padding:18px 8%;
    display:flex;
    justify-content:space-between;
    align-items:center;
    position:sticky;
    top:0;
    z-index:10;
    box-shadow:0 3px 18px #174f7020;
}

.logo{
    font-size:28px;
    font-weight:bold;
    color:#174f70;
}

nav a{
    color:#174f70;
    text-decoration:none;
    font-weight:bold;
    margin-left:20px;
}

.hero{
    min-height:470px;
    display:flex;
    justify-content:center;
    align-items:center;
    text-align:center;
    padding:30px;
    background:
    linear-gradient(#174f70aa,#174f70aa),
    url("https://images.unsplash.com/photo-1511632765486-a01980e01a18?auto=format&fit=crop&w=1800&q=80");
    background-size:cover;
    background-position:center;
}

.hero h1{
    color:white;
    font-size:62px;
    margin-bottom:18px;
}

.hero p{
    color:white;
    font-size:20px;
    line-height:1.6;
    max-width:700px;
}

.pesquisa{
    background:#eef8fd;
    padding:30px;
    text-align:center;
}

#buscar{
    width:80%;
    max-width:650px;
    padding:16px 22px;
    border:2px solid #bddce9;
    border-radius:30px;
    font-size:16px;
}

.categorias{
    text-align:center;
    padding:20px;
}

.categorias button,
.acoes button{
    border:0;
    padding:10px 17px;
    margin:5px;
    border-radius:22px;
    background:#e1f3fa;
    color:#174f70;
    cursor:pointer;
    font-weight:bold;
}

.categorias button:hover,
.acoes button:hover{
    background:#c5e5f2;
}

.container{
    width:82%;
    max-width:1000px;
    margin:auto;
}

.titulo{
    text-align:center;
    color:#174f70;
    font-size:34px;
    margin:45px 0 25px;
}

.post{
    background:white;
    margin-bottom:45px;
    border-radius:22px;
    overflow:hidden;
    box-shadow:0 7px 25px #174f7020;
}

.post img{
    width:100%;
    height:350px;
    object-fit:cover;
    display:block;
}

.post-conteudo{
    padding:30px;
}

.categoria{
    display:inline-block;
    background:#e1f3fa;
    color:#174f70;
    padding:7px 13px;
    border-radius:15px;
    font-size:13px;
    font-weight:bold;
}

.info{
    color:#6d8999;
    font-size:14px;
    margin:13px 0;
}

.post h2{
    color:#174f70;
    font-size:30px;
    margin-bottom:18px;
}

.post p{
    font-size:17px;
    line-height:1.8;
    margin-bottom:16px;
}

.acoes{
    border-top:1px solid #e1edf2;
    margin-top:25px;
    padding-top:20px;
}

.area-comentario{
    margin-top:25px;
    padding-top:20px;
    border-top:1px solid #e1edf2;
}

.area-comentario h3{
    color:#174f70;
    margin-bottom:15px;
}

.nome,
.texto{
    width:100%;
    padding:12px;
    margin-bottom:10px;
    border:1px solid #c7dce6;
    border-radius:10px;
}

.texto{
    height:90px;
    resize:none;
}

.enviar{
    background:#174f70;
    color:white;
    border:0;
    padding:11px 20px;
    border-radius:20px;
    cursor:pointer;
}

.comentario{
    background:#eef8fc;
    padding:13px;
    border-radius:12px;
    margin-top:10px;
}

.comentario strong{
    color:#174f70;
}

.frase{
    background:#174f70;
    color:white;
    text-align:center;
    padding:65px 20px;
}

.frase h2{
    margin-bottom:12px;
}

footer{
    background:#102f43;
    color:white;
    text-align:center;
    padding:28px;
}

@media(max-width:800px){

    header{
        flex-direction:column;
        gap:15px;
    }

    nav a{
        margin:0 7px;
    }

    .hero h1{
        font-size:45px;
    }

    .post img{
        height:250px;
    }

    .container{
        width:92%;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">💙 Entre Nós</div>

    <nav>
        <a href="#inicio">Início</a>
        <a href="#posts">Posts</a>
        <a href="#sobre">Sobre</a>
    </nav>
</header>

<section class="hero" id="inicio">
    <div>
        <h1>Empatia</h1>
        <p>
            Um espaço para refletir sobre sentimentos,
            respeito, amizade e a importância de
            compreender as pessoas ao nosso redor.
        </p>
    </div>
</section>

<section class="pesquisa">
    <input
        id="buscar"
        type="text"
        placeholder="🔎 Pesquisar no blog..."
        oninput="pesquisar()"
    >
</section>

<div class="categorias">
    <button onclick="filtrar('todos')">Todos</button>
    <button onclick="filtrar('escola')">🏫 Empatia na Escola</button>
    <button onclick="filtrar('ouvir')">👂 Ouvir sem Julgar</button>
    <button onclick="filtrar('respeito')">🤝 Respeito</button>
    <button onclick="filtrar('amizade')">💙 Amizade</button>
</div>

<main class="container" id="posts">

<h2 class="titulo">📝 Nossos Posts</h2>

<article class="post" data-categoria="ouvir">

<img src="https://images.unsplash.com/photo-1511632765486-a01980e01a18?auto=format&fit=crop&w=1400&q=80">

<div class="post-conteudo">

<span class="categoria">👂 Ouvir sem Julgar</span>

<div class="info">26 de agosto de 2026 • Por Entre Nós</div>

<h2>Ouvir também é uma forma de demonstrar empatia</h2>

<p>
Muitas vezes pensamos que ajudar alguém significa encontrar
imediatamente uma solução. Porém, nem sempre é isso que uma
pessoa precisa.
</p>

<p>
Em alguns momentos, tudo o que alguém deseja é ser ouvido.
Prestar atenção enquanto outra pessoa fala, sem interromper,
demonstra que aquilo que ela sente é importante.
</p>

<p>
Ouvir com atenção pode fazer uma grande diferença em uma
amizade, na família ou na escola.
</p>

<div class="acoes">
<button onclick="curtir(this)">👍 Curtir <span>0</span></button>
<button onclick="descurtir(this)">👎 Não curtir <span>0</span></button>
<button onclick="compartilhar()">📤 Compartilhar</button>
</div>

<div class="area-comentario">

<h3>💬 Comentários</h3>

<input class="nome" placeholder="Seu nome">

<textarea class="texto" placeholder="O que você achou desse post?"></textarea>

<button class="enviar" onclick="comentar(this)">
Enviar comentário
</button>

<div class="lista"></div>

</div>
</div>
</article>


<article class="post" data-categoria="escola">

<img src="https://images.unsplash.com/photo-1509062522246-3755977927d7?auto=format&fit=crop&w=1400&q=80">

<div class="post-conteudo">

<span class="categoria">🏫 Empatia na Escola</span>

<div class="info">24 de agosto de 2026 • Por Entre Nós</div>

<h2>Como praticar empatia na escola?</h2>

<p>
A escola reúne pessoas com diferentes personalidades,
histórias, opiniões e maneiras de pensar.
</p>

<p>
Praticar empatia começa com atitudes pequenas: respeitar
um colega, não excluir alguém e oferecer ajuda quando
necessário.
</p>

<p>
Quando existe mais compreensão, o ambiente escolar pode
se tornar mais acolhedor para todos.
</p>

<div class="acoes">
<button onclick="curtir(this)">👍 Curtir <span>0</span></button>
<button onclick="descurtir(this)">👎 Não curtir <span>0</span></button>
<button onclick="compartilhar()">📤 Compartilhar</button>
</div>

<div class="area-comentario">
<h3>💬 Comentários</h3>

<input class="nome" placeholder="Seu nome">

<textarea class="texto" placeholder="O que você achou desse post?"></textarea>

<button class="enviar" onclick="comentar(this)">
Enviar comentário
</button>

<div class="lista"></div>
</div>

</div>
</article>


<article class="post" data-categoria="respeito">

<img src="https://images.unsplash.com/photo-1529156069898-49953e39b3ac?auto=format&fit=crop&w=1400&q=80">

<div class="post-conteudo">

<span class="categoria">🤝 Respeito</span>

<div class="info">22 de agosto de 2026 • Por Entre Nós</div>

<h2>Respeitar não significa pensar igual</h2>

<p>
É normal que as pessoas tenham opiniões diferentes.
Cada pessoa possui experiências que formam sua maneira
de enxergar o mundo.
</p>

<p>
Ter empatia não significa concordar com tudo. Significa
reconhecer que outra pessoa também possui sentimentos
e merece ser tratada com respeito.
</p>

<p>
Aprender a conviver com as diferenças ajuda a construir
relações mais saudáveis.
</p>

<div class="acoes">
<button onclick="curtir(this)">👍 Curtir <span>0</span></button>
<button onclick="descurtir(this)">👎 Não curtir <span>0</span></button>
<button onclick="compartilhar()">📤 Compartilhar</button>
</div>

<div class="area-comentario">
<h3>💬 Comentários</h3>

<input class="nome" placeholder="Seu nome">

<textarea class="texto" placeholder="O que você achou desse post?"></textarea>

<button class="enviar" onclick="comentar(this)">
Enviar comentário
</button>

<div class="lista"></div>
</div>

</div>
</article>


<article class="post" data-categoria="amizade">

<img src="https://images.unsplash.com/photo-1527529482837-4698179dc6ce?auto=format&fit=crop&w=1400&q=80">

<div class="post-conteudo">

<span class="categoria">💙 Amizade</span>

<div class="info">19 de agosto de 2026 • Por Entre Nós</div>

<h2>Uma amizade também precisa de empatia</h2>

<p>
Uma amizade verdadeira não é construída apenas pelos
momentos divertidos. Ela também aparece quando um amigo
precisa conversar.
</p>

<p>
Demonstrar interesse, perguntar como a pessoa está e
respeitar quando ela precisa de espaço são atitudes
de consideração.
</p>

<p>
Às vezes, uma pequena atitude pode mostrar para alguém
que ela é importante.
</p>

<div class="acoes">
<button onclick="curtir(this)">👍 Curtir <span>0</span></button>
<button onclick="descurtir(this)">👎 Não curtir <span>0</span></button>
<button onclick="compartilhar()">📤 Compartilhar</button>
</div>

<div class="area-comentario">
<h3>💬 Comentários</h3>

<input class="nome" placeholder="Seu nome">

<textarea class="texto" placeholder="O que você achou desse post?"></textarea>

<button class="enviar" onclick="comentar(this)">
Enviar comentário
</button>

<div class="lista"></div>
</div>

</div>
</article>

</main>

<section class="frase" id="sobre">
<h2>💙 Empatia começa quando escolhemos compreender.</h2>
<p>Um gesto de respeito pode transformar o dia de alguém.</p>
</section>

<footer>
<p>© 2026 Entre Nós | Blog sobre Empatia</p>
</footer>

<script>

function curtir(botao){
    let span = botao.querySelector("span");
    span.textContent = Number(span.textContent) + 1;
}

function descurtir(botao){
    let span = botao.querySelector("span");
    span.textContent = Number(span.textContent) + 1;
}

function compartilhar(){

    const link = window.location.href;

    if(navigator.share){

        navigator.share({
            title:"Entre Nós - Blog sobre Empatia",
            text:"Confira o blog Entre Nós 💙",
            url:link
        });

    }else{

        navigator.clipboard.writeText(link)
        .then(function(){
            alert("🔗 Link copiado! Agora você pode compartilhar.");
        })
        .catch(function(){
            prompt("Copie este link:",link);
        });

    }
}

function comentar(botao){

    const area = botao.closest(".area-comentario");

    const nome =
        area.querySelector(".nome").value.trim();

    const texto =
        area.querySelector(".texto").value.trim();

    if(nome === "" || texto === ""){
        alert("Preencha seu nome e seu comentário!");
        return;
    }

    const comentario =
        document.createElement("div");

    comentario.className = "comentario";

    const nomeElemento =
        document.createElement("strong");

    nomeElemento.textContent = nome;

    const textoElemento =
        document.createElement("div");

    textoElemento.textContent = texto;

    comentario.appendChild(nomeElemento);
    comentario.appendChild(document.createElement("br"));
    comentario.appendChild(textoElemento);

    area.querySelector(".lista").prepend(comentario);

    area.querySelector(".nome").value = "";
    area.querySelector(".texto").value = "";
}

function pesquisar(){

    const busca =
        document.getElementById("buscar")
        .value
        .toLowerCase();

    document.querySelectorAll(".post").forEach(function(post){

        const texto =
            post.innerText.toLowerCase();

        post.style.display =
            texto.includes(busca) ? "block" : "none";

    });
}

function filtrar(categoria){

    document.getElementById("buscar").value = "";

    document.querySelectorAll(".post").forEach(function(post){

        if(
            categoria === "todos" ||
            post.dataset.categoria === categoria
        ){
            post.style.display = "block";
        }else{
            post.style.display = "none";
        }

    });
}

</script>

</body>
</html>