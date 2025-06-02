
## Vídeo de Apresentação
[https://youtu.be/celie-crud](https://youtu.be/VgfkNjbDLHw)

---

## Informações da Entrega

### Sobre  
Este módulo trata da gestão de contatos na aplicação, incluindo:

- Listagem de contatos vinculados ao usuário atual

- Criação de novos contatos com validação dos dados

- Edição de informações

- Exclusão segura de contatos, garantindo que só contatos do usuário possam ser removidos

- Mensagens de feedback claras para sucesso e erros nas operações

- Redirecionamentos adequados após cada ação para melhorar a experiência do usuário

- Testes automatizados para garantir a integridade e funcionamento correto do CRUD

---

### PRs da Entrega  
- [CRUD - Create](https://github.com/milenahamerski/celie/pull/18)  
- [CRUD - Read](https://github.com/milenahamerski/celie/pull/19)
- [CRUD - Delete](https://github.com/milenahamerski/celie/pull/20)
- [CRUD - Update](https://github.com/milenahamerski/celie/pull/21)
- [Layout e Testes](https://github.com/milenahamerski/celie/pull/23)
---

## Dados de Usuários

Para facilitar os testes, foi criado um *populate* com dois usuários: administrador e membro.

### Como Popular o Banco de Dados
```bash
./run db:reset  
./run db:populate
```
### Dados de Login - Admin

```bash
Email: admin1@example.com
```
```bash
Senha: 123456
```

### Dados de Login - Member

```bash
Email: user1@example.com
```
```bash
Senha: 123456
```

### Testes
```bash
./run test
./run phpcs
./run test:browser
```