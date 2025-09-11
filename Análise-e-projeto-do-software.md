## **Projeto arquitetural**
O sistema segue uma arquitetura em três camadas (apresentação, aplicação e dados), garantindo separação de responsabilidades e melhor manutenção. O front-end é responsável por exibir as perguntas e coletar as respostas do usuário. O back-end centraliza as regras de negócio, valida as respostas e calcula o score final, enquanto o banco de dados persiste usuários, perguntas, tentativas e resultados.
* Arquitetura em camadas: Apresentação (navegador), Aplicação/API (regras de negócio), Dados (BD).
* Tecnologias usadas: HTML/CSS/JS no front, golang no back, PostgreSQL no banco.
* Fluxo básico: Usuário acessa quiz → API envia perguntas → usuário responde → API calcula score e salva no banco → retorna resultado.
### Modelo de Domínio (entidades principais)
O sistema possui as entidades principais: Usuário, que realiza várias Tentativas; Pergunta, que possui várias Opções; e Resposta, que registra a escolha do usuário em uma tentativa. Esse modelo garante o vínculo entre usuários, perguntas, alternativas e pontuações.
* Usuário (id, nome, email, papel)
* Pergunta (id, texto, categoria, dificuldade)
* Opção (id, texto, correta?)
* Tentativa (id, usuário, data, score)
* Resposta (id, tentativa, pergunta, opção)  

Usuário --> Tentativa   
Pergunta --> Opção   
Tentativa --> Resposta   
Resposta --> Pergunta   
Resposta --> Opção   
### Regras de Negócio
O score é calculado pela razão entre acertos e total de questões. Cada tentativa corresponde a um conjunto de respostas. Apenas administradores podem cadastrar ou editar perguntas. Todo usuário recebe feedback ao final do quiz.
* Score = (respostas corretas ÷ total) × 100.
* Tentativa = um conjunto de respostas.
* Apenas administradores podem cadastrar perguntas.
* Usuário recebe feedback ao final do quiz.
### Fluxos principais
1.	Jogar:   
GET /quizzes/{id}/questions → cliente apresenta perguntas → usuário responde → POST /attempts com {pergunta, opção} → API valida, calcula score, salva tentativa → retorna score + feedback.
2.	Administrar perguntas:   
POST/PUT/DELETE /questions (ADMIN) → validação de pelo menos uma opção correta por pergunta → versionamento simples (opcional).
3.	Autenticar:   
POST /auth/login → retorna JWT → usado nos endpoints protegidos.

Diagrama UML da arquitetura:

<img width="700" height="490" alt="arq-convertido-de-jpg" src="https://github.com/user-attachments/assets/d174dcea-c7aa-48fa-8bd9-9311e122985b" />

## **Projeto de componentes**
A API foi estruturada em controladores, serviços e repositórios, organizando cada parte da lógica. O QuizController expõe endpoints para iniciar e responder quizzes, enquanto o AuthController gerencia login e tokens JWT. O AdminModule é reservado a administradores e cuida do cadastro e edição de perguntas. No núcleo, o QuizService aplica regras de embaralhamento e seleção, e o ScoreService avalia as respostas e calcula o score.Para acesso ao banco, os repositórios (QuestionRepository e AttemptRepository) realizam operações de persistência de dados. Essa divisão facilita os testes e reduz o acoplamento entre as partes do sistema.
* Quis_Controller: recebe requisições do usuário.
* Quis_Service: regras do quiz e cálculo de score.
* Question_Repository: gerencia perguntas no BD.
* Attempt_Repository: grava tentativas e pontuação.
* Admin_Module: CRUD de perguntas (do administrador).

Diagrama UML de componentes:   

<img width="800" height="400" alt="WhatsApp Image 2025-09-10 at 21 44 16-convertido-de-jpeg" src="https://github.com/user-attachments/assets/d2d53631-75c8-49f0-826f-2331acbb5de5" />


## **Propriedades e princípios de projeto**
O sistema aplica diversos princípios de engenharia de software e boas práticas de projeto:
### Modularidade
O código está dividido em múltiplos arquivos de responsabilidade clara:

* main.go → inicialização do servidor e rotas.

* user.go → autenticação e gerenciamento de usuários.

* quest.go → manipulação de questões.

* util.go → funções auxiliares de resposta.

Isso favorece alta coesão dentro dos módulos e baixo acoplamento entre eles.   

Exemplo de modularidade (arquivo util.go):   

<img width="625" height="128" alt="image" src="https://github.com/user-attachments/assets/34ffa533-5c76-44ff-a9e5-03c13b0c314b" />   

Essa função é genérica, podendo ser usada em todas as rotas, evitando duplicação de código.

### Separação de responsabilidades (SoC – Separation of Concerns)
Cada função faz apenas uma tarefa:

* registrar → cadastra um usuário.

* login → autentica o usuário e gera token.

* buscarQuestaoId → retorna uma questão.

* responderQuestaoId → processa a resposta do usuário.

Isso facilita manutenção e testes unitários.

Exemplo (arquivo quest.go):   

func responderQuestaoId(w http.ResponseWriter, r *http.Request) {   
    // Valida entrada   
    // Busca resposta no banco   
    // Atualiza estatísticas do usuário   
    // Retorna feedback   
}
### Encapsulamento e Abstração
O acesso ao banco está encapsulado em OpenConn(), centralizando a lógica de conexão:   

<img width="325" height="225" alt="image" src="https://github.com/user-attachments/assets/46ac21dd-6481-461d-99c1-6896014a1699" />   

Isso evita repetição e facilita alteração do mecanismo de conexão futuramente.

### Tratamento de erros robusto
Cada rota retorna mensagens padronizadas em JSON usando enviarErrorJson. Além disso, logs de erro são armazenados em server.log, ajudando na manutenção.   

Exemplo (arquivo quest.go):

<img width="467" height="200" alt="image" src="https://github.com/user-attachments/assets/bbbe644c-0bec-452f-951a-62e29f3436e0" />

### Segurança
As senhas são armazenadas com hash (bcrypt), a autenticação usa tokens PASETO (mais seguro que JWT) e o uso de placeholders (?) em queries SQL evita injeção de SQL.

Exemplo (arquivo user.go):

<img width="699" height="125" alt="image" src="https://github.com/user-attachments/assets/4e667f18-c6fd-45ae-b1dd-a9f4074f58ea" />

## **Métricas do código-fonte**
Foram consideradas as métricas de tamanho, coesão, acoplamento e complexidade.
### Tamanho
Arquivos:
* main.go: ~120 linhas

* user.go: ~250 linhas

* quest.go: ~150 linhas

* util.go: ~40 linhas   

Total aproximado: 560 linhas de código.

### Coesão
Cada arquivo tem funções diretamente relacionadas ao seu domínio:

* user.go → tudo sobre usuário.

* quest.go → tudo sobre questões.

Isso indica alta coesão.

### Acoplamento
O acoplamento entre módulos é baixo:

* main.go apenas chama funções dos outros pacotes.

* Dependência entre arquivos ocorre via funções públicas (OpenConn, enviarErrorJson).

O sistema depende de bibliotecas externas (paseto, bcrypt, mysql driver), mas de forma justificada.

### Complexidade Ciclomática
Calculada pela quantidade de estruturas condicionais (if/else, switch, loops).

Exemplos:
* responderQuestaoId → ~7 desvios lógicos (validação de ID, token, JSON, usuário, existência de questão, acerto/erro).

* login → ~6 desvios lógicos.

Em geral, as funções têm complexidade baixa a média (5–10), aceitável para APIs REST.
