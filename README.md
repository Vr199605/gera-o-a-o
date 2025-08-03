# Geração Vila - App de Inscrição para Evento da Juventude

Este é um aplicativo web desenvolvido com Streamlit para a **Geração Vila**, grupo de jovens da Baixada Fluminense. O app permite:

- Visualizar informações do grupo e próximos eventos
- Fazer inscrição para o Retiro de Carnaval 2026
- Enviar as inscrições automaticamente por e-mail em formato de planilha Excel
- Receber confirmação da inscrição no app
- Baixar a planilha da inscrição localmente

---

## Funcionalidades principais

- Navegação simples com menu lateral (Início, Eventos, Sugestões, Quem Somos)
- Formulário de inscrição com validação de dados
- Geração dinâmica e estilizada de planilha Excel (.xlsx) com as informações do participante
- Envio automático da planilha para o e-mail do coordenador (via SMTP Gmail)
- Design responsivo e estilizado com CSS inline para uma apresentação profissional

---

## Como rodar o projeto

1. Clone este repositório:

```bash
git clone https://github.com/seu_usuario/geracao-vila.git
cd geracao-vila
```

2. Instale as dependências:

```bash
pip install streamlit pillow pandas xlsxwriter
```

3. Atualize o arquivo `main.py` com seu e-mail e senha de app do Gmail:

```python
EMAIL_REMETENTE = "seu_email@gmail.com"
EMAIL_SENHA_APP = "sua_senha_de_app_aqui"
EMAIL_DESTINO = "victormoreiraicnv@gmail.com"
```

4. Execute o app:

```bash
streamlit run main.py
```

---

## Configurando o Gmail para envio de e-mails

Para o envio funcionar, você precisa:

- Ativar a verificação em duas etapas no Gmail
- Criar uma senha de app para uso no script

Mais detalhes em: https://support.google.com/accounts/answer/185833

---

## Imagem do evento

A imagem `retiro.jpeg` deve estar na mesma pasta do script para ser exibida corretamente.

---

## Contato

Desenvolvido por [Seu Nome] - para o projeto Geração Vila  
E-mail de contato: seu_email@gmail.com

---

## Licença

Este projeto está licenciado sob a licença MIT - veja o arquivo LICENSE para detalhes.
