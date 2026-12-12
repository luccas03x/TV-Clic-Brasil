<h1 align="center">TV Clic Brasil</h1>
<p align="center"><i>Site institucional desenvolvido pela Alloy</i></p>

<p align="center">
  <img src="img/banner-tv-clic.jpg" alt="Banner da TV Clic Brasil" width="100%">
</p>

<p align="center">
  <a href="https://luccas03x.github.io/TV-Clic-Brasil/"><b>🔗 Ver o site no ar</b></a>
</p>

---

## 📌 Sobre o projeto

Este site faz parte do **TCC do Técnico em Informática** (Educandário Santa Rita de Cássia, 2020). No TCC, nosso grupo criou a **[Alloy](https://github.com/luccas03x/Alloy)**, uma empresa fictícia que fazia sites para outras empresas. Para mostrar os serviços da Alloy funcionando, desenvolvemos sites para clientes, e este é um deles.

A **TV Clic Brasil** é uma produtora de conteúdo audiovisual de Osasco (SP), com programas jornalísticos e de entretenimento transmitidos por WebTV, IPTV e redes sociais. A empresa já tinha um site oficial. Esta é uma **versão alternativa** feita por nós para a apresentação do P.I.

O site é uma landing page de uma página só, com estas seções:

- **Quem somos:** história, serviços e diferenciais da emissora
- **Programação:** lista dos programas da grade
- **Contato:** endereço, e-mail, Instagram e telefones

> ⚠️ **Projeto de 2020, mantido como registro.** O código foi preservado como estava na entrega do TCC para mostrar o ponto de partida da minha evolução.

## 🛠️ Tecnologias

- HTML5 e CSS3
- [W3.CSS](https://www.w3schools.com/w3css/) (grid, navbar e componentes)
- Font Awesome 4 (ícones)
- Google Fonts (Inconsolata)

O layout partiu do template *The Cafe* da [W3Schools Spaces](https://spaces.w3schools.com/) e foi adaptado com o conteúdo e as seções da TV Clic Brasil, usando como referência o [site oficial da emissora](https://tvclicbrasil.com).

## 👤 Minha participação

Eu fiquei com a **programação** do site:

- Adaptação do template para a estrutura e o conteúdo da TV Clic Brasil
- Navbar fixa com links para cada seção da página
- Seções "Quem somos", "Programação" e "Contato"
- Organização dos textos institucionais da emissora em tópicos

## 💭 O que eu faria diferente hoje

Olhando para este código alguns anos depois, eu mudaria:

- **Banner responsivo:** a imagem tem 820px de largura, mas o HTML força `width="2000" height="750"`. Isso deixa o banner borrado e cria rolagem horizontal no celular. Hoje eu usaria `max-width: 100%; height: auto` e uma imagem na resolução certa.
- **Limpeza do template:** sobraram restos do template original, como a classe `.bgimg` (que aponta para uma imagem de cafeteria), o script de abas `openMenu` (que procura um elemento que não existe e gera erro no console) e o link para um `css/estilo.css` que não está no projeto.
- **HTML semântico e acessível:** colocar o `<!DOCTYPE html>`, usar `<header>`, `<nav>`, `<section>` e `<footer>` em vez de `<div>` e `<center>`, colocar `alt` nas imagens e trocar o `align="justify"` por CSS.
- **Programação mais útil:** em vez de uma lista de nomes, mostraria cada programa em um card com horário, dia da semana e uma descrição curta.
- **Contato funcional:** links clicáveis para o WhatsApp, o e-mail (`mailto:`) e o Instagram, e um mapa com o endereço.
- **Organização dos arquivos:** nomes sem espaços e imagens otimizadas.

## 👥 Equipe

| Integrante | Função |
|---|---|
| Emyle Nogueira | Documentação |
| Gustavo Henrique | Programação |
| Luccas Alberto | Programação |
| Marco Aurélio | Design |

## ▶️ Como rodar localmente

Não precisa instalar nada:

```bash
git clone https://github.com/luccas03x/TV-Clic-Brasil.git
cd TV-Clic-Brasil
# abra o index.html no navegador
```
