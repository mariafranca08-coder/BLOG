<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Entre Nós | Blog sobre Empatia</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, sans-serif;
}

body{
    background:#f4faff;
    color:#304656;
}

/* CABEÇALHO */

header{
    background:#ffffff;
    padding:18px 8%;
    display:flex;
    justify-content:space-between;
    align-items:center;
    position:sticky;
    top:0;
    z-index:100;
    box-shadow:0 3px 18px rgba(23,79,112,.12);
}

.logo{
    font-size:28px;
    font-weight:bold;
    color:#174f70;
}

nav a{
    text-decoration:none;
    color:#174f70;
    font-weight:bold;
    margin-left:24px;
}

nav a:hover{
    color:#4c9ac0;
}

/* CAPA */

.hero{
    min-height:470px;
    display:flex;
    justify-content:center;
    align-items:center;
    text-align:center;
    padding:30px;

    background:
    linear-gradient(rgba(23,79,112,.65),rgba(23,79,112,.65)),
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
    font-size:21px;
    max-width:720px;
    line-height:1.6;
}

/* PESQUISA */

.pesquisa{
    padding:30px;
    text-align:center;
    background:#eef8fd;
}

#buscar{
    width:80%;
    max-width:650px;
    padding:16px 22px;
    border:2px solid #bddce9;
    border-radius:30px;
    outline:none;
    font-size:16px;
}

/* CATEGORIAS */

.categorias{
    text-align:center;
    padding:20px;
}

.categorias button{
    border:none;
    padding:10px 18px;
    margin:5px;
    border-radius:20px;
    background:#dceff7;
    color:#174f70;
    cursor:pointer;
    font-weight:bold;
}

.categorias button:hover{
    background:#c5e5f2;
}

/* CONTAINER */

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

/* POSTS */

.post{
    background:white;
    margin-bottom:45px;
    border-radius:22px;
    overflow:hidden;
    box-shadow:0 7px 25px rgba(23,79,112,.12);
}

.post img{
    width:100%;
    height:360px;
    object-fit:cover;
    display:block;
}

.post-conteudo{
    padding:30px;
}

.info{
    color:#6d8999;
    font-size:14px;
    margin-bottom:13px;
}

.categoria{
    display:inline-block;
    background:#e1f3fa;
    color:#174f70;
    padding:7px 13px;
    border-radius:15px;
    font-size:13px;
    font-weight:bold;
    margin-bottom:12px;
}

.post h2{
    color:#174f70;
    font-size:31px;
    margin-bottom:18px;
}

.post p{
    font-size:17px;
    line-height:1.8;
    margin-bottom:16px;
}

/* BOTÕES */

.acoes{
    border-top:1px solid #e1edf2;
    margin-top:25px;
    padding-top:20px;

    display:flex;
    gap:10px;
    flex-wrap:wrap;
}

.acoes button{
    border:none;
    padding:10px 16px;
    border-radius:22px;
    background:#e7f5fa;
    color:#174f70;
    cursor:pointer;
    font-size:14px;
}

.acoes button:hover{
    background:#cce9f3;
}

.acoes button.clicado{
    background:#b8e1ef;
}

/* COMENTÁRIOS */

.area-comentario{
    margin-top:25px;
    padding-top:20px;
    border-top:1px solid #e1edf2;
}

.area-comentario h3{
    color:#174f70;
    margin-bottom:15px;
}

.area-comentario input,
.area-comentario textarea{
    width:100%;
    padding:12px;
    margin-bottom:10px;
    border:1px solid #c7dce6;
    border-radius:10px;
    outline:none;
}

.area-comentario textarea{
    height:90px;
    resize:none;
}

.area-comentario .enviar{
    background:#174f70;
    color:white;
    border:none;
    padding:11px 20px;
    border-radius:20px;
    cursor:pointer;
}

.lista{
    margin-top:18px;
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

/* FRASE */

.frase{
    background:#174f70;
    color:white;
    text-align:center;
    padding:65px 20px;
    margin-top:20px;
}

.frase h2{
    font-size:32px;
    margin-bottom:12px;
}

.frase p{
    font-size:17px;
}

/* RODAPÉ */

footer{
    background:#102f43;
    color:white;
    text-align:center;
    padding:28px;
}

/* CELULAR */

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

    .hero p{
        font-size:18px;
    }

    .post img{
        height:250px;
    }

    .post h2{
        font-size:25px;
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
        type="text"
        id="buscar"
        placeholder="🔎 Pesquisar no blog..."
        oninput="pesquisar()"
    >

</section>


<div class="categorias">

    <button onclick="filtrar('todos')">
        Todos
    </button>

    <button onclick="filtrar('escola')">
        🏫 Empatia na Escola
    </button>

    <button onclick="filtrar('ouvir')">
        👂 Ouvir sem Julgar
    </button>

    <button onclick="filtrar('respeito')">
        🤝 Respeito
    </button>

    <button onclick="filtrar('amizade')">
        💙 Amizade
    </button>

</div>


<main class="container" id="posts">

<h2 class="titulo">
    📝 Nossos Posts
</h2>


<!-- POST 1 -->

<article class="post" data-categoria="ouvir">

<img src="https://images.unsplash.com/photo-1511632765486-a01980e01a18?auto=format&fit=crop&w=1400&q=80" alt="Pessoas conversando">

<div class="post-conteudo">

<span class="categoria">
    👂 Ouvir sem Julgar
</span>

<div class="info">
    26 de agosto de 2026 • Por Entre Nós
</div>

<h2>
    Ouvir também é uma forma de demonstrar empatia
</h2>

<p>
    Muitas vezes pensamos que ajudar alguém significa
    encontrar imediatamente uma solução para o problema.
    Porém, nem sempre é isso que uma pessoa precisa.
</p>

<p>
    Em alguns momentos, tudo o que alguém deseja é ser
    ouvido. Prestar atenção enquanto outra pessoa fala,
    sem interromper ou transformar sua experiência em
    uma comparação, demonstra que aquilo que ela sente
    é importante para nós.
</p>

<p>
    Ouvir com atenção pode parecer uma atitude simples,
    mas pode fazer uma grande diferença em uma amizade,
    na família ou até mesmo na escola.
</p>

<div class="acoes">

<button onclick="curtir(this)">
    👍 Curtir <span>0</span>
</button>

<button onclick="descurtir(this)">
    👎 Não curtir <span>0</span>
</button>

<button onclick="compartilhar()">
    📤 Compartilhar
</button>

</div>

<div class="area-comentario">

<h3>💬 Comentários</h3>

<input
    type="text"
    placeholder="Seu nome"
    class="nome"
>

<textarea
    placeholder="O que você achou desse post?"
    class="texto"
></textarea>

<button
    class="enviar"
    onclick="comentar(this)"
>
    Enviar comentário
</button>

<div class="lista"></div>

</div>

</div>

</article>


<!-- POST 2 -->

<article class="post" data-categoria="escola">

<img src="https://images.unsplash.com/photo-1509062522246-3755977927d7?auto=format&fit=crop&w=1400&q=80" alt="Sala de aula">

<div class="post-conteudo">

<span class="categoria">
    🏫 Empatia na Escola
</span>

<div class="info">
    24 de agosto de 2026 • Por Entre Nós
</div>

<h2>
    Como praticar empatia na escola?
</h2>

<p>
    A escola é um lugar onde encontramos pessoas com
    diferentes personalidades, histórias, opiniões e
    maneiras de pensar.
</p>

<p>
    Praticar empatia nesse ambiente começa com atitudes
    pequenas: respeitar um colega, não excluir alguém
    de uma atividade, oferecer ajuda quando necessário
    e pensar antes de fazer uma brincadeira que possa
    deixar outra pessoa desconfortável.
</p>

<p>
    Quando existe mais compreensão entre os estudantes,
    o ambiente escolar pode se tornar mais acolhedor
    para todos.
</p>

<div class="acoes">

<button onclick="curtir(this)">
    👍 Curtir <span>0</span>
</button>

<button onclick="descurtir(this)">
    👎 Não curtir <span>0</span>
</button>

<button onclick="compartilhar()">
    📤 Compartilhar
</button>

</div>

<div class="area-comentario">

<h3>💬 Comentários</h3>

<input type="text" placeholder="Seu nome" class="nome">

<textarea
    placeholder="O que você achou desse post?"
    class="texto"
></textarea>

<button class="enviar" onclick="comentar(this)">
    Enviar comentário
</button>

<div class="lista"></div>

</div>

</div>

</article>


<!-- POST 3 -->

<article class="post" data-categoria="respeito">

<img src="https://images.unsplash.com/photo-1529156069898-49953e39b3ac?auto=format&fit=crop&w=1400&q=80" alt="Amigos juntos">

<div class="post-conteudo">

<span class="categoria">
    🤝 Respeito
</span>

<div class="info">
    22 de agosto de 2026 • Por Entre Nós
</div>

<h2>
    Respeitar não significa pensar igual
</h2>

<p>
    É normal que as pessoas tenham opiniões diferentes.
    Cada pessoa possui experiências que ajudam a formar
    sua maneira de enxergar o mundo.
</p>

<p>
    Ter empatia não significa concordar com tudo.
    Significa reconhecer que outra pessoa também possui
    sentimentos e merece ser tratada com respeito.
</p>

<p>
    Aprender a conviver com as diferenças é uma das
    maneiras mais importantes de construir relações
    saudáveis.
</p>

<div class="acoes">

<button onclick="curtir(this)">
    👍 Curtir <span>0</span>
</button>

<button onclick="descurtir(this)">
    👎 Não curtir <span>0</span>
</button>

<button onclick="compartilhar()">
    📤 Compartilhar
</button>

</div>

<div class="area-comentario">

<h3>💬 Comentários</h3>

<input type="text" placeholder="Seu nome" class="nome">

<textarea
    placeholder="O que você achou desse post?"
    class="texto"
></textarea>

<button class="enviar" onclick="comentar(this)">
    Enviar comentário
</button>

<div class="lista"></div>

</div>

</div>

</article>


<!-- POST 4 -->

<article class="post" data-categoria="amizade">

<img src="https://images.unsplash.com/photo-1527529482837-4698179dc6ce?auto=format&fit=crop&w=1400&q=80" alt="Grupo de amigos">

<div class="post-conteudo">

<span class="categoria">
    💙 Amizade
</span>

<div class="info">
    19 de agosto de 2026 • Por Entre Nós
</div>

<h2>
    Uma amizade também precisa de empatia
</h2>

<p>
    Uma amizade verdadeira não é construída apenas
    pelos momentos divertidos. Ela também aparece
    quando um amigo precisa conversar ou passar por
    um momento difícil.
</p>

<p>
    Demonstrar interesse, perguntar como a pessoa está
    e respeitar quando ela precisa de espaço são formas
    simples de demonstrar carinho e consideração.
</p>

<p>
    Às vezes, uma pequena atitude pode mostrar para
    alguém que ela não está sozinha.
</p>

<div class="acoes">

<button onclick="curtir(this)">
    👍 Curtir <span>0</span>
</button>

<button onclick="descurtir(this)">
    👎 Não curtir <span>0</span>
</button>

<button onclick="compartilhar()">
    📤 Compartilhar
</button>

</div>

<div class="area-comentario">

<h3>💬 Comentários</h3>

<input type="text" placeholder="Seu nome" class="nome">

<textarea
    placeholder="O que você achou desse post?"
    class="texto"
></textarea>

<button class="enviar" onclick="comentar(this)">
    Enviar comentário
</button>

<div class="lista"></div>

</div>

</div>

</article>


<!-- POST 5 -->

<article class="post" data-categoria="respeito">

<img src="https://images.unsplash.com/photo-1532629345422-7515f3d16bb6?auto=format&fit=crop&w=1400&q=80" alt="Pessoas ajudando">

<div class="post-conteudo">

<span class="categoria">
    🤝 Respeito
</span>

<div class="info">
    16 de agosto de 2026 • Por Entre Nós
</div>

<h2>
    Pequenas atitudes podem fazer diferença
</h2>

<p>
    A empatia não precisa aparecer somente em grandes
    acontecimentos. Ela está presente nas pequenas
    atitudes que fazemos todos os dias.
</p>

<p>
    Ajudar uma pessoa que está com dificuldade,
    agradecer, pedir desculpas ou simplesmente
    perguntar se está tudo bem são exemplos de
    comportamentos que demonstram atenção.
</p>

<p>
    Quando essas atitudes se tornam parte da nossa
    rotina, ajudamos a criar ambientes mais gentis
    e acolhedores.
</p>

<div class="acoes">

<button onclick="curtir(this)">
    👍 Curtir <span>0</span>
</button>

<button onclick="descurtir(this)">
    👎 Não curtir <span>0</span>
</button>

<button onclick="compartilhar()">
    📤 Compartilhar
</button>

</div>

<div class="area-comentario">

<h3>💬 Comentários</h3>

<input type="text" placeholder="Seu nome" class="nome">

<textarea
    placeholder="O que você achou desse post?"
    class="texto"
></textarea>

<button class="enviar" onclick="comentar(this)">
    Enviar comentário
</button>

<div class="lista"></div>

</div>

</div>

</article>


<!-- POST 6 -->

<article class="post" data-categoria="ouvir">

<img src="https://images.unsplash.com/photo-1517245386807-bb43f82c33c4?auto=format&fit=crop&w=1400&q=80" alt="Pessoas conversando">

<div class="post-conteudo">

<span class="categoria">
    👂 Ouvir sem Julgar
</span>

<div class="info">
    13 de agosto de 2026 • Por Entre Nós
</div>

<h2>
    Antes de julgar, tente compreender
</h2>

<p>
    Quando vemos alguém agindo de determinada maneira,
    nem sempre conhecemos tudo o que aquela pessoa está
    vivendo.
</p>

<p>
    Por isso, antes de tirar conclusões, podemos tentar
    compreender melhor a situação. Perguntar, ouvir e
    conversar são atitudes que podem evitar muitos
    mal-entendidos.
</p>

<p>
    Não podemos conhecer completamente a história de
    alguém apenas observando um momento. A empatia nos
    lembra disso e nos convida a olhar para as pessoas
    com mais compreensão.
</p>

<div class="acoes">

<button onclick="curtir(this)">
    👍 Curtir <span>0</span>
</button>

<button onclick="descurtir(this)">
    👎 Não curtir <span>0</span>
</button>

<button onclick="compartilhar()">
    📤 Compartilhar
</button>

</div>

<div class="area-comentario">

<h3>💬 Comentários</h3>

<input type="text" placeholder="Seu nome" class="nome">

<textarea
    placeholder="O que você achou desse post?"
    class="texto"
></textarea>

<button class="enviar" onclick="comentar(this)">
    Enviar comentário
</button>

<div class="lista"></div>

</div>

</div>

</article>

</main>


<section class="frase" id="sobre">

<h2>
    💙 Empatia começa quando escolhemos compreender.
</h2>

<p>
    Um gesto de respeito pode transformar o dia de alguém.
</p>

</section>


<footer>

<p>
    © 2026 Entre Nós | Blog sobre Empatia
</p>

</footer>


<script>

/* CURTIR */

function curtir(botao){

    let numero = botao.querySelector("span");

    numero.textContent =
        Number(numero.textContent) + 1;

    botao.classList.add("clicado");
}


/* NÃO CURTIR */

function descurtir(botao){

    let numero = botao.querySelector("span");

    numero.textContent =
        Number(numero.textContent) + 1;

    botao.classList.add("clicado");
}


/* COMPARTILHAR */

function compartilhar(){

    const link = window.location.href;

    if(navigator.share){

        navigator.share({
            title:"Entre Nós - Blog sobre Empatia",
            text:"Confira este blog sobre empatia 💙",
            url:link
        }).catch(function(){});

    }else{

        if(navigator.clipboard){

            navigator.clipboard.writeText(link).then(function(){

                alert("🔗 Link copiado! Agora você pode compartilhar.");

            }).catch(function(){

                alert("Copie o endereço desta página para compartilhar.");

            });

        }else{

            alert("Copie o endereço desta página para compartilhar.");

        }

    }
}


/* COMENTÁRIOS */

function comentar(botao){

    const area =
        botao.closest(".area-comentario");

    const nome =
        area.querySelector(".nome").value.trim();

    const texto =
        area.querySelector(".texto").value.trim();

    const lista =
        area.querySelector(".lista");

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

    comentario.appendChild(
        document.createElement("br")
    );

    comentario.appendChild(textoElemento);

    lista.prepend(comentario);

    area.querySelector(".nome").value = "";

    area.querySelector(".texto").value = "";
}


/* PESQUISA */

function pesquisar(){

    const busca =
        document
        .getElementById("buscar")
        .value
        .toLowerCase()
        .trim();

    const posts =
        document.querySelectorAll(".post");

    posts.forEach(function(post){

        const texto =
            post.innerText.toLowerCase();

        if(texto.includes(busca)){

            post.style.display = "block";

        }else{

            post.style.display = "none";

        }

    });

}


/* CATEGORIAS */

function filtrar(categoria){

    const posts =
        document.querySelectorAll(".post");

    document.getElementById("buscar").value = "";

    posts.forEach(function(post){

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