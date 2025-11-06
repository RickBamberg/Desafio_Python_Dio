Com certeza! Aqui está um `README.md` completo para o seu programa, formatado em Markdown:

```markdown
# Sistema Bancário Simplificado

Este é um sistema bancário simplificado desenvolvido em Python, que permite aos usuários realizar operações básicas como depósito, saque e visualização de extrato. Além disso, o sistema agora inclui funcionalidades para gerenciamento de usuários e suas contas correntes.

## Funcionalidades

O sistema oferece as seguintes opções no menu principal:

1.  **Depositar (`d`):** Permite ao usuário adicionar fundos à sua conta.
2.  **Sacar (`s`):** Permite ao usuário retirar fundos da sua conta, respeitando limites diários e de valor por saque.
3.  **Extrato (`e`):** Exibe todas as movimentações (depósitos e saques) e o saldo atual da conta.
4.  **Novo Usuário (`nu`):** Cadastra um novo usuário no sistema, com informações como nome, data de nascimento, CPF e endereço. O CPF é único para cada usuário.
5.  **Nova Conta (`nc`):** Cria uma nova conta corrente vinculada a um usuário existente através do seu CPF. As contas possuem um número sequencial e agência fixa (`0001`).
6.  **Listar Contas (`lc`):** Exibe todos os usuários cadastrados e as contas correntes associadas a eles.
7.  **Sair (`q`):** Encerra a aplicação.

## Estrutura do Projeto

O código é modularizado em funções para facilitar a organização e manutenção:

*   `depositar(saldo, valor, extrato)`: Lida com a lógica de depósito.
*   `sacar(saldo, valor, extrato, limite, numero_saques, limite_saques)`: Lida com a lógica de saque, incluindo validações de saldo, limite e número de saques.
*   `exibir_extrato(saldo, extrato)`: Mostra o histórico de transações e o saldo atual.
*   `filtrar_usuario(cpf, usuarios)`: Função auxiliar para buscar um usuário na lista pelo CPF.
*   `criar_usuario(usuarios)`: Gerencia o cadastro de novos usuários.
*   `criar_conta(agencia, numero_conta, usuarios, contas)`: Gerencia a criação de novas contas correntes.
*   `listar_contas(contas)`: Exibe uma lista de todas as contas cadastradas.
*   `main()`: Função principal que orquestra o fluxo do programa, incluindo o menu de interação e o gerenciamento das listas de `usuarios` e `contas`.

## Como Executar

1.  Salve o código em um arquivo Python (ex: `banco.py`).
2.  Abra um terminal ou prompt de comando.
3.  Navegue até o diretório onde você salvou o arquivo.
4.  Execute o programa com o comando:
    ```bash
    python banco.py
    ```

## Detalhes Técnicos

*   **Variáveis Globais (em `main()`):**
    *   `saldo`: Saldo atual da conta.
    *   `limite`: Limite máximo por saque (R$ 500.00).
    *   `extrato`: String que armazena o histórico de transações.
    *   `numero_saques`: Contador de saques realizados no dia.
    *   `LIMITE_SAQUES`: Número máximo de saques diários permitidos (3).
    *   `AGENCIA`: Número da agência fixo para todas as contas ("0001").
    *   `usuarios`: Uma lista de dicionários, onde cada dicionário representa um usuário.
        ```python
        # Exemplo de usuário
        {
            "nome": "João Silva",
            "data_nascimento": "01-01-1990",
            "cpf": "12345678900",
            "endereco": "Rua Exemplo, 123 - Centro - Cidade/SP"
        }
        ```
    *   `contas`: Uma lista de dicionários, onde cada dicionário representa uma conta corrente.
        ```python
        # Exemplo de conta
        {
            "agencia": "0001",
            "numero_conta": 1,
            "cpf": "12345678900"
        }
        ```
    *   `numero_conta`: Contador sequencial para atribuir números únicos às novas contas.

*   **Validações:**
    *   **Depósito:** Apenas valores positivos são aceitos.
    *   **Saque:** Verifica se há saldo suficiente, se o valor excede o limite por saque e se o número máximo de saques diários foi atingido. Apenas valores positivos são aceitos.
    *   **Criação de Usuário:** Verifica a unicidade do CPF.
    *   **Criação de Conta:** Assegura que a conta seja vinculada a um usuário existente.

## Exemplo de Uso

1.  Ao iniciar, o programa apresentará o menu.
2.  Você pode começar criando um novo usuário (`nu`).
3.  Em seguida, crie uma nova conta (`nc`) vinculando-a ao CPF do usuário que acabou de cadastrar.
4.  Depois disso, você pode realizar depósitos (`d`), saques (`s`) e verificar o extrato (`e`).
5.  A qualquer momento, pode listar todas as contas cadastradas (`lc`).

---

Este projeto serve como uma base para um sistema bancário mais complexo, demonstrando conceitos de modularização, gerenciamento de dados em listas de dicionários e interação com o usuário via terminal.
```
