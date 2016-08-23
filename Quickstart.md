```js
const Telegraf = require('telegraf')

const app = new Telegraf(process.env.BOT_TOKEN)
app.on('message', (ctx) => {
  ctx.reply('42')
})
app.startPolling()
```