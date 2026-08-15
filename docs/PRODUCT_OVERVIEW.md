# Convidai — visão geral do produto

## Objetivo

O Convidai é uma aplicação web responsiva para criar, publicar e administrar convites digitais e acompanhar a jornada dos convidados até a entrada no evento.

**Status:** em produção em [convidai.com](https://convidai.com).

## Problema e público

Pessoas que organizam casamentos, aniversários, formaturas, chás e outras celebrações precisam apresentar informações, receber confirmações, coordenar presentes e controlar a entrada. Quando essas tarefas ficam espalhadas, o acompanhamento se torna manual e sujeito a desencontros.

O produto atende principalmente anfitriões e organizadores de eventos. A experiência pública é destinada aos convidados, enquanto o painel concentra as tarefas de criação e operação.

## Solução

A plataforma conecta três áreas em um único fluxo:

1. criação e publicação do convite pelo anfitrião;
2. acesso público, RSVP, presentes e tickets para o convidado;
3. acompanhamento de confirmações e controle de entrada no painel.

## Funcionalidades principais

### Editor de convites

O editor orienta a criação em cinco etapas: escolha de modelo, dados do evento, personalização visual, configurações de confirmação e presentes. A interface inclui prévia do convite e permite trabalhar com conteúdo, imagens, tipografia, cores e estilos.

### Gestão de eventos

Uma conta pode manter múltiplos convites. O painel diferencia rascunhos, eventos publicados e eventos ocultos, além de concentrar edição, visibilidade, confirmações e acesso ao check-in.

### Convite público

O convidado acessa o convite por link no navegador. A página apresenta os dados configurados pelo anfitrião e disponibiliza RSVP, lista de presentes e tickets conforme os recursos habilitados para o evento.

### RSVP

O fluxo registra a resposta do convidado e pode exigir dados adicionais configurados no convite. A aprovação pode ser automática ou ficar pendente para decisão do anfitrião. O painel permite acompanhar e moderar as confirmações.

### Presentes

O anfitrião cria e edita itens com quantidade disponível. O convidado pode reservar um item, e a atualização de estoque é realizada de forma transacional para impedir reservas além da disponibilidade.

### Tickets e entrada

Eventos podem emitir tickets individuais com QR Code para participantes aprovados. A operação de entrada oferece busca e registro manual, leitura por câmera, validação do ticket e controle opcional de saída e reentrada.

### Conta e pagamentos

A plataforma possui autenticação, recuperação de acesso, configurações de conta e controles de privacidade. A publicação de convites utiliza integração com a Stripe para contratação de planos.

## Fluxos principais

1. O anfitrião cria ou acessa sua conta.
2. Inicia um convite e percorre as etapas do editor.
3. Contrata um plano e publica o convite.
4. Compartilha o link público com os convidados.
5. Acompanha RSVP e reservas pelo painel.
6. No evento, registra entradas manualmente ou valida tickets pelo scanner.

## Arquitetura funcional em alto nível

| Área | Responsabilidade |
| --- | --- |
| Aplicação web | Interfaces públicas, editor, painel e operação de entrada |
| Serviços Firebase | Identidade, persistência de dados, armazenamento de imagens e hospedagem |
| Rotas de servidor | Regras de acesso, validações, RSVP, reservas, tickets, check-in e pagamentos |
| Stripe | Checkout e confirmação da contratação de planos |
| QR Code | Geração de tickets e leitura no credenciamento |

Essa visão descreve apenas componentes divulgáveis e não inclui configurações internas, credenciais ou detalhes operacionais de segurança.

## Tecnologias

- Next.js, React e TypeScript;
- Tailwind CSS e Radix UI;
- Firebase Authentication, Cloud Firestore, Cloud Storage, Admin SDK, App Check e App Hosting;
- reCAPTCHA Enterprise;
- Stripe;
- Zod;
- Vitest e Firebase Emulator Suite;
- geração e leitura de QR Code.

## Experiência responsiva

As áreas públicas e os principais fluxos de gestão possuem layouts para desktop e celular. O editor reorganiza seus controles em telas menores, e o convite público prioriza a leitura e a interação pelo telefone.

## Status atual

O produto está em produção em [https://convidai.com](https://convidai.com). O código-fonte permanece em repositório privado.
