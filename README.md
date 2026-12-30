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

Permissão do arquivo 644
