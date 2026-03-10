# Desafio de Projeto - Sistema Bancário com Python (DIO)

Este repositório contém a solução para o desafio de projeto "Criando um Sistema Bancário com Python" da plataforma **Digital Innovation One (DIO)**.

O objetivo é implementar um sistema bancário simples, evoluindo de uma estrutura procedural para uma estrutura baseada em Orientação a Objetos (POO).

## 📋 Funcionalidades

O sistema implementa três operações essenciais:

1.  **Depósito**:
    *   Permite depositar valores positivos na conta bancária.
    *   Todos os depósitos são armazenados em um extrato.

2.  **Saque**:
    *   O sistema permite realizar até **3 saques diários**.
    *   O limite máximo por saque é de **R$ 500,00**.
    *   Verifica se há saldo suficiente antes de efetuar a operação.

3.  **Extrato**:
    *   Lista todas as transações (depósitos e saques) realizadas.
    *   Exibe o saldo atual da conta.
    *   Se não houver movimentações, exibe uma mensagem informando.

4.  **Gestão de Usuários e Contas**:
    *   Criação de novos usuários (clientes) com validação de CPF único.
    *   Criação de contas correntes vinculadas a usuários existentes.

## 🚀 Estrutura do Projeto

O projeto está dividido em duas etapas de evolução:

### 1. Versão Procedural (`Desafio.py`)
Esta versão utiliza funções, dicionários e listas para gerenciar o estado do sistema.
*   **Conceitos:** Funções (`def`), condicionais (`if/else`), laços (`while/for`), manipulação de strings.
*   **Lógica:** Todo o fluxo é controlado por um menu principal dentro de um loop infinito.

### 2. Versão Orientada a Objetos (`resolução.py`)
Esta versão refatora o código anterior utilizando classes e modelagem de dados mais robusta.
*   **Classes Principais:**
    *   `Cliente` e `PessoaFisica`: Representam o usuário.
    *   `Conta` e `ContaCorrente`: Representam a conta bancária e suas regras.
    *   `Historico`: Armazena o registro de transações.
    *   `Transacao` (Interface), `Saque` e `Deposito`: Implementam o padrão de projeto *Command* para as operações.
*   **Conceitos:** Herança, Polimorfismo, Classes Abstratas (`ABC`), Encapsulamento (Properties), Decoradores.

## 🛠️ Tecnologias Utilizadas

*   **Linguagem:** Python 3
*   **Bibliotecas:**
    *   `abc` (Abstract Base Classes)
    *   `datetime` (Manipulação de datas)
    *   `textwrap` (Formatação de texto no terminal)

## ▶️ Como Executar

Certifique-se de ter o Python instalado em sua máquina.

Para rodar a versão procedural (com menu interativo):

```bash
python Desafio.py
```

Para utilizar as classes da versão POO (exemplo de importação):

```python
from resolução import PessoaFisica, ContaCorrente, Deposito

cliente = PessoaFisica(nome="Breno", data_nascimento="01-01-2000", cpf="12345678900", endereco="Rua A")
conta = ContaCorrente.nova_conta(cliente=cliente, numero=1)

conta.depositar(100)
```

---
Desenvolvido como parte do bootcamp da DIO.