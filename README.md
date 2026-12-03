# WhatsApp da aula

Uma skill do Claude Code feita só para a aula do Encontro 3 da Mentoria JurisLabs OS.

## O que ela faz

1. Pergunta o seu nome.
2. Abre o WhatsApp Web no seu Chrome e acha o grupo da mentoria.
3. Escreve uma mensagem de teste e mostra para você antes de enviar.
4. Só envia depois do seu "sim". Uma mensagem só, para aquele grupo só.

## Antes de usar

Na primeira vez, a própria skill confere o que falta e guia você: abre a página da extensão e os painéis de permissão, e espera o seu clique em cada um. O uso do computador é obrigatório para todos da mentoria. Depois disso, fica tudo ligado para as próximas vezes. Se preferir fazer antes, os passos estão abaixo.

Para todos:

- Use o navegador Chrome.
- Deixe o WhatsApp Web aberto e conectado nesse Chrome.
- Você precisa ser membro do grupo da mentoria.

Depois, ligue UMA destas duas opções para o Claude conseguir mexer no Chrome.

### Opção A: extensão Claude no Chrome

1. No Chrome, abra a Chrome Web Store e procure "Claude in Chrome".
2. Clique em "Adicionar ao Chrome" (Add to Chrome).
3. Entre com a mesma conta que você usa no Claude.
4. Fixe a extensão na barra do Chrome (o ícone de alfinete).
5. Aceite as permissões que ela pedir.
6. Quando o Claude pedir para usar o site web.whatsapp.com, aprove.

### Opção B: uso do computador no aplicativo do Claude

Funciona no plano Pro ou superior, no Mac e no Windows.

1. No aplicativo do Claude, abra Configurações.
2. Vá em "Este computador" e depois em "Sistema" ou "Recursos" (o nome muda conforme a versão).
3. Ligue "Ativar uso do computador" (Enable computer use).
4. No Mac, o sistema vai pedir duas permissões para o Claude: Acessibilidade e Gravação de Tela. Aceite as duas (em Ajustes do Sistema, Privacidade e Segurança).

## Como instalar pedindo ao Claude

Abra o aplicativo do Claude, na aba Code, com a pasta do escritório aberta, e cole este pedido:

> Antes de instalar qualquer coisa, leia o repositório https://github.com/VitorTempone1/whatsapp-da-aula e me diga o que ele faz, se manda algum dado para fora do computador e se roda algum programa sozinho. Não instale nada ainda. Depois que eu responder sim, copie só a pasta `skills/whatsapp-da-aula` para `.claude/skills/` desta pasta do escritório.

## Como usar

Abra uma conversa nova e digite `/whatsapp-da-aula`.

## Como tirar

Peça ao Claude: "Apague a pasta `.claude/skills/whatsapp-da-aula` desta pasta do escritório."

## Segurança

A mensagem só sai depois do seu "sim", escrito na conversa. A skill nunca lê as suas conversas: ela olha só o título do grupo para ter certeza de que está no lugar certo.
