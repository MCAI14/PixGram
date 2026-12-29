# Pixpixelgram 📸

A rede social de fotos da **C_A Studios** — agora **real e partilhada entre aparelhos**.

- **Sessão real:** a mesma conta do C_A OS (Firebase Auth). Quem já tem conta C_A entra com ela; quem não tem cria conta (palavra-passe com 12+ caracteres) e escolhe um nome de utilizador único.
- **Perfil real:** nome de utilizador, nome a mostrar, emoji, bio e link, editáveis; cada perfil tem link partilhável `#/perfil/<utilizador>` e cada publicação `#/post/<id>`.
- **Publicações reais:** foto (comprimida no aparelho antes de enviar) ou fundo em gradiente + emoji, legenda e local. Aparecem no feed de toda a gente com sessão iniciada, em tempo real (Firestore).
- **Cenas reais:** gostos (um por pessoa, duplo clique na foto), comentários, seguir/deixar de seguir com contagens reais, guardar, stories de 24 h, notificações (gostos/comentários/seguidores/mensagens), mensagens diretas entre duas pessoas, pesquisa de pessoas/posts e denúncia de publicações (só o admin lê as denúncias e pode apagar posts/comentários).
- **Privacidade:** só quem tem sessão iniciada lê feed/perfis/posts. Mensagens só os dois participantes leem. Guardados são privados. Nada de posts/gostos falsos — os números são os reais.

## ⚠️ Passo obrigatório do Miguel (uma vez)

As coleções novas (`pixgramProfiles`, `pixgramPosts`, …) só funcionam depois de colar as regras novas no Firebase:

1. Firebase Console → projeto do C_A → **Firestore Database → Regras**.
2. Apagar tudo e colar o conteúdo completo de **`firestore-pixpixelgram.rules.txt`** (neste repo; 1435 linhas, substitui a versão de 1178 linhas).
3. **Publicar**.

Até lá, o servidor recusa contas/posts do Pixpixelgram (`permission-denied`) e a página avisa isso. O resto do C_A OS não muda.

Parte do ecossistema: [C_A OS](https://jeronymusanonymus.github.io/caoatrevido_os/) · Pixlet (pesquisa e loja) · [C_A Launcher](https://github.com/JeronymusAnonymus/C_A-Launcher). No C_A OS, a app **Pixpixelgram** abre em janela de app e `cao-pixpixelgram perfil <utilizador>` abre direto nesse perfil — a sessão fica guardada no perfil do browser.
