# Solidity Learning

Repositório de estudos de Solidity e desenvolvimento de smart contracts para Ethereum. 
O projeto contém um primeiro contrato de exemplo, `Helloworld`, e uma
configuração inicial do Truffle para compilação e desenvolvimento local.

## Sobre o projeto

O contrato de exemplo está em
[`browser/workspace/first_project/contracts/HelloWorld.sol`](browser/workspace/first_project/contracts/HelloWorld.sol).
Ele guarda a mensagem `"Hello World!!"` em uma variável privada e disponibiliza
a função `getHelloMessage()` para consultá-la.

Como a função é marcada como `view`, ela apenas lê o estado do contrato. Em uma
chamada de leitura, não é necessário enviar uma transação nem pagar gas.

## Tecnologias

- [Solidity](https://soliditylang.org/)
- [Truffle](https://trufflesuite.com/)
- [Ethereum](https://ethereum.org/)

A configuração do projeto seleciona o compilador Solidity `0.8.20` e define uma
rede de desenvolvimento local em `127.0.0.1:8545`.

## Estrutura

```text
Solidity_learning/
├── README.md
└── browser/
    └── workspace/
        └── first_project/
            ├── contracts/
            │   └── HelloWorld.sol
            ├── migrations/
            ├── test/
            └── truffle-config.js
```

As pastas `migrations/` e `test/` ainda não contêm scripts ou testes. Os
diretórios `bin/contracts/` e `build/contracts/` contêm artefatos gerados pela
compilação.

## Como compilar

1. Instale o Node.js e disponibilize o Truffle no ambiente.
2. No terminal, acesse a pasta do projeto Truffle:

   ```powershell
   cd browser\workspace\first_project
   ```

3. Compile os contratos:

   ```powershell
   truffle compile
   ```

Para executar ou testar o projeto em uma rede local, inicie também um nó
Ethereum compatível com Ganache na porta `8545`. A configuração atual aponta
para `127.0.0.1:8545`.

> **Estado atual:** este repositório está em fase de aprendizado. Ainda não há
> scripts de migração, testes automatizados ou interface de usuário.

## Próximos passos

- Criar uma migration para implantar o contrato.
- Adicionar testes para `getHelloMessage()`.
- Experimentar novos contratos e interações com uma rede local.
