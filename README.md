# Convidai

O Convidai permite criar um site para cada evento e usar o mesmo endereço para compartilhar os detalhes da festa, receber confirmações de presença e organizar presentes. No dia do evento, a equipe de portaria pode conferir os ingressos individuais.

**Em produção** · [Acessar o Convidai](https://convidai.com)

![Página inicial do Convidai com as opções de criar um convite e conhecer os modelos](media/screenshots/inicio-atual.png)

## Do modelo ao convite publicado

Quem organiza pode começar com um modelo e montar a página por blocos. Em um casamento, por exemplo, pode colocar o mapa logo após a cerimônia e encerrar com a lista de presentes. Para um aniversário infantil, pode abrir com um carrossel de fotos e incluir um mural para os convidados.

O editor permite reorganizar seções, usar imagens próprias, incorporar vídeos do YouTube ou Vimeo e ajustar cores e fontes. A prévia privada mostra o resultado em computador, tablet e celular antes da publicação.

## Demonstrações navegáveis

### Casamento de Helena e Miguel

O modelo reúne apresentação do casal, localização, confirmação de presença e presentes. [Abrir o convite de casamento](https://convidai.com/casamento-jardim-ia)

![Convite de demonstração de Helena e Miguel em computador](media/screenshots/casamento.png)

### Primeiro aninho do Theo

No celular, o convidado pode percorrer o álbum da família, consultar o local e acessar o mural. [Abrir o convite de aniversário](https://convidai.com/primeiro-aninho-ia)

<img src="media/screenshots/aniversario-mobile.png" width="320" alt="Convite de aniversário do Theo com o carrossel de fotos em tela de celular">

As imagens mostram a página inicial e os dois eventos fictícios oferecidos pelo próprio Convidai para demonstração.

## Presença, presentes e portaria

| Recurso | Como funciona |
| --- | --- |
| Confirmação de presença | O convidado responde pelo navegador, sem precisar criar conta. Uma conta opcional permite guardar convites e consultá-los em outro aparelho. |
| Carrinho de presentes | O convidado pode reunir vários itens em um pedido e consultar a chave Pix ou o link externo do anfitrião. O anfitrião recebe o valor diretamente e confere o pagamento. |
| Entrega presencial | Quem prefere levar o presente pode reservar um item para entregar na festa. O anfitrião acompanha essas reservas separadamente dos pedidos de pagamento. |
| Ingresso e check-in | Quando o anfitrião aprova a presença e libera o ingresso, o convidado pode recuperar seu QR Code em **Meus ingressos**. A portaria valida o código na entrada. |

## Publicação

Novas contas elegíveis têm uma cortesia única de sete dias, contados a partir da primeira publicação elegível. Depois desse período, um plano vigente mantém o evento público.

## Tecnologias e desenvolvimento

Next.js, React e TypeScript compõem a aplicação web. O projeto usa Tailwind CSS na interface e Firebase para autenticação, dados, armazenamento de imagens e hospedagem. A suíte de testes inclui Vitest, Firebase Emulator Suite e Playwright.

Projeto desenvolvido por Milton Rafael de Souza Garcia. Este repositório público reúne documentação e imagens de apresentação. [Visão geral do produto](docs/PRODUCT_OVERVIEW.md) · [Qualidade e validações](docs/QUALITY.md)
