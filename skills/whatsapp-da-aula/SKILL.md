---
name: whatsapp-da-aula
description: Manda UMA mensagem de teste no grupo da mentoria pelo WhatsApp Web, no Chrome do aluno. Feita só para o teste da aula do Encontro 3 da Mentoria JurisLabs OS. Use apenas quando o aluno chamar /whatsapp-da-aula.
disable-model-invocation: true
---

# WhatsApp da aula

**Grupo: Mentoria Claude**

Este é o único grupo para onde esta skill pode mandar mensagem. Nenhum outro.

Esta skill manda mensagem para fora do computador. Por isso ela só roda quando o aluno chama pelo nome, e **nada sai sem o "sim" dele, escrito na conversa, depois de ver a mensagem pronta.**

O que o aluno digitou depois do comando: $ARGUMENTS

## 1. Pergunte o nome

Se o nome do aluno não veio depois do comando, faça uma pergunta só: "Qual é o seu nome?" E espere.

## 2. Escolha o caminho

Primeiro caminho: o Claude no Chrome. Use se as ferramentas dele (as que começam com `mcp__claude-in-chrome__`) existem nesta sessão e a extensão está conectada.

Segundo caminho: o uso do computador. Se o Claude no Chrome não estiver disponível, mas o uso do computador estiver (ferramentas `mcp__computer-use__` ou equivalentes), use para mexer na janela do Chrome que já está com o WhatsApp Web aberto. Não mexa em nenhum outro aplicativo.

Nenhum dos dois disponível? Pare e diga: "Não consigo mexer no seu Chrome. Veja a parte 'Antes de usar' do README deste repositório e me chame de novo."

Todas as regras abaixo valem igual nos dois caminhos.

## 3. Abra o WhatsApp Web

Abra uma aba NOVA no Chrome em https://web.whatsapp.com. Se aparecer o código QR, peça ao aluno para escanear com o celular e espere ele confirmar que entrou.

## 4. Ache o grupo

Procure o grupo pelo nome exato que está no alto desta skill. Abra e confira se o título da conversa é exatamente esse nome.

Não achou, ou apareceu mais de um parecido? Pare e diga isso. Nunca abra outra conversa e nunca leia as mensagens anteriores: olhe só o título.

## 5. Escreva, sem enviar

Escreva na caixa de mensagem, sem apertar enviar:

🧪 Teste do Encontro 3: <nome> pediu e o Claude mandou esta mensagem, sozinho, pelo computador.

## 6. Mostre e espere o sim

Tire uma foto da tela. Mostre ao aluno o nome do grupo e o texto exato que está na caixa. Pergunte: **"Posso enviar? Responda sim ou não."** E espere.

## 7. Envie, só depois do sim

Se a resposta for "sim": aperte enviar uma vez só, confira se a mensagem apareceu na conversa e responda "Enviado para o grupo <nome do grupo>."

Se for "não", ou qualquer outra coisa: apague o texto da caixa e não envie nada.

## Regras que não mudam

- Uma mensagem por chamada. Nunca mais de uma.
- Nunca mande para ninguém além do grupo escrito no alto desta skill.
- Nunca mande arquivo, foto ou áudio.
- Nunca leia, copie ou resuma outras mensagens ou outras conversas.
- Se o envio falhar, não tente de novo sozinho. Diga o que aconteceu.
- Apareceu algo inesperado (aviso na tela, pedido de login, tela diferente)? Pare e descreva o que está vendo.
