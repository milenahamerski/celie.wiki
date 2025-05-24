
## Vídeo de Apresentação
[https://youtu.be/celie-autenticacao](https://youtu.be/VgfkNjbDLHw)

---

## Informações da Entrega

### Sobre  
Este módulo trata da autenticação de usuários na aplicação **Celie**, incluindo:  
- Página de login  
- Áreas restritas para administradoras e usuárias  
- Mensagens de feedback ao usuário  
- Redirecionamento condicional com base no tipo de usuário  
- Testes automatizados

---

### PRs da Entrega  
- [Login e testes de membro e admin](https://github.com/milenahamerski/celie/pull/9)  
- [Autenticação de membro e admin](https://github.com/milenahamerski/celie/pull/10)
- [Estilizacao de layout](https://github.com/milenahamerski/celie/pull/11)
- [Testes no Browser](https://github.com/milenahamerski/celie/pull/13)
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