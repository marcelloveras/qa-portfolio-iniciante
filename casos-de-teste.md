# Casos de teste — Login

**Aplicação:** SauceDemo  
**Funcionalidade:** Login  
**Tipo:** Teste funcional manual

| ID | Cenário | Pré-condição | Passos | Resultado esperado |
|---|---|---|---|---|
| CT-LOGIN-001 | Login com credenciais válidas | Estar na tela de login | Informar usuário `standard_user`; informar a senha pública de demonstração; clicar em Login | Usuário acessa a página de produtos |
| CT-LOGIN-002 | Login com senha incorreta | Estar na tela de login | Informar `standard_user`; digitar uma senha incorreta; clicar em Login | Acesso não é permitido e uma mensagem de erro é exibida |
| CT-LOGIN-003 | Login com usuário incorreto | Estar na tela de login | Informar um usuário inexistente; informar a senha de demonstração; clicar em Login | Acesso não é permitido e uma mensagem de erro é exibida |
| CT-LOGIN-004 | Envio com campos vazios | Estar na tela de login | Deixar usuário e senha vazios; clicar em Login | Acesso não é permitido e a aplicação informa o campo obrigatório |
| CT-LOGIN-005 | Usuário preenchido e senha vazia | Estar na tela de login | Informar `standard_user`; deixar senha vazia; clicar em Login | Acesso não é permitido e a aplicação informa a senha obrigatória |
| CT-LOGIN-006 | Usuário vazio e senha preenchida | Estar na tela de login | Deixar usuário vazio; preencher a senha de demonstração; clicar em Login | Acesso não é permitido e a aplicação informa o usuário obrigatório |
| CT-LOGIN-007 | Remover mensagem de erro | Ter provocado uma mensagem de erro | Fechar a mensagem de erro, se houver controle para isso | A mensagem é removida sem quebrar a tela |
| CT-LOGIN-008 | Navegação por teclado | Estar na tela de login | Usar Tab para percorrer os campos e controles; preencher e enviar usando teclado | A ordem de foco é lógica e os controles podem ser acionados pelo teclado |

## Orientações
- Execute os casos na ordem apresentada.
- Registre o resultado real, sem presumir que será igual ao esperado.
- Se o comportamento observado divergir do esperado, repita o teste e documente evidências.
- Não registre como bug uma diferença que seja comportamento intencional ou limitação conhecida da aplicação sem antes investigar.
