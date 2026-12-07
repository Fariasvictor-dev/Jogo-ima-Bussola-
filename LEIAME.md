# Perdido sem GPS – avaliação da aula "Bússola Caseira"
Arquivos: index.html (painel/projetor com QR Code), jogo.html (aluno), config.js (credenciais Firebase).

1. Firebase Console → criar projeto → Realtime Database → criar banco (modo de teste).
2. Em Configurações do projeto → Seus apps → app Web → copie o firebaseConfig para config.js.
3. Suba os 3 arquivos num repositório no GitHub → Settings → Pages → branch main, pasta /root.
4. Em aula: abra https://SEU-USUARIO.github.io/SEU-REPO/ no projetor. Os alunos leem o QR Code.
Obs.: o modo de teste do Firebase expira em 30 dias; renove as regras antes da aula se necessário.

Perfis dos alunos: edite a lista ALUNOS em config.js (id, nome, emoji, cor). Cada aluno escolhe o seu personagem na tela inicial; o painel mostra todos, inclusive quem ainda não entrou.

Imagem do professor: professor.jpg (suba junto com os demais arquivos; é usada nos diálogos).


Como usar em aula:
1. Abra index.html no projetor (painel do professor). Os alunos leem o QR Code, escolhem o personagem e entram na sala de espera.
2. As fotos dos alunos que entram aparecem no painel. Quando todos estiverem na sala, clique em "INICIAR JOGO": o jogo começa para todos ao mesmo tempo.
3. Durante o jogo o painel mostra a colocação em tempo real. "Encerrar atividade" para todos; "Nova rodada" limpa tudo e volta à sala de espera.
