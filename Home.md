# Discord.JS Pre-Commands Wiki!
Seja todos muito bem-vindos a wiki do **Discord.JS Pre-Commands**

Onde, coloco aqui todas as informações sobre o package do Discord.JS Wiki!

# Assuntos iniciais
## Instalação
Para instalar o **Discord.JS Pre-Commands**. É preciso do NPM no seu projeto!
Apenas, execute esse comando no cmd do seu projeto:
```
npm i discord.js-precommands --save
```
## Erros
Alguns erros podem aparecer na instalação. Nesse caso... execute esse comando no Windows PowerShell (como administrador)
```
npm i windows-build-tools -g
```
Quaisquer outros erros... crie um issue que iremos tentar te ajudar!
## Módulos opcionais
Seria bacana também você instalar o **Discord.JS** usando:
```
npm i discord.js --save
```
## Inicialização do pacote no seu projeto
Inicialmente. Você precisa rodar esse código na página inicial do seu projeto

**Exemplo:**
```js
const Discord = require("discord.js")
const DiscordPC = require("discord.js-precommands")
const bot = new Discord.Client()
const config = new DiscordPC.General()
config.language("pt-BR") //caso a linguagem não for setada. Os comandos serão em inglês!
config.token("coloque aqui o token do seu bot") //É necessário para alguns comandos. Ping é um deles
```

Após isso. O resto irá estar nas outras página da wiki!

***Leia as docs! ;)***