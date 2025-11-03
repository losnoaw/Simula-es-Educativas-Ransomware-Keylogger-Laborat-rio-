# Keylogger Educacional

Este projeto é um keylogger simples desenvolvido para fins educacionais e de estudos em segurança cibernética. Ele foi criado como parte de estudos acadêmicos para compreender como funcionam ferramentas de monitoramento de entrada.

## ⚠️ Aviso Legal

Este software foi desenvolvido APENAS para fins educacionais e de pesquisa. O uso deste tipo de software para monitorar pessoas sem seu consentimento expresso pode ser ilegal em sua jurisdição.

## 🔧 Funcionalidades

- Captura de teclas digitadas
- Envio automático de logs por email (usando SMTP/Gmail)
- Tratamento de teclas especiais (enter, espaço, backspace, etc.)
- Execução em background

## 📋 Requisitos

- Python 3.x
- Bibliotecas:
  - pynput
  - secure-smtplib

## 🚀 Instalação

1. Clone o repositório
2. Instale as dependências:
```bash
python -m pip install pynput secure-smtplib
```

## 💻 Uso (apenas para fins educacionais)

1. Configure as variáveis de email no arquivo `keylogger_email.py`:
   - EMAIL_ORIGEM
   - EMAIL_DESTINO
   - SENHA_EMAIL (recomendado usar variável de ambiente)

2. Execute o script:
```bash
python keylogger_email.py
```

3. Para parar o script, pressione Ctrl+C no terminal

## 🔒 Segurança

- Nunca compartilhe suas credenciais de email no código
- Use variáveis de ambiente para senhas
- Não execute em ambientes de produção
- Use apenas em ambientes controlados e com permissão

## 📚 Propósito Educacional

Este projeto serve para estudar:
- Manipulação de eventos de teclado em Python
- Comunicação SMTP
- Programação assíncrona com threads
- Boas práticas de segurança

## 🤝 Contribuição

Este é um projeto educacional. Sugestões de melhorias são bem-vindas, desde que mantenham o foco acadêmico.