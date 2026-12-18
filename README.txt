ART CUSTOM — CONTROLE DE PEDIDOS E PRODUÇÃO

SITE PUBLICADO
https://jorgelagrassi-dotcom.github.io/art-custom/

FIREBASE
Projeto: art-custom-88a2d
A aplicação já está configurada para esse projeto Firebase e funciona pela internet.
O domínio do GitHub Pages está autorizado no Firebase Authentication.

ACESSO
Não existe cadastro público. Crie usuários manualmente em Firebase Authentication.
Para conceder acesso ao sistema, crie no Firestore um documento admins/{UID_DO_USUARIO}; o UID é exibido no Firebase Authentication.
As regras do arquivo firestore.rules permitem os dados operacionais somente a usuários autenticados com documento de administrador.
Não publique credenciais de conta de serviço nem envie senhas por mensagem.

DADOS
- clients: clientes, com o número do monumento como ID único.
- products: produtos e preço padrão.
- orders: fichas, itens, produção e valores.
- payments: registros de recebimentos ligados aos pedidos.
- counters/orders: contador sequencial de fichas.
- admins: usuários autorizados.

INSTALAÇÃO NO CELULAR
1. Abra o endereço acima em Chrome (Android) ou Safari (iPhone).
2. Android: menu ⋮ > Instalar aplicativo ou Adicionar à tela inicial.
3. iPhone: botão Compartilhar > Adicionar à Tela de Início.
A conexão com a internet é necessária para usar o Firebase e acessar os dados.

PUBLICAÇÃO
O GitHub Pages publica a branch main na raiz do repositório art-custom.
O site usa HTTPS. Os ícones e o manifesto estão preparados para instalação como aplicativo web.



EDIÇÃO E EXCLUSÃO
Clientes: edição de dados e exclusão bloqueada quando há fichas vinculadas.
Produtos: edição de nome, valor e status; exclusão preserva os dados já registrados nas fichas.
Produção: edição de cliente, data, produtos, quantidades, valores, conclusão, condições e observações; exclusão pede confirmação e remove recebimentos vinculados.

