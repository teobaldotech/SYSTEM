# Dispositivo Tech — Informações do Dispositivo

Aplicação web de diagnóstico e telemetria local do dispositivo e navegador, construída em **HTML5**, **JavaScript (ES6+)** e **Tailwind CSS**, com execução 100% *client-side* via Web APIs nativas.

## Visão Geral

O **Dispositivo Tech** permite inspecionar em tempo real características do ambiente de execução sem envio de dados a servidores externos. A aplicação conta com tela inicial com botões de acesso rápido por categoria, painel com filtros dinâmicos, alternância de tema escuro/claro persistida no `localStorage`, medição de latência local, alternância de tela cheia e exportação de relatório em `.txt`.

## Principais Funcionalidades

* **Acesso Direto por Categoria e Filtros Dinâmicos:** Navegação da tela inicial direto para o módulo desejado e barra de filtros no painel (*Todos*, *Sistema*, *Hardware & GPU*, *Tela & Touch*, *Energia & Rede*, *Armazenamento* e *Região & Privacidade*).
* **Sistema Operacional e Navegador:** Identificação de SO e versão a partir do `navigator.userAgent`, navegador, `navigator.platform`, `navigator.vendor` e cópia rápida do *User-Agent* completo.
* **Hardware e Aceleração Gráfica:** Núcleos lógicos (`navigator.hardwareConcurrency`), memória RAM aproximada (`navigator.deviceMemory`) e fabricante/renderizador gráfico via WebGL (`WEBGL_debug_renderer_info`).
* **Tela, Densidade e Interação:** Resolução total (`window.screen.width × height`), área útil disponível (`availWidth × availHeight`), `window.devicePixelRatio`, profundidade de cor (`colorDepth`), orientação da tela, suporte multi-touch (`maxTouchPoints`) e botão de alternância de tela cheia.
* **Energia e Conectividade:** Nível de carga, estado de carregamento e estimativas de tempo via `navigator.getBattery()`, status `navigator.onLine`, perfil/tipo de conexão, `downlink`, `rtt`, `saveData` e botão **Testar Ping** baseado em `performance.now()`.
* **Armazenamento Local (Quota API):** Estimativa de cota e uso de armazenamento da origem via `navigator.storage.estimate()` com barra de ocupação percentual.
* **Localização, Idioma e Privacidade:** Idioma principal (`navigator.language`), idiomas aceitos (`navigator.languages`), fuso horário e offset via `Intl.DateTimeFormat()`, `navigator.cookieEnabled` e `navigator.doNotTrack`.
* **Temas, Cópia e Exportação:** Alternância entre tema escuro e claro salva em `localStorage` (`device_info_theme`), cópia do relatório completo, cópia por seção/campo e exportação de `diagnostico-dispositivo-AAAA-MM-DD.txt` via `Blob`.

## Estrutura do Projeto

Como a versão HTML5 é autocontida em um único arquivo, a estrutura principal consiste em:

```text
dispositivo-tech/
├── index.html   # Estrutura, estilos Tailwind/CSS, botões interativos e lógica JS
└── README.md    # Documentação do projeto
```

## Como Executar

1. Salve o código HTML5 como `index.html`.
2. Abra o arquivo diretamente em um navegador moderno (Google Chrome, Microsoft Edge, Mozilla Firefox, Safari ou Samsung Internet) ou sirva via servidor local/estático (ex.: `npx serve` ou extensão *Live Server* no VS Code).

## Observações de Compatibilidade

* Algumas APIs como `navigator.getBattery()`, `navigator.deviceMemory`, `navigator.connection` e o mascaramento de renderizador WebGL dependem do navegador, do sistema operacional e das políticas de privacidade ativas no momento da leitura.
