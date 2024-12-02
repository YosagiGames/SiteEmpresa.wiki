# Estruturação HTML

O site foi dividido em diversos segmentos dedicados para cada assunto abordado no site. Todos os segmentos são fichados com um ID ou uma classe para que os mesmos possam usufruir da mesma formatação.

## Sessões do Site
### Cabeçalho
- O cabeçalho funciona como uma barra de navegação no site, guiando o usuário através da página.
```
<header>
        <img src="img/gatoTeste.png" title="Yosagi">
        <h1>YOSAGI</h1>
        <div id="ferramentas">
            <a href="index.html#capa"><button type="button">Home</button></a>
            <a href="index.html#identidade"><button type="button">Identidade</button></a>
            <a href="CaosCruiser.html#aplicativo"></a><button type="button">Aplicativo</button>
            <a href="index.html#sobreJogo"><button type="button">Lançamentos</button></a>
            <a href="index.html#equipe"><button type="button">Time</button></a>
            <a href="index.html#local"><button type="button">Local</button></a>
            <a href="index.html#contato"><button type="button">Fale Conosco</button></a>
        </div>
    </header>
```
![capa](https://github.com/YosagiGames/SiteEmpresa/blob/main/SiteEmpresa/Img/imgRM/barra%20de%20ferramentas.png)

### Capa
- Na capa é apresentado a face da empresa, o mascote Yosagi. Além dele é apresentado o título e uma breve descrição de quem somos.
```
<div class="capa">
        <div id="titulos">
            <h2>YOSAGI GAMES</h2>
            <h3 class="titulo">QUEM SOMOS NÓS?</h3>
            <p>
                "Yosagi Games é uma empresa desenvolvedora de games brasileira dedicada a criar experiências de jogos únicas e culturalmente relevantes para o mercado brasileiro. A Empresa se compromete em criar experiências inovadoras que conectam jogadores e destacam a essência cultural brasileira. Nosso compromisso é entregar jogos autênticos, alinhados às expectativas do público e às riquezas da nossa identidade."
            </p>
        </div>
        <img src="img/gatoSite.png" title="gato">
    </div>
```
![capa](https://github.com/YosagiGames/SiteEmpresa/blob/main/SiteEmpresa/Img/imgRM/capa.png)

### Capa sobre o jogo
- Na capa da pagina sobre o jogo, é apresentada a capa do projeto sendo seguida pelo trailer do jogo
```
<div class="capaJogo"> 
        <div class="grad">
            <div id="titulos">
                <h2 class="titulos">Caos Crusier</h2>
                <p>
                    O surgimento do continente Annes, formado por movimentos tectônicos, revelou um combustível revolucionário: mais limpo e potente que os fósseis. Após conflitos globais e pressão ativista, Annes se tornou um símbolo de união tecnológica, reunindo países em uma nova era de avanços únicos e independentes. Agora, com seu desenvolvimento acelerado, Annes promove corridas automobilísticas internacionais, oferecendo como prêmio o desenvolvimento exclusivo de tecnologia para o vencedor, reforçando sua missão de unir o mundo através da inovação
                </p>
                <button type="button">Baixe Aqui</button>
            </div>
            <img src="Img/capa.png" title="capa"/>
        </div>
    </div>

```
![capa](https://github.com/YosagiGames/SiteEmpresa/blob/main/SiteEmpresa/Img/imgRM/capa%20Jogo.png)

### Identidade
- Nesse segmento são apresentados a visão, missão e valores da nossa empresa.
```
 <article class="sessao" id="identidade">
            <h2 class="titulo">identidade</h2>
            <div id="MiViVa">
                <div class="desc" id="missao">
                    <h3>Missão</h3>
                    <p>Trazer entretenimento, inovação e criatividade para o mundo dos jogos.</p>
                </div>
                <div class="desc" id="visao">
                    <h3>Visão</h3>
                    <p>Ter reconhecimento e trazer mais atenção e valor a indústria de jogos brasileiros e indie.</p>
                </div>
                <div class="desc" id="valores">
                    <h3>Valores</h3>
                    <p> Nós prezamos o respeito, a ética e a recognicao da área de desenvolvimento de jogos.</p>
                </div>
            </div>
        </article>
```
![missão](https://github.com/YosagiGames/SiteEmpresa/blob/main/SiteEmpresa/Img/imgRM/identidade.png)

### Equipe
- Aqui é apresentado os membros da equipe da empresa.
```
        <article class="sessao" id="equipe">
            <h2 class="titulo">Time</h2>

            <div id="membros">
                <div class="membro">
                    <div class="infoMembro">
                        <img src="img/filipe.jpeg" title="membro">
                    </div>   
                    <div class="func"><h3>Game Developer</h3></div>
                    <div class="links">
                        <h4>Filipe Custodio Gonçalves</h4>
                    </div>
                </div>


                <div class="membro">
                    <div class="infoMembro">
                        <img src="img/gabi.png" title="membro">
                    </div>   
                    <div class="func"><h3>Game Artist</h3></div>
                    <div class="links">
                        <h4>Gabriele Batista Sousa</h4>
                    </div>
                </div>


                <div class="membro">
                    <div class="infoMembro">
                        <img src="img/lapa.jpeg" title="membro">
                    </div>   
                    <div class="func"><h3>Designer 3D</h3></div>
                    <div class="links">
                        <h4>Letícia da Lapa Silva</h4>
                    </div>
                </div>


                <div class="membro">
                    <div class="infoMembro">
                        <img src="img/Santiago.jpg" title="membro">
                    </div>   
                    <div class="func"><h3>Social Midia</h3></div>
                    <div class="links">
                        <h4>Mariana Santiago Matos</h4>
                    </div>
                </div>


                <div class="membro">
                    <div class="infoMembro">
                        <img src="img/robert.jpeg" title="membro">
                    </div>   
                    <div class="func"><h3>Game Designer</h3></div>
                    <div class="links">
                        <h4>Robert Caio Gomes Mota</h4>
                    </div>
                </div>

                <div class="membro">
                    <div class="infoMembro">
                        <img src="img/yuri.jpg" title="membro">
                    </div>   
                    <div class="func"><h3>Mobile Developer</h3></div>
                    <div class="links">
                        <h4>Mariana Telis Garcia</h4>
                    </div>
                </div>
            </div>
            
        </article>
```
![equipe](https://github.com/YosagiGames/SiteEmpresa/blob/main/SiteEmpresa/Img/imgRM/equip.png)
### Sessão
- Sessão é uma divisão que vai comportar qualquer elemento necessário. É através das sessões que os espaçamentos e formatações gerais são feitos.
#### Sessões Informativas
- Todas as sessões informativas seguem o mesmo padrão, mostram um texto sobre o assunto abordado juntamente a uma imagem ou vídeo descritivo do assunto. Os artigos de sessão do site são:
   - **Sobre o Jogo**: Mostra informações sobre o jogo atualmente produzido pela empresa. Essa sessão guia o usuário para uma página dedicada ao jogo em si.
![carro](https://github.com/YosagiGames/SiteEmpresa/blob/main/SiteEmpresa/Img/imgRM/sobrejogo.png)
   - **Sobre o Aplicativo**: Mostra informações sobre a aplicação relativa ao jogo, na qual você pode saber mais sobre clicando [AQUI](https://github.com/YosagiGames/AppCaosCrusier).
![app](https://github.com/YosagiGames/SiteEmpresa/blob/main/SiteEmpresa/Img/imgRM/app.png)
```
    <div class="caixa">


        <article class="sessao" id="identidade">
            <h2 class="titulo">identidade</h2>
            <div id="MiViVa">
                <div class="desc" id="missao">
                    <h3>Missão</h3>
                    <p>Trazer entretenimento, inovação e criatividade para o mundo dos jogos.</p>
                </div>
                <div class="desc" id="visao">
                    <h3>Visão</h3>
                    <p>Ter reconhecimento e trazer mais atenção e valor a indústria de jogos brasileiros e indie.</p>
                </div>
                <div class="desc" id="valores">
                    <h3>Valores</h3>
                    <p> Nós prezamos o respeito, a ética e a recognicao da área de desenvolvimento de jogos.</p>
                </div>
            </div>
        </article>



        <article class="sessao" id="sobreJogo">
            <div id="jogoDesc">
                <h2 class="titulo">Caos Cruiser</h2>
                <p>	O jogo conta com uma variedade de veiculos e cenários onde o jogador pode desrutar de cada um e descobrir seu faborito, seja por aparência ou habilidade. Nossos mapas têm dificuldade variada além de fatores naturais e únicos de cada um que deixam o jogo ainda mais intuitivo e divertido para diversos públicos, desde os que gostam de competições frenéticas ou mesmo os que se maravilham vendo todo um universo sendo construido.</p>
                <a href="CaosCruiser.html"><button type="button">Saiba Mais</button></a>
            </div>
            <div>
                <iframe width="748" height="409.5" src="https://www.youtube.com/embed/rVy_yK_vhlo?si=MAPadJYBwRnJ8FGB" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
            </div>
        </article>


        <article class="sessao" id="equipe">
            <h2 class="titulo">Time</h2>

            <div id="membros">
                <div class="membro">
                    <div class="infoMembro">
                        <img src="img/filipe.jpeg" title="membro">
                    </div>   
                    <div class="func"><h3>Game Developer</h3></div>
                    <div class="links">
                        <h4>Filipe Custodio Gonçalves</h4>
                    </div>
                </div>


                <div class="membro">
                    <div class="infoMembro">
                        <img src="img/gabi.png" title="membro">
                    </div>   
                    <div class="func"><h3>Game Artist</h3></div>
                    <div class="links">
                        <h4>Gabriele Batista Sousa</h4>
                    </div>
                </div>


                <div class="membro">
                    <div class="infoMembro">
                        <img src="img/lapa.jpeg" title="membro">
                    </div>   
                    <div class="func"><h3>Designer 3D</h3></div>
                    <div class="links">
                        <h4>Letícia da Lapa Silva</h4>
                    </div>
                </div>


                <div class="membro">
                    <div class="infoMembro">
                        <img src="img/Santiago.jpg" title="membro">
                    </div>   
                    <div class="func"><h3>Social Midia</h3></div>
                    <div class="links">
                        <h4>Mariana Santiago Matos</h4>
                    </div>
                </div>


                <div class="membro">
                    <div class="infoMembro">
                        <img src="img/robert.jpeg" title="membro">
                    </div>   
                    <div class="func"><h3>Game Designer</h3></div>
                    <div class="links">
                        <h4>Robert Caio Gomes Mota</h4>
                    </div>
                </div>

                <div class="membro">
                    <div class="infoMembro">
                        <img src="img/yuri.jpg" title="membro">
                    </div>   
                    <div class="func"><h3>Mobile Developer</h3></div>
                    <div class="links">
                        <h4>Mariana Telis Garcia</h4>
                    </div>
                </div>
            </div>
            
        </article>

        <article class="sessao" id="contato">
            <h2 class="titulo">Contato</h2>
            <div id="local">
                <div>
                    <h3>Local</h3>
                    <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d1087.4304823803552!2d-46.68241017607814!3d-23.544527658790834!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x94ce57ed254b1811%3A0xff7f8a23dde7e230!2sEdif%C3%ADcio%20Victor%20Civita!5e0!3m2!1spt-BR!2sbr!4v1730772834481!5m2!1spt-BR!2sbr" width="600" height="450" style="border:0;" allowfullscreen="" loading="lazy" referrerpolicy="no-referrer-when-downgrade"></iframe>
                    <div id="infoLocal">
                        <p>
                            Av. Prof. Alfonso Bovero, 52 - Sumaré. São Paulo/SP - CEP: 02354-00
                        </p>
                    </div>
                </div>  
                <div id="divisa"></div>  
                <div id="redes">
                    <h3>Redes Sociais</h3>
                    <div class="links">
                        <div>
                            <a href="https://www.youtube.com/watch?v=dQw4w9WgXcQ"><img src="img/github.png"></a>
                            <p>YosagiGames</p>
                            <a href="https://www.youtube.com/watch?v=dQw4w9WgXcQ"><img src="img/insta.png"></a>             
                            <p>@yosagi.games</p>
                        </div>
                    </div>
                </div>
            </div>

        
            
        </article>    

        <footer>©2024 Yosagi Games. Todos os direitos reservados. Desenvolvido por Yosagi Games</footer>
    </div>
```

