# Pixpixelgram 📸

**English:** Pixpixelgram is the C_A Studios photo social network — real accounts (the same C_A OS account), posts, likes, comments, follows, stories, notifications and direct messages shared across devices. The site is **English by default**; Portuguese browsers get Portuguese, and anyone can switch with the **PT | EN** toggle (or `?lang=en` / `?lang=pt`). The detailed notes below are in Portuguese.

A rede social de fotos da **C_A Studios** — agora **real e partilhada entre aparelhos**.

- **Sessão real:** a mesma conta do C_A OS (Firebase Auth). Quem já tem conta C_A entra com ela; quem não tem cria conta (palavra-passe com 12+ caracteres) e escolhe um nome de utilizador único.
- **Perfil real:** nome de utilizador, nome a mostrar, emoji, bio e link, editáveis; cada perfil tem link partilhável `#/perfil/<utilizador>` e cada publicação `#/post/<id>`.
- **Publicações reais:** foto (comprimida no aparelho antes de enviar) ou fundo em gradiente + emoji, legenda e local. Aparecem no feed de toda a gente com sessão iniciada, em tempo real (Firestore).
- **Cenas reais:** gostos (um por pessoa, duplo clique na foto), comentários, seguir/deixar de seguir com contagens reais, guardar, stories de 24 h, notificações (gostos/comentários/seguidores/mensagens), mensagens diretas entre duas pessoas, pesquisa de pessoas/posts e denúncia de publicações (só o admin lê as denúncias e pode apagar posts/comentários).
- **Privacidade:** só quem tem sessão iniciada lê feed/perfis/posts. Mensagens só os dois participantes leem. Guardados são privados. Nada de posts/gostos falsos — os números são os reais.
- **Mensagens = Mensagens C_A (29 dez 2026):** a conversa direta com cada pessoa é a mesma aqui e nas Mensagens C_A, em tempo real e em qualquer aparelho com a mesma conta (Realtime Database `chat/dm/<uidA_uidB>`, só os dois participantes). O histórico antigo `pixgramChats` continua visível, fundido na mesma conversa. Amigos C_A sem perfil PixPixelGram também aparecem nas Mensagens daqui. Grupos/canal geral são só das Mensagens C_A.
- **Perfis associados, não iguais:** no teu perfil podes associar (opt-in, desassociável) o @nick C_A e o username PixPixelGram — nome, foto e bio continuam independentes. Sem associar, ninguém vê que são da mesma pessoa.
- **Controlos:** bloquear e denunciar pessoas, e escolher quem te pode mandar mensagens novas (vale nos dois lados). Honesto: bloquear/privacidade são aplicados pelas apps; as regras atuais não apagam a caixa partilhada.

## ⚠️ Passo obrigatório do Miguel (uma vez)

As coleções novas (`pixgramProfiles`, `pixgramPosts`, …) só funcionam depois de colar as regras novas no Firebase (já coladas a 29 dez 2026; as mensagens unificadas não precisam de regras novas — só o distintivo público de perfis associados usa a coleção `profileLinks` das regras seguintes, preparadas em partes para o telemóvel):

1. Firebase Console → projeto do C_A → **Firestore Database → Regras**.
2. Apagar tudo e colar o conteúdo completo de **`firestore-pixpixelgram.rules.txt`** (neste repo; 1435 linhas, substitui a versão de 1178 linhas).
3. **Publicar**.

Até lá, o servidor recusa contas/posts do Pixpixelgram (`permission-denied`) e a página avisa isso. O resto do C_A OS não muda.

Parte do ecossistema: [C_A OS](https://jeronymusanonymus.github.io/caoatrevido_os/) · Pixlet (pesquisa e loja) · [C_A Launcher](https://github.com/JeronymusAnonymus/C_A-Launcher). No C_A OS, a app **Pixpixelgram** abre em janela de app e `cao-pixpixelgram perfil <utilizador>` abre direto nesse perfil — a sessão fica guardada no perfil do browser.

## PWA (31 dez 2026)

Instalável como app (manifest + service worker + botão "Instalar app" quando o browser o permite; no iPhone: Partilhar → Adicionar ao ecrã principal). Offline abre a shell/página offline; **nenhum dado privado é guardado em cache** — Firebase e pedidos de dados nunca são intercetados pelo service worker, só a shell estática do próprio site. Ícones SVG (o push por snapshot não leva binários PNG 192/512; se um browser antigo recusar instalar, é esse o limite).
