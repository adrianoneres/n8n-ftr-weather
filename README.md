# FTR n8n Weather

## Instruções para execução

- Copie o arquivo `env.example` para o mesmo diretório e renomeie para `.env`, preencha as variáveis com os valores correspondentes.
- No `docker-compose.yml`, edite o valor do `NGROK_AUTHTOKEN` com seu token do ngrok. Altere também a url `yourdomain.ngrok-free.dev` para a sua URL correspondente.
- Na raiz do diretório, execute o comando `docker compose up -d` para iniciar o projeto.
- Acesse sua URL do ngrok previamente configurada para ter acesso ao painel do n8n. Cadastre seu usuário principal e faça o login.
- Importe o arquivo `workflow-chatbot-telegram.json`.
- Garanta que as credenciais estejam criadas. No campo valor de cada credencial, inserir o placeholder para a variável de ambiente da seguinte forma:
    - `{{$env.OPENWEATHER_API_KEY}}` para o OpenWeather.
    - `{{$env.TELEGRAM_BOT_TOKEN}}` para o Telegram.
    - `{{$env.GEMINI_API_KEY}}` para o Gemini.
- Execute o workflow e envie uma mensagem à partir do Telegram, pelo chat do seu bot previamente iniciado.

----

![Exemplo do workflow](example.png)