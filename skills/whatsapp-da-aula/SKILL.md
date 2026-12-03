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

## 2. Prepare o computador (só na primeira vez)

Confira o que já está pronto e deixe o resto ligado, para esta aula e para as próximas. Instalar extensão e dar permissão no sistema exige o clique do aluno: o Chrome e o sistema não deixam nenhum programa fazer isso por ele. Por isso você abre a página certa, diz exatamente onde clicar, espera ele dizer "pronto" e confere. Um item por vez.

**a) O Chrome.** Confira se o Google Chrome está instalado (no Mac: `open -Ra "Google Chrome"`; no Windows: procure `chrome.exe` em Program Files). Se não estiver, abra https://www.google.com/chrome/ e peça que ele baixe e instale. Espere o "pronto".

**b) A extensão Claude in Chrome.** Se as ferramentas `mcp__claude-in-chrome__` já existem nesta sessão, pule. Se não, abra no Chrome a página https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn (no Mac: `open -a "Google Chrome" <link>`; no Windows: `start chrome <link>`) e diga: "Clique em Usar no Chrome (ou Adicionar ao Chrome), confirme, entre com a MESMA conta do Claude deste app, e fixe a extensão no ícone do quebra-cabeça. Me diga pronto." Depois do pronto, tente usar a extensão. Se as ferramentas ainda não aparecerem nesta conversa, diga: "A extensão está instalada. Abra uma conversa nova e chame /whatsapp-da-aula de novo." E pare.

**c) O uso do computador (obrigatório, mesmo que a extensão já funcione).** Todo aluno da mentoria deixa o uso do computador ligado: ele serve para esta skill e para as próximas aulas. Diga ao aluno: "Agora vamos ligar o uso do computador. No app Claude, abra as Configurações, procure Este computador (ou Recursos) e ative Usar o computador." No Mac, abra também os dois painéis de permissão, um de cada vez, e peça que ele ligue o Claude em cada um:
- `open "x-apple.systempreferences:com.apple.preference.security?Privacy_Accessibility"` (Acessibilidade)
- `open "x-apple.systempreferences:com.apple.preference.security?Privacy_ScreenCapture"` (Gravação de Tela)

No Windows não há permissão extra. Espere o "pronto" de cada passo. Se ele não conseguir achar a opção, mostre a tela e ajude; não siga para o envio sem este item ligado.

Nunca mude configuração do sistema por comando, nunca instale nada fora destes três itens e nunca peça senha.

**Qual caminho usar agora:** o Claude in Chrome, se ele funciona nesta sessão. Se não, o uso do computador, só na janela do Chrome com o WhatsApp Web, sem mexer em nenhum outro aplicativo. Se nenhum dos dois funcionar depois da preparação, pare e diga o que faltou.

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
