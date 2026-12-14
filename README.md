# vector

Instalador universal do cliente de logs (Vector). Envia os logs de qualquer servidor ao Vector principal com um unico comando, sem copiar e colar configuracao.

## Instalar

    curl -fsSL https://raw.githubusercontent.com/lacetrubens/vector/refs/heads/main/vector_install | sh

Sem perguntas (exemplo: servidor Traccar com nginx):

    curl -fsSL https://raw.githubusercontent.com/lacetrubens/vector/refs/heads/main/vector_install | NOC_PROJECT=gps NOC_ENV=prod NOC_PROFILES=traccar,nginx sh

O nome vector.app precisa existir no DNS interno apontando para o Vector principal (porta 514/TCP). O script nao contem IPs, nomes de servidores nem credenciais.

## Fontes de log

As fontes ficam em /etc/vector/noc-sources.conf, uma por linha: tipo|nome|alvo|opcoes

| tipo | alvo | exemplo |
|---|---|---|
| file | caminho ou glob absoluto | file|traccar|/opt/traccar/logs/tracker-server.log|formato=iso;tz=+0000;multiline=iso |
| docker | nome do conteiner (* = todos) | docker|nginx|nginx|formato=nginx |
| journal | unidade systemd (vazio = todas) | journal|sistema|| |

Opcoes (todas opcionais): formato=iso|nginx|none, tz=+0000, multiline=iso|REGEX, exclude=a,b, inicio=fim|comeco.

- formato=iso le data e nivel (INFO, WARN, ERROR) de linhas como "2026-12-14 15:25:49  INFO: ..." (fuso configuravel com tz).
- formato=nginx le o log combined e marca 4xx como warn e 5xx como error.
- Arquivos novos sao lidos a partir do fim (inicio=fim), sem reenviar historico.

## Comandos (instalados como noc-vector)

    noc-vector sources     mostra as fontes
    noc-vector add '<fonte>'   acrescenta uma fonte e aplica
    noc-vector edit        edita o arquivo de fontes e aplica
    noc-vector apply       regera o vector.yaml, valida e reinicia
    noc-vector status      servico, DNS, porta e erros recentes

## Variaveis da instalacao

NOC_PROJECT, NOC_ENV (prod), NOC_HOSTNAME, NOC_GW (vector.app), NOC_GW_PORT (514), NOC_PROFILES (traccar, nginx, docker, journal), NOC_SOURCES (fontes extras separadas por ;;), NOC_LOG_PATHS, NOC_DOCKER, NOC_JOURNAL, VECTOR_VERSION, NOC_INSTALL_URL e NOC_DRY_RUN=1 (so gera a configuracao em /tmp).

Testado com Vector 0.62.
