*Como eu criei minha Agent Skill do zero (do jeito mais fácil) 🚀*

Você não precisa escrever nada na mão. Eu fiz praticamente tudo guiado pela IA (usando o *Antigravity*):

*1. Separe a referência do que você quer automatizar*
Pode ser um print de um vídeo, um checklist, um PDF, um link ou só a sua ideia escrita mesmo (no meu caso, mandei o print de um vídeo com os 40 requisitos).

*2. Mande pro agente com o comando `/grill-me`*
Anexe a imagem/conteúdo, explique em 2 linhas o que você quer transformar em skill e coloque `/grill-me` no final.
Exemplo do que eu mandei:
> _"Encontrei esse conteúdo com 40 pontos para auditar sistemas. Quero transformar isso numa skill para encontrar falhas nos meus projetos. /grill-me"_

*3. Responda as perguntas que a IA fizer*
O `/grill-me` faz o agente te entrevistar uma pergunta por vez (com opções prontas e recomendação) para fechar o desenho antes de criar:
• o que a skill deve cobrir;
• quais regras/padrões seguir;
• se vai rodar scripts automáticos ou só ler o código;
• se ela só gera relatório ou também corrige;
• formato da saída e nome da skill.


*4. Deixe o agente criar e testar tudo sozinho*
Assim que você termina de responder, ele monta a estrutura completa (`SKILL.md`, arquivos de referência, script auxiliar se precisar), instala localmente no seu agente e já valida se está funcionando.

*5. Peça para publicar no GitHub + `skills.sh`*
Se você tiver o GitHub CLI (`gh`) logado no PC, é só pedir na mesma conversa:
> _"Cria um repositório público no GitHub com essa skill no padrão do skills.sh e já testa o npx skills add."_

Ele cria o `README.md`, a licença, sobe o repositório no GitHub e roda o `npx skills add seu-usuario/nome-do-repo` — e na primeira instalação o `skills.sh` já indexa automaticamente para você compartilhar com qualquer pessoa!

Guia