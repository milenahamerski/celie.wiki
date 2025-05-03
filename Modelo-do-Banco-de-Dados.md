# Modelagem do Banco de Dados – Celie

**Vídeo de Apresentação**  
[https://youtu.be/celie-modelagem](https://youtu.be/d_GUhz0FP7E)

---

## Visão Geral

A modelagem do banco de dados do sistema **Celie** foi estruturada para atender às necessidades de segurança, rastreabilidade e gestão de conteúdo voltados ao apoio de mulheres em situação de vulnerabilidade.

Segue abaixo a imagem da modelagem:

![Modelagem do Sistema](https://github.com/milenahamerski/celie/blob/main/modelagem_sistema.png?raw=true)

---

## Relacionamentos

- `Usuária` 1:N `Contatos de Emergência`  
- `Usuária` 1:N `Chamadas SOS`  
- `Chamadas SOS` N:N `Contatos de Emergência`  
- `Administrador` 1:N `Conteúdos e Dicas`

---

## Sobre os Campos

A modelagem contempla diversos tipos de campos utilizados nas diferentes funcionalidades:

- Texto, email, senha, data: usados no cadastro de usuárias, contatos e chamadas  
- Select, radio, checkbox: aplicados em preferências e tipos de conteúdo  
- Upload de arquivos: em imagem de perfil das usuárias e postagens informativas
