# Adicionar um script para iniciar junto com o sistema linux via systemd (alternativa ao rc.local)

Crie o serviço na pasta systemd.

``` bash
touch /lib/systemd/system/seu_script_pessoal.service
```
adicione o conteúdo abaixo ao arquivo .service

``` bash
[Unit]
Description=Startup Script
[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/caminho/para/o/seu/script.sh
ExecStart=/caminho/para/o/outro/script.sh
[Install]
WantedBy=multi-user.target
```

Adicione uma linha `ExecStart` para cada script. Várias linhas só são aceitas com `Type=oneshot`.

Os scripts são executados na ordem, um depois do outro. Se um falhar, os seguintes não são executados. O `RemainAfterExit=yes` mantém o serviço como ativo depois que eles terminam.

O `oneshot` serve para scripts que terminam. Se um script fica em execução, crie um serviço só para ele, com um único `ExecStart` e sem as linhas `Type` e `RemainAfterExit`.

Defina a permissão 644 no arquivo do serviço e deixe os scripts executáveis:

``` bash
chmod 644 /lib/systemd/system/seu_script_pessoal.service
chmod +x /caminho/para/o/seu/script.sh /caminho/para/o/outro/script.sh
```

## Ativar o serviço

Recarregue o systemd, para ele ler o arquivo novo, e ative o serviço:

``` bash
systemctl daemon-reload
systemctl enable --now seu_script_pessoal.service
```

O `enable` faz o serviço iniciar junto com o sistema, e o `--now` também o executa na hora.

Para conferir o resultado:

``` bash
systemctl status seu_script_pessoal.service
journalctl -u seu_script_pessoal.service
```

Execute os comandos como root ou com `sudo`. Sempre que mudar o arquivo do serviço, rode o `daemon-reload` de novo e reinicie-o com `systemctl restart seu_script_pessoal.service`.
