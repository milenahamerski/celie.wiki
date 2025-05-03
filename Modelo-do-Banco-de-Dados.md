
**Vídeo de Apresentacao**  
[https://youtu.be/celie-modelagem](https://youtu.be/d_GUhz0FP7E)

---

## Visão Geral

Segue abaixo a imagem da modelagem:

![Modelagem do Sistema](https://github.com/milenahamerski/celie/blob/main/modelagem_sistema.png?raw=true)

## Relacionamentos

- `Usuária` **1:N** `Contatos de Emergência`  
- `Usuária` **1:N** `Chamadas SOS`  
- `Chamadas SOS` **N:N** `Contatos de Emergência`  
- `Administrador` **1:N** `Conteúdos e Dicas`

## Sobre os Campos

A modelagem utiliza diferentes tipos de campos:

- **Texto, email, senha, data**: em cadastros de usuárias e contatos  
- **Select, radio, checkbox**: para seleções e preferências do sistema  
- **Upload de arquivos**: em imagem de perfil e posts de conteudos

---
