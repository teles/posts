O Orkut tinha depoimentos: um amigo escrevia algo legal sobre você, e aquilo só aparecia no perfil depois que você aceitava. Então a gente usava para mandar mensagem secreta. Começava com "não aceita!" e depois vinha a fofoca.

Fiz o **[Gitkut](https://gitkut.com)** com saudade disso. Você entra com a conta do GitHub e ganha uma página como as de 2004, com humor do dia, recados, depoimentos e amigos. É gratuito e de código aberto (MIT).

O lema é **"feito para divertir, não para viciar"**: se um recurso só funciona prendendo você na tela, ele não entra.

![Página inicial do Gitkut: Seu GitHub, mas em 2004. Feito para divertir, não para viciar.](https://raw.githubusercontent.com/teles/posts/main/gitkut-tabnews/inicio.png)

## O perfil

Foto, repositórios e números vêm do GitHub. O humor, a bio e a escolha dos repositórios em destaque são seus.

![Um perfil no Gitkut, com humor, elogios, repositórios em destaque, depoimentos e amigos](https://raw.githubusercontent.com/teles/posts/main/gitkut-tabnews/perfil.png)

_Nas imagens, os amigos são o Octocat e os robôs do GitHub, e as mensagens são inventadas._

Repare nas carinhas, nos cubos de gelo e nos corações. Seus amigos podem dizer se você é confiável, legal e se tem **código sexy**. O elogio é para o código.

## Recados

Do mais novo para o mais antigo. O algoritmo é só esse.

![Página de recados, com mensagens do Hubot, do Dependabot e do Octocat](https://raw.githubusercontent.com/teles/posts/main/gitkut-tabnews/recados.png)

Você escolhe se qualquer pessoa logada pode escrever ou só os amigos. Não tem e-mail nem push: só um contador do que chegou desde a última visita.

## Depoimentos, com "não aceita!" e tudo

![Um depoimento esperando resposta: "NÃO ACEITA! Você ficou sabendo quem deu push direto na main?"](https://raw.githubusercontent.com/teles/posts/main/gitkut-tabnews/depoimentos.png)

Enquanto você não aceita, só você e quem escreveu podem ler. E, como todo mundo já aceitou um desses sem querer, o botão pede confirmação.

Para quem trava na página em branco, há cinco perguntas que puxam pela memória. Elas perguntam, mas não escrevem por você, e não tem IA no meio.

![A primeira das cinco perguntas: de onde você conhece o Hubot?](https://raw.githubusercontent.com/teles/posts/main/gitkut-tabnews/escrever-depoimento.png)

## Amigos

A amizade precisa do sim dos dois lados. As sugestões vêm só de quem você segue, ou de quem segue você, no GitHub, e cada uma diz por que está ali.

![Página de amigos, com um pedido, o formulário de convite e as sugestões vindas do GitHub](https://raw.githubusercontent.com/teles/posts/main/gitkut-tabnews/amigos.png)

## Seus recados no README do GitHub

Você escolhe até três recados, e eles viram um cartão em SVG para o README do seu perfil:

![Cartão com três recados para usar no README](https://raw.githubusercontent.com/teles/posts/main/gitkut-tabnews/cartao-readme.png)

```md
[![Meus recados no Gitkut](https://api.gitkut.com/api/profiles/SEU_USUARIO/badge-scraps.svg?lang=pt-BR)](https://gitkut.com/SEU_USUARIO/scrapbook)
```

## Como é feito

O site é Nuxt no Cloudflare Pages, e a API é Hono em um Worker, com banco D1. Algumas decisões que talvez interessem:

- **Login sem pedir permissão.** O OAuth não pede nenhum escopo, então o Gitkut só vê o que já é público. O token é usado uma vez, para saber quem entrou, e revogado em seguida.
- **O id é a identidade, não o username.** No GitHub, um username pode passar para outra pessoa quando o dono muda de nome. O id numérico da conta não.
- **README é dado, não HTML.** O README de um repositório público chamado `.gitkut` aparece na sua página. A API o transforma em uma árvore com uma lista fechada de elementos, e o site nunca renderiza a marcação que alguém escreveu.
- **Recusar em silêncio dá trabalho.** Quem foi recusado continua vendo "esperando". Se bastasse apagar o registro, reenviar desfaria o "não". Por isso a recusa fica guardada separadamente e vale também para o que a pessoa mandar de novo.

## Feito para divertir, não para viciar

Por isso o Gitkut não tem feed infinito, ranking, anúncio, contador de visitas nem script de terceiros. Se você resolver tudo em cinco minutos, ótimo.

Também não tenho todas as respostas. Hoje ele roda no plano gratuito da Cloudflare, e ainda não sei como pagar a conta se crescer. Escrevi mais sobre o porquê do projeto [no blog](https://gitkut.com/blog/why-gitkut?lang=pt-BR).

## Bora?

- Crie a sua página: https://gitkut.com
- Me adicione: https://gitkut.com/teles
- Veja o código: https://github.com/teles/gitkut

Queria saber de você: **do que mais sente falta no Orkut, e o que deveria ter ficado em 2004?**

_O Gitkut é um projeto independente, sem vínculo com o Orkut, o Google ou o GitHub._
