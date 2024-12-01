# Funcionalidade Java Script
- O site utiliza de um nível básico de Java Script para tornar a leitura da HQ do jogo (situada na página dedicada ao jogo) mais dinâmica ao poder mudar de página com apenas um botão.
```

hq = document.getElementById("pag");
pagAtual = 0;

const pags = 9;

function prox(){
    if(pagAtual < pags){
        pagAtual++;
        hq.src = './Img/comic/'+ pagAtual +'.jpg';
    }
}
function ant(){
    if(pagAtual > 0){
        pagAtual--;
        hq.src = './Img/comic/'+ pagAtual +'.jpg';
    }
}
```