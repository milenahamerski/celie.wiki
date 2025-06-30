## Vídeo de Apresentação
[https://youtu.be/celie-imagem](https://youtu.be/wIUB1lBBzhI)

---

## Sobre a Feature

Esta funcionalidade permite que usuárias do sistema alterem sua foto de perfil, com:

- Avatar padrão ou personalizado
- Validação de extensão (`jpg`, `jpeg`, `png`, `webp`, `gif`)
- Validação de tamanho (máximo de 2MB)
- Visualização do avatar atual
- Mensagens de feedback via flash message (Bootstrap)
- Testes automatizados com Codeception

---
### PRs da Entrega  
- [Upload Imagem](https://github.com/milenahamerski/celie/pull/26)  
- [Upload Imagem - Testes](https://github.com/milenahamerski/celie/pull/28)

---

## Dados de Usuário

Para criar usuários de teste, execute os comandos abaixo:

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
