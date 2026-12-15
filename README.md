# Kauffhair · Landing page

Landing page da Kauffhair, especialista em mechas personalizadas, penteados de evento e noivas. Mostra os serviços e leva o agendamento para o WhatsApp.

**🔗 [kauffhair.vercel.app](https://kauffhair.vercel.app)**

![Topo da landing page da Kauffhair](docs/screenshot.png)

## Como funciona

- **Uma seção por especialidade:** mechas (com antes e depois), noivas, penteados, maquiagem, cortes, alisamentos, sobrancelhas e cílios e bronze, além de perguntas frequentes.
- **Agendamento direto no WhatsApp:** cada botão abre a conversa com uma mensagem pronta que já diz qual serviço interessou, então o salão sabe do que se trata desde a primeira mensagem.
- **Conteúdo num lugar só:** número do WhatsApp, serviços, mensagens e galerias ficam em [`src/dados.ts`](src/dados.ts), e as seções ficam em `src/secoes/`. Trocar um texto ou uma foto não exige mexer no layout.
- **Fotos reais do trabalho do salão** e layout revisado para celulares, inclusive os de tela estreita.

## Stack

React 19 · Vite · Tailwind CSS 4 · Vercel

## Rodando localmente

```bash
npm install
npm run dev
```
