## **Projeto arquitetural**

## **Projeto de componentes**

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
