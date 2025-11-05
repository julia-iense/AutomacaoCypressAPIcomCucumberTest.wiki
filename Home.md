Explicação dos principais pontos da execução dos cenários de testes dessa automação:

Execução de todos os cenários via terminal.

<img width="713" height="250" alt="image" src="https://github.com/user-attachments/assets/eef7a2a5-e017-4d33-aca3-61b05ae1bad6" />

O **POSTusuarios.feature** contempla os cenário positivos e negativos mapeados para esse cadastro.
O print a seguir se refere a execução do cénario de cadastro.
* Step "Given que eu preencha todos os campos para o cadastro de usuários"
Realiza o preenchimento do payload, passando os dados necessários para o cadastro, nessa 

* O step "eu envio uma requisição POST para o cadastro de usuários" 
Efetua o envio da requisição e armazena o ID do usuário para utilização em outros cenários.

* O step "Then o status será "<Status>" e a mensagem reportada será "<Mensagem>"" 
É um step generico desenvolvido para validar os retornos de sucesso verificando a mensagem retornada e o status code.
<img width="880" height="424" alt="image" src="https://github.com/user-attachments/assets/d5d581f6-528a-4670-803a-f9aec98885d3" />





