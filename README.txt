ART CUSTOM — VERSÃO MOBILE + FIREBASE

CONTEÚDO
- index.html: interface responsiva, preparada para celular e computador.
- app.js: lógica da aplicação e integração Firebase.
- firestore.rules: regra inicial de acesso autenticado.
- manifest.webmanifest: metadados para instalação como PWA.
- README.txt: configuração.

CONFIGURAÇÃO DO FIREBASE
1. Crie um projeto Firebase exclusivo para ART CUSTOM.
2. No projeto, adicione um aplicativo Web e copie o objeto de configuração.
3. Abra app.js e substitua os valores em firebaseConfig:
   apiKey, authDomain, projectId, storageBucket, messagingSenderId e appId.
4. No Firebase Console > Authentication > Sign-in method, habilite Email/Password.
5. Em Authentication > Users, crie manualmente o usuário autorizado.
   Não habilite cadastro público.
6. Crie o banco Firestore.
7. Publique o conteúdo de firestore.rules em Firestore Database > Rules.
8. Hospede os quatro arquivos em um servidor HTTPS. Firebase Hosting é uma opção.
9. Abra o endereço HTTPS no celular. No menu do navegador, use "Adicionar à tela inicial"
   para instalar o atalho como aplicativo.

COLEÇÕES FIRESTORE
- clients: ID do documento = número do monumento. Isso impede dois clientes com o mesmo número.
- products: catálogo de produtos e preço padrão.
- orders: fichas, itens, valores negociados e status de produção.
- payments: recebimentos individuais com data, valor, forma, cliente e ficha.
- counters/orders: contador transacional de fichas.

REGRAS IMPORTANTES
- A numeração do monumento é a chave do documento do cliente, garantindo unicidade no banco.
- O número sequencial da ficha é atualizado por transação Firestore.
- O resumo distingue vendas pela data do pedido e recebimentos pela data do pagamento.
- O saldo em aberto é calculado considerando todos os pedidos não cancelados e todos os recebimentos.
- Itens são concluídos individualmente; a ficha só é arquivada quando todos estiverem concluídos.
- Os nomes e rótulos da interface ficam em caixa alta; e-mails e senhas mantêm seu formato original.

SEGURANÇA
As regras fornecidas permitem acesso apenas a usuários autenticados. É uma base para um sistema interno com um único perfil de acesso.
Antes de convidar outras pessoas, configure papéis e restrinja os dados financeiros para quem deve acessá-los.
A configuração do Firebase no app web identifica o projeto, mas não é senha administrativa. Nunca publique credenciais de service account.
Faça backup regular do Firestore.

LIMITAÇÕES / PRÓXIMAS MELHORIAS
- A versão inicial não inclui edição/exclusão de cliente ou produto, cancelamento de pedido na interface,
  exportação de relatórios ou ranking por cliente.
- A validação de saldo é feita na interface; para concorrência financeira rigorosa, implemente transação
  de recebimentos com validação no backend.
- Teste cadastro, pedido, conclusão e pagamento com dados fictícios antes de cadastrar dados reais.
- A aplicação usa Firebase SDK modular via CDN e precisa de conexão à internet.
