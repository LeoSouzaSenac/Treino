# **Trabalho – Sistema de Cadastro do Hemocentro (CRUD + MVC + TS + Front/Back Integrados + Segurança)**

Você foi contratado pelo Hemocentro da sua cidade para desenvolver um **sistema completo e seguro** de cadastro de doadores de sangue.
O sistema deve ser desenvolvido em **TypeScript**, seguir rigorosamente a arquitetura **MVC**, e possuir **frontend e backend integrados**, aplicando boas práticas de segurança.

O Hemocentro exige que o sistema seja robusto, organizado e seguro, evitando vazamento de dados sensíveis.

---

## **Requisitos Técnicos Gerais**

1. O sistema deve ser desenvolvido integralmente em **TypeScript**.
2. O backend deve seguir **estritamente** a arquitetura **MVC**:

   * **Models**: somente estrutura e regras de dados.
   * **Controllers**: somente regras de negócio.
   * **Views/Frontend**: interface e interações com o usuário.
   * **Routes**: apenas definição das rotas e direcionamento aos controllers.
   * Não pode haver lógica misturada entre camadas.
3. O frontend deve se comunicar com o backend via **requisições HTTP** (fetch/axios).
4. Todo o projeto deve ser modular, organizado e comentado.
5. Deve existir **CRUD completo** para doadores (criar, listar, atualizar, deletar).
6. A aplicação deve implementar **autenticação baseada em JWT**, obrigatória para acessar qualquer rota protegida.
7. O backend **não pode expor informações sensíveis no body**, incluindo:

   * Tokens
   * Credenciais de autenticação
   * Dados internos do servidor
     Dados do usuário básicos (nome, idade, peso etc.) podem ir no body normalmente.
8. Os tokens JWT devem ser enviados e validados via **cabeçalho Authorization: Bearer**.
9. O backend deve implementar validações e retornos padronizados, impedindo:

   * Cadastro incompleto
   * Dados fora do padrão
   * Tipos sanguíneos inválidos
10. O sistema deve impedir SQL Injection, NoSQL Injection ou manipulação indevida de parâmetros.
11. Logs não podem registrar informações sensíveis.

---

## **Regras de Negócio do Hemocentro**

O Hemocentro exige que o sistema gerencie doadores contendo obrigatoriamente:

* Nome
* Idade
* Peso
* Tipo sanguíneo
* Data da última doação

As regras a seguir são obrigatórias:

1. O doador deve ter **18 a 69 anos**.
2. O peso deve ser **≥ 50 kg**.
3. O tipo sanguíneo deve estar entre os tipos válidos:

   * A+, A-, B+, B-, AB+, AB-, O+, O-
4. A data da última doação deve estar no formato **dd/mm/aaaa**.
5. O backend não deve permitir cadastro com informações incompletas.

---

## **Funcionalidades Obrigatórias**

### **Cadastrar doador**

O frontend envia os dados ao backend, que valida e armazena.
A rota deve ser protegida por autenticação JWT.

### **Listar doadores**

Retorna todos os doadores cadastrados.
Rota protegida.

### **Buscar por tipo sanguíneo**

Retorna todos os doadores do tipo informado.
Rota protegida.

### **Buscar por data da última doação**

Retorna todos os doadores que doaram **antes** da data informada.
Rota protegida.

### **Atualizar dados do doador**

Permite corrigir dados previamente cadastrados.
Rota protegida.

### **Excluir doador**

Remove um doador do sistema.
Rota protegida.

---

## **Requisitos de Autenticação e Segurança**

1. O sistema deve possuir **uma área de login** que gera o JWT.
2. O token deve ser:

   * Criado no backend
   * Assinado com chave secreta segura
   * Enviado ao frontend **apenas após login**
3. O token **não deve ser enviado dentro do body** em nenhuma requisição.
4. O token deve ser enviado **somente em Authorization Header**.
5. Rotas sem token válido devem retornar **status adequado** (401/403).
6. O backend deve validar:

   * Estrutura de token
   * Assinatura
   * Expiração
7. Não pode haver **dados sensíveis expostos em respostas de erro**.
8. O código deve evitar:

   * Estruturas inseguras
   * Lógica duplicada
   * Acesso direto ao banco sem validação

---

## **Frontend Obrigatório**

O frontend deve:

1. Consumir todas as rotas do backend.
2. Exibir interface funcional com:

   * Tela de login
   * Tela de cadastro de doadores
   * Tela de listagem
   * Telas de busca
   * Tela de atualização
   * Tela de exclusão
3. Armazenar o JWT de forma segura (preferência: memória da aplicação).
4. Nunca armazenar o token em local inseguro (ex.: localStorage, se possível evitar).
5. Não exibir dados sensíveis na interface.

---

## **Backend Obrigatório**

O backend deve:

1. Implementar CRUD completo dentro da arquitetura MVC.
2. Expor apenas rotas necessárias.
3. Validar todos os dados recebidos.
4. Implementar middleware para validação JWT.
5. Usar nomes claros e organizados nas rotas.
6. Ter camadas totalmente separadas:

   * Model sem lógica de API
   * Controller sem lógica de visualização
   * Rotas sem lógica de negócio
