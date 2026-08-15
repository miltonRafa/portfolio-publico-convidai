# Qualidade e validações

O Convidai combina validações de entrada, regras de negócio, controles de acesso e testes automatizados no projeto privado.

## Validação de dados

- schemas com Zod validam dados recebidos por rotas de RSVP, reservas e moderação;
- campos obrigatórios, formatos, tamanhos e valores permitidos são verificados antes da persistência;
- arquivos enviados pelo fluxo de confirmação passam por validação de tipo e tamanho;
- respostas de erro usam estados específicos para entradas inválidas, acesso negado, indisponibilidade e conflitos.

## Regras de negócio

- somente convites publicados, pagos e dentro da validade podem ser expostos publicamente;
- a projeção pública limita os campos retornados e exclui dados internos do registro;
- RSVP respeita configurações do evento, incluindo aprovação manual e dados obrigatórios;
- reservas de presentes são transacionais e verificam a disponibilidade antes de atualizar o estoque;
- check-in valida evento, participante, aprovação e estado atual antes de registrar entrada ou saída;
- operações críticas utilizam transações, limitação de requisições e verificações de autorização.

## Acesso e proteção

- regras do Firestore e do Storage isolam dados por proprietário e restringem alterações sensíveis;
- rotas protegidas verificam a identidade e a permissão do usuário;
- Firebase App Check e reCAPTCHA Enterprise protegem fluxos públicos selecionados;
- tickets usam identificadores próprios e validação vinculada ao evento;
- integrações de pagamento verificam a consistência entre sessão, plano, pagamento, convite e proprietário.

## Testes automatizados

O projeto privado mantém suítes com Vitest para regras de publicação e projeção pública, vínculo de pagamentos, configuração Firebase, cabeçalhos defensivos e comportamento da prévia responsiva.

Também há testes de regras do Firestore e do Storage executáveis com o Firebase Emulator Suite, incluindo isolamento de acesso e operações servidoras críticas. Este portfólio não publica código de teste, detalhes de configuração nem métricas de cobertura.
