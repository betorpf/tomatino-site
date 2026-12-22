# Site do Tomatino

Site estático, sem etapa de build e sem JavaScript, para `https://tomatino.betorpf.com.br`.

- `index.html`: leva a `/privacidade/` e mostra os links dos três idiomas
- `privacidade/index.html`: política de privacidade em português. É a URL oficial, informada ao Google Play
- `en/privacy/index.html`: versão em inglês
- `es/privacidad/index.html`: versão em espanhol
- `assets/`: estilos, ícones, fontes e as licenças OFL das fontes

## Como publicar

O GitHub Pages publica a branch `main`, pasta `/ (root)`. Basta enviar o commit para `main`. O domínio está no arquivo `CNAME` e depende do registro CNAME `tomatino` → `betorpf.github.io` no Registro.br.

Ao mudar o texto, atualize os três idiomas e a data no topo de cada página.

## Quando revisar a política

- **Antes do lançamento:** comparar a seção "Permissões" com o manifesto final do app (`merged manifest` do build de release) e com o formulário Segurança dos dados da Play Console.
- **Antes do lançamento:** conferir se o nome do responsável é o da conta na Play Console. Se a conta for de organização, atualizar os três idiomas.
- **Na v1.1:** incluir exportação e importação de backup, CSV, etiquetas, registro de distrações e widget.
- **Sempre que entrar** um SDK, uma permissão ou uma chamada de rede nova.
- O e-mail `tomatino@betorpf.com.br` precisa estar ativo e recebendo mensagens.
