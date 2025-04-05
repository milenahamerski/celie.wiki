# Celie

### Vídeo de Apresentação  
[https://youtu.be/celie](https://youtu.be/S32oQNLjmCI)

---

## Tema do Sistema

**Celie** é um aplicativo pensado para mulheres que enfrentam situações de violência doméstica, oferecendo funcionalidades que aumentam a sensação de segurança e facilitam a comunicação rápida com contatos de confiança.  
O projeto nasceu da preocupação com o bem-estar e a proteção de mulheres em situação de vulnerabilidade, buscando unir tecnologia, empatia e prevenção.

O nome **Celie** é uma homenagem à protagonista do livro *A Cor Púrpura*, de Alice Walker — uma mulher que, apesar da dor e da violência, encontrou caminhos de superação, sororidade e reconstrução da própria identidade. Assim como Celie, o aplicativo simboliza resistência, cuidado e apoio entre mulheres.


---

## Funcionalidades do Sistema

### Área Comum 
Funcionalidades acessíveis a qualquer pessoa, sem necessidade de autenticação:

- Acessar dicas de segurança digital (ex: como proteger o celular de monitoramentos);
- Consultar ONGs, centros de apoio e links úteis para mulheres em situação de violência;
- Acessar informações sobre o funcionamento do botão SOS e da localização;
- Visualizar orientações discretas de uso seguro do aplicativo;
- Interface pensada para não levantar suspeitas (design discreto e intuitivo).

---

### Área Administrativa
Acessível apenas a usuários com perfil de administrador:

- Gerenciar cadastros de usuárias;
- Visualizar e administrar os contatos de emergência cadastrados;
- Acompanhar logs de uso do botão SOS (ex: quantidade de alertas enviados);
- Gerenciar e atualizar conteúdos informativos (ex: dicas de segurança);

---

### Área da Usuária 
Acessível às usuárias autenticadas no sistema:

- Cadastrar e gerenciar contatos de emergência;
- Ativar botão SOS para enviar alertas e localização em tempo real;
- Enviar mensagens automáticas via WhatsApp para os contatos de emergência;
- Compartilhar a própria localização com os contatos de confiança;
- Acessar dicas e conteúdos de segurança digital;
- Editar informações pessoais e preferências de contato.

---

## Impacto Esperado

O principal objetivo do **Celie** é oferecer uma rede de apoio digital segura, com funcionalidades acionáveis de forma rápida e discreta.  
Espera-se que o sistema:

- Reduza o tempo de resposta em situações de risco;
- Ajude mulheres a se sentirem mais seguras e amparadas;
- Sirva como uma ferramenta de apoio emocional e prático em momentos de crise.

---

## Requisitos Técnicos

O desenvolvimento do **Celie** será realizado com as seguintes tecnologias:

- Docker e Docker Compose  
- PHP (com PHPUnit para testes unitários)  
- Tailwind CSS  
- MySQL  
- AJAX  
- API de Mapa (OpenStreetMap ou Google Maps API)
- Evolution API (ou similar) para envio automático de mensagens via **WhatsApp**, integrado ao botão SOS

