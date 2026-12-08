# 🚗 Carrinho Web IA

Dashboard no navegador que se conecta a um carrinho Arduino: a inteligência artificial da página toma as decisões para o carrinho escapar de labirintos. Inclui os códigos Arduino do carrinho e da base.

## ▶️ Abrir a simulação

- **No GitHub Pages:** https://professorrodnillisboa.github.io/carrinho-ia/
- **No portal Ciência Makers:** https://cienciamakers.com.br/simulacoes/carrinho-ia/

Para rodar no computador, baixe o repositório e abra o `index.html` no navegador.

## 📋 Ficha

| | |
|---|---|
| Área | Robótica / IA |
| Tecnologia | HTML, CSS e JavaScript |
| Uso | Ensino Médio e graduação |

## 🤖 Código Arduino

| Arquivo | Função |
|---|---|
| [`arduino_code/CarrinhoIA/CarrinhoIA.ino`](arduino_code/CarrinhoIA/CarrinhoIA.ino) | Carrinho ligado por USB: envia as leituras do sensor ultrassônico e executa os comandos de motor vindos da página |
| [`arduino_code/BaseUSB.ino`](arduino_code/BaseUSB.ino) | Base conectada ao computador, que repassa os comandos ao carrinho por rádio |
| [`arduino_code/CarrinhoRF.ino`](arduino_code/CarrinhoRF.ino) | Versão do carrinho que recebe os comandos por rádio |

A página usa a Web Serial API, disponível no Chrome e no Edge.

## 👤 Autor

Prof. Rodnil Lisbôa · [professorrodnil.com.br](https://professorrodnil.com.br) · Parte do portal [Ciência Makers](https://cienciamakers.com.br)
