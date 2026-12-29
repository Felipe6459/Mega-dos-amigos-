# Mega dos Amigos

Aplicação web estática para o jogo recreativo entre amigos.

## Recursos
- Cadastro e login por e-mail e senha (Supabase Auth).
- Cada participante escolhe até 5 jogos.
- Cada jogo tem exatamente 6 dezenas distintas entre 01 e 60.
- Os jogos ficam salvos por participante.
- Participantes autenticados veem os nomes e jogos de todos.

## Publicar no GitHub Pages
1. Envie `index.html` e este `README.md` para a raiz da branch `main`.
2. No GitHub, abra **Settings → Pages**.
3. Em **Build and deployment**, selecione **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
4. O endereço esperado será `https://felipe6459.github.io/Mega-dos-amigos-/`.

## Supabase
O front-end está configurado para o projeto independente `yjesnwwwmarlgkiwxkxt`.
A chave usada é uma chave pública (publishable/anon), própria para uso no navegador. A segurança dos dados depende das políticas RLS já configuradas no banco.
No painel Supabase, em **Authentication → URL Configuration**, depois de publicar, adicione o endereço do GitHub Pages em **Site URL** e **Redirect URLs**.

## Importante
- Não coloque `service_role` ou qualquer chave secreta neste arquivo.
- O repositório deve permanecer separado dos projetos GestorPro e Resolve Palmeira.
- A confirmação de e-mail pode estar habilitada no Supabase; nesse caso, o participante confirma o endereço antes do primeiro login.
