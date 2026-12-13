# PS3 Nuvem

App Android de uso pessoal para enviar uma ISO ao servidor, escolher um jogo na biblioteca e abrir o Moonlight. O RPCS3 roda no servidor Linux. O Sunshine captura vídeo e áudio e recebe o controle do celular.

## Preparar o servidor

1. Em um servidor Linux de sua conta, configure uma sessão gráfica com GPU e áudio. Instale o [RPCS3](https://rpcs3.net/quickstart) e o [Sunshine](https://docs.lizardbyte.dev/projects/sunshine/latest/md_docs_2getting__started.html). No RPCS3, instale o firmware oficial e teste uma ISO compatível antes de configurar a transmissão. Use uma versão recente do RPCS3 com suporte direto a ISO.
2. Copie a pasta `servidor` para a conta Linux que vai executar o Sunshine. Na sessão dessa conta, gere um código e inicie a API:

   ```sh
   export PS3_TOKEN="$(python3 -c 'import secrets; print(secrets.token_urlsafe(32))')"
   printf '%s\n' "$PS3_TOKEN"
   python3 servidor/api.py
   ```

   Guarde o código para o Android. Reutilize-o quando reiniciar o serviço. A API escuta em `127.0.0.1:8787`, e a biblioteca fica em `~/.local/share/ps3nuvem`. Se ajustar `PS3_DATA`, use o mesmo valor na API e no comando abaixo. Para uso contínuo, configure a API como serviço de usuário com a mesma conta e as mesmas variáveis.
3. Aponte seu domínio para o servidor. No Caddy, use o arquivo de exemplo `servidor/Caddyfile` com seu próprio domínio, para que a API tenha um endereço HTTPS. O app aceita certificados confiáveis no Android.
4. No painel do Sunshine, adicione um aplicativo chamado **PS3 Nuvem**. No campo **Command**, informe o comando abaixo com os caminhos reais e deixe o campo de comandos independentes vazio. Configure o RPCS3 para usar o gamepad virtual do Sunshine, por exemplo, com o manipulador evdev no Linux.

   ```sh
   /usr/bin/python3 /caminho/servidor/jogar.py /caminho/RPCS3.AppImage
   ```

5. Instale o [Moonlight para Android](https://play.google.com/store/apps/details?id=com.limelight), adicione o servidor e confirme o PIN no Sunshine. Para acesso remoto, faça esse pareamento pela sua rede privada ou VPN, de modo que o Android alcance o Sunshine. O endereço HTTPS do app atende ao upload; o Moonlight usa a conexão de streaming do Sunshine.

## Usar no Android

1. Instale o APK e abra **PS3 Nuvem**. Digite a URL HTTPS do servidor e o código de acesso.
2. Toque em **Escolher ISO**. Aguarde o envio em blocos e selecione o arquivo na biblioteca. Este envio tem limite de 64 GiB por ISO, sujeito ao espaço livre no servidor.
3. No Moonlight, escolha o servidor e abra **PS3 Nuvem**. Ative o controle na tela nas configurações do Moonlight se for jogar sem controle físico. Para trocar de jogo, encerre a sessão no Moonlight antes de selecionar outra ISO.

Cada instalação do servidor atende a uma biblioteca e uma seleção de jogo. Envios interrompidos pelo encerramento do app ou por perda de conexão podem deixar um arquivo `upload.part` no armazenamento. Apague a pasta correspondente após confirmar que não existe um envio em andamento. A API guarda a ISO, mas a verificação de compatibilidade e de criptografia ocorre no RPCS3.

## Compilar o aplicativo

Use Android Studio com JDK 17 e SDK Android 35. Abra a pasta `android` e compile um APK de depuração. Com Gradle 8.9 instalado, use:

```sh
gradle -p android assembleDebug
```

O APK fica em `android/app/build/outputs/apk/debug/app-debug.apk`. O fluxo do GitHub Actions **Compilar APK** também disponibiliza esse arquivo como artefato quando o projeto é usado em um repositório GitHub.
