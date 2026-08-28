# Convidai

Plataforma web para criar, publicar e gerenciar convites digitais, reunindo personalização, confirmações de presença, presentes e controle de entrada em uma experiência responsiva.

**Status:** Em produção

**Acesse:** [convidai.com](https://convidai.com)

![Editor do Convidai com formulário e prévia do convite](media/screenshots/03-editor.png)

## Sobre

Informações do evento, confirmações, sugestões de presentes e controle de entrada costumam ficar distribuídos entre diferentes ferramentas. O Convidai centraliza esse fluxo para pessoas que organizam casamentos, aniversários, formaturas, chás e outras celebrações.

Quem organiza cria e publica o convite, acompanha seus eventos e administra convidados. Quem recebe acessa uma página compartilhável e adaptada ao celular para consultar os detalhes, responder ao RSVP e interagir com os recursos habilitados pelo anfitrião.

## Principais funcionalidades

### Criação e personalização

- editor guiado em cinco etapas: modelo, dados, personalização, confirmação e presentes;
- configuração de conteúdo, imagens, tipografia, cores e apresentação;
- prévia do convite durante a edição.

### Gestão do evento

- múltiplos convites por conta;
- estados de rascunho, publicação e ocultação;
- edição e acompanhamento pelo painel responsivo.

### Experiência do convidado

- convite público compartilhável e responsivo;
- informações do evento, confirmação de presença e lista de presentes no mesmo fluxo;
- tickets individuais para convidados aprovados, quando habilitados.

### RSVP e presentes

- confirmação de presença com regras configuráveis;
- aprovação manual opcional e controle dos participantes;
- criação de listas, estoque e reserva de presentes com atualização transacional.

### Tickets e check-in

- tickets com QR Code;
- validação manual ou por câmera;
- registro de entrada e, quando habilitado, saída para reentrada;
- visão operacional com busca, filtros e totais de presença.

### Conta e pagamentos

- autenticação, recuperação de acesso, configurações e privacidade;
- integração de pagamentos para contratação dos planos da plataforma.

## Demonstração visual

### Conheça o produto

![Página inicial do Convidai](media/screenshots/01-home.png)

A página inicial apresenta a proposta do produto e direciona para a criação de convites ou para a demonstração pública.

### Crie pelo computador ou celular

![Editor do Convidai em celular](media/screenshots/04-editor-mobile.png)

O fluxo de edição adapta os controles para telas menores, mantendo as etapas essenciais acessíveis.

### Personalize a apresentação

![Etapa de personalização do editor](media/screenshots/05-personalizacao.png)

O editor reúne opções de tipografia, cores, tamanhos, fundo e sobreposição com uma prévia visual do resultado.

### Configure confirmação e entrada

![Configurações de RSVP, tickets e aprovação](media/screenshots/06-rsvp.png)

O anfitrião define prazo, acompanhantes, aprovação de convidados e recursos de credenciamento antes de publicar.

### Acompanhe seus eventos

![Painel com múltiplos eventos](media/screenshots/02-painel.png)

O painel organiza vários eventos, seus estados e os acessos às ações de edição e visibilidade.

### Organize a entrada

![Gestão de presença e check-in](media/screenshots/07-checkin.png)

A visão de check-in permite localizar convidados, acompanhar totais e registrar entradas individualmente.

### Checkin com qrcode

![check-in](media/screenshots/08-ingressos.png)

O check-in por QR Code torna a entrada dos convidados mais rápida, prática e segura.

## Tecnologias

### Aplicação

Next.js, React e TypeScript.

### Interface

Tailwind CSS e componentes baseados em Radix UI.

### Backend e dados

Firebase Authentication, Cloud Firestore, Cloud Storage e Firebase Admin SDK.

### Infraestrutura e proteção

Firebase App Hosting, Firebase App Check e reCAPTCHA Enterprise.

### Integrações

Stripe para pagamentos e bibliotecas para geração e leitura de QR Code.

### Qualidade

Zod, Vitest e Firebase Emulator Suite. Veja [Qualidade e validações](docs/QUALITY.md).

## Mais detalhes

Uma descrição ampliada dos fluxos e da arquitetura funcional está em [Visão geral do produto](docs/PRODUCT_OVERVIEW.md).

## Desenvolvimento

Projeto desenvolvido por Milton Rafael de Souza Garcia.

O código-fonte da aplicação é mantido em repositório privado. Este repositório público contém somente documentação e materiais de apresentação do projeto.

## Acesso

O Convidai está disponível em [https://convidai.com](https://convidai.com).
