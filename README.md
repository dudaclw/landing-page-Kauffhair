# Kauffhair · Landing page

Landing page da Kauffhair, especialista em mechas personalizadas, penteados de evento e noivas. Mostra os serviços e leva o agendamento para o WhatsApp.

**🔗 [kauffhair.vercel.app](https://kauffhair.vercel.app)**

![Topo da landing page da Kauffhair](docs/screenshot.png)

## O pedido

A Kauffhair queria uma landing page para mostrar o seu trabalho profissional, transmitir a feminilidade, o capricho e o cuidado que tem com cada cliente, divulgar os serviços e trazer agendamentos.

Como o site responde a cada ponto:

| Pedido | Como foi atendido |
| --- | --- |
| Mostrar o trabalho | Fotos reais de clientes em cada serviço e antes e depois nas mechas |
| Feminilidade, capricho e cuidado | Identidade visual delicada e textos no tom do salão, apresentando cada profissional |
| Divulgar os serviços | Uma seção por especialidade e perguntas frequentes |
| Conseguir agendamentos | Botões que abrem o WhatsApp com uma mensagem pronta sobre o serviço escolhido |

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
