Esta wiki traz os principais pontos da execução dos cenários de testes dessa automação. A aplicação utilizada possui muitos endpoints, e no presente momento não são contemplados por ela. Foquei principlamente na automação do cadastro de usuários, para demonstrar como são utilizados os métodos HTTP, explorando cenários positivos e negativos.

Link do swagger da API utilizada https://serverest.dev/#/

Execução de todos os cenários via terminal.

<img width="713" height="250" alt="image" src="https://github.com/user-attachments/assets/eef7a2a5-e017-4d33-aca3-61b05ae1bad6" />

O **POSTusuarios.feature** contempla os cenário positivos e negativos mapeados para esse cadastro.

O print a seguir se refere a execução do cénario de cadastro.

<img width="880" height="424" alt="image" src="https://github.com/user-attachments/assets/d5d581f6-528a-4670-803a-f9aec98885d3" />

* Step "Given que eu preencha todos os campos para o cadastro de usuários"
Realiza o preenchimento do payload, passando os dados necessários para o cadastro.Como ponto relevante desse cenário, destacaria o preenchimento do campo email que utiliza uma função para gerar uma string randômica, isso é necessário, pois não podemos ter o cadastro de emails iguais.
<img width="668" height="265" alt="image" src="https://github.com/user-attachments/assets/62343e84-88a3-47c0-960a-d52c4ee2692b" />

* O step "eu envio uma requisição POST para o cadastro de usuários" 
Efetua o envio da requisição e armazena o ID do usuário e response gerado para utilização em outras validações. Esse step utiliza a função CadastrarUsuarios, esta função tem o cy.request, na segunda imagem adiciona é possivel ver a requisição. Eu separo os arquivos de requests em uma estrutura a parte do projeto, por questões de organização do projeto.
<img width="899" height="329" alt="image" src="https://github.com/user-attachments/assets/d5f07038-aa43-45e3-a075-fec6e9772dd3" />

<img width="937" height="279" alt="image" src="https://github.com/user-attachments/assets/dff502e4-c33b-4932-ae0f-6003b1bd4b56" />

* O step "Then o status será "<Status>" e a mensagem reportada será "<Mensagem>"" 
É um step generico desenvolvido para validar os retornos apresentados do response verificando a mensagem retornada e o status code.
<img width="739" height="192" alt="image" src="https://github.com/user-attachments/assets/5e3d59e5-5e7e-4e0d-91c7-0de8571eea55" />

**Os testes a seguir preenchem o escopo de testes negativos.**
A imagem abaixo exemplifica a execução do cenário.

<img width="873" height="394" alt="image" src="https://github.com/user-attachments/assets/1bbf82e2-f208-4253-a8f6-06f9acaa2e11" />

Cenários negativos criados para validação do POST usuario.
<img width="901" height="663" alt="image" src="https://github.com/user-attachments/assets/997764cd-3668-4a69-a1bd-02688606e398" />

Todos eles seguem o mesmo estilo de formato na automação. Como exemplo, o trecho de código abaixo em que eu imputo o campo no payload e obtenho o retorno de erro tratado pela API, utilizando um step genérico.

<img width="680" height="249" alt="image" src="https://github.com/user-attachments/assets/bdf55e73-72b5-4020-82ec-91bbc4ec364f" />

O **GETusuarios** valida a listagem de usuarios cadastrados. Como pontos principais desses cenários destararia os seguintes:

Validação dos filtros, a primeira imagem demonstra a execução do cenário e a segunda a estrutura do código 

<img width="869" height="371" alt="image" src="https://github.com/user-attachments/assets/cb885378-b39f-47e0-a6c1-276373569f73" />

Estrutura do código, a cada execução é passado um filtro novo para validação.

<img width="916" height="199" alt="image" src="https://github.com/user-attachments/assets/3b8a5951-54dd-41b6-ab9f-701994f7415f" />

Esse filtro é enviado para a rota e executado, conforme pode ser visto a seguir.

<img width="1045" height="258" alt="image" src="https://github.com/user-attachments/assets/c2b37e1d-a2c7-4827-9f80-04db4136ed2b" />

O get por ID do usuário possui a seguinte estrutura, os dois primeiros steps cadastram o usuário e depois é aplicado o filtro. Eu optei por efetuar um novo cadastro a cada execução, pois os registros da aplicação utilizada são deletados todos os dias.

<img width="859" height="535" alt="image" src="https://github.com/user-attachments/assets/e8e47e7f-15ba-4118-a142-02afdc3a4b7b" />

O **DELETEusuarios.feature** demonstra a exclusão de usuário. Para a implementação desse cenário utilizei a mesma ideia do cenário anterior, que o cadastro é feito e depois o delete é aplicado.

<img width="865" height="607" alt="image" src="https://github.com/user-attachments/assets/3b3434dd-b9d3-4b6f-963d-f1ca3de4c875" />

O **PUTusuarios.feature** valida a alteração dos usuários. Eu criei os cenários de testes para a seguinte regras "Não é permitido cadastrar usuário com email já utilizado. Caso não seja encontrado usuário com o ID informado é realizado novo cadastro ao invés de alteração."

<img width="862" height="624" alt="image" src="https://github.com/user-attachments/assets/c5881cf8-ff91-4294-ac0c-960e255fbb89" />





