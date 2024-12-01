# Estruturação HTML

O site foi dividido em diversos segmentos dedicados para cada assunto abordado no site. Todos os segmentos são fichados com um ID ou uma classe para que os mesmos possam usufruir da mesma formatação.

## Sessões do Site
### Capa
- Na capa é apresentado a face da empresa, o mascote Yosagi. Além dele é apresentado o título e uma breve descrição de quem somos.
```ruby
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

## Sessão
- Sessão é uma divisão que vai comportar qualquer elemento necessário. É através das sessões que os espaçamentos e formatações gerais são feitos.

### Sessões Informativas
- Todas as sessões informativas seguem o mesmo padrão, mostram um texto sobre o assunto abordado juntamente a uma imagem ou vídeo descritivo do assunto. Os artigos de sessão do site são:
   - **Sobre o Jogo**: Mostra informações sobre o jogo atualmente produzido pela empresa. Essa sessão guia o usuário para uma página dedicada ao jogo em si.
   - Sobre o Aplicativo: Mostra informações sobre a aplicação relativa ao jogo, na qual vocÊ pode saber mais sobre clicando [AQUI](https://github.com/YosagiGames/AppCaosCrusier).
