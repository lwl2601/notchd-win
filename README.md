<div align="center">

# notchd-win

**Uma ilha de widgets no topo da tela do Windows.**
Passe o mouse no centro superior da tela e veja o uso das suas IAs, o que está tocando, seus hábitos, a agenda e mais, sem trocar de janela.

![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-33-47848F?logo=electron&logoColor=white)
![Node](https://img.shields.io/badge/Node.js-18%2B-339933?logo=node.js&logoColor=white)
![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-green)

</div>

---

## Sumário

- [Visão geral](#visão-geral)
- [Recursos](#recursos)
- [Requisitos](#requisitos)
- [Instalação](#instalação)
- [Uso](#uso)
- [Widgets](#widgets)
- [Card IAs: Claude, Codex e Gemini](#card-ias-claude-codex-e-gemini)
- [Tocando agora e volume](#tocando-agora-e-volume)
- [Editor](#editor)
- [Arquitetura](#arquitetura)
- [Dados e privacidade](#dados-e-privacidade)
- [Solução de problemas](#solução-de-problemas)
- [Roteiro](#roteiro)
- [Contribuindo](#contribuindo)
- [Licença](#licença)

---

## Visão geral

O notchd-win é uma janela leve e transparente que fica numa pílula no topo central da tela principal.

- **Fechada:** ela some do caminho e os cliques passam direto para o que está embaixo.
- **Aberta:** basta passar o mouse e ela se expande com até **4 widgets** lado a lado.

Feito em **Electron** (HTML, CSS e JavaScript puro, sem framework). As integrações nativas do Windows usam **PowerShell** persistente com WinRT e COM: mídia, volume e credenciais.

## Recursos

- **Uso das IAs em tempo real:** Claude, Codex e Gemini no mesmo card, com porcentagem, barra e horário de renovação.
- **Tocando agora:**
  - capa do álbum, barra de progresso e cor de destaque tirada da capa;
  - funciona com qualquer player que apareça nos controles de mídia do Windows.
- **Volume do PC num anel em volta do play:** arraste, use a roda do mouse ou clique com o botão direito para silenciar.
- **Spotify fechado?** O play abre o Spotify minimizado e já começa a tocar.
- **Editor visual:** prévia em tamanho real e arrastar e soltar animado.
- **Hábitos, agenda, pomodoro, água, notas e contagens:** a rotina inteira em um relance.
- **Inicia com o Windows** (opcional), direto pelo ícone na bandeja.
- **Discreta:** sempre por cima, sem ícone na barra de tarefas e com os cliques passando por ela quando está fechada.

## Requisitos

| Item | Versão |
|---|---|
| Windows | 10 (1903+) ou 11 |
| Node.js | 18 ou superior |
| PowerShell | 5.1 (já vem no Windows) |

Opcional, para o card IAs: [Claude Code](https://claude.com/claude-code), [Codex CLI](https://github.com/openai/codex) e/ou Antigravity CLI logados no mesmo usuário do Windows.

## Instalação

```powershell
git clone https://github.com/lwl2601/notchd-win.git
cd notchd-win
npm install
npm start
```

Para iniciar junto com o Windows, clique no ícone da bandeja e marque **Iniciar com o Windows**.

## Uso

| Ação | Como |
|---|---|
| Abrir a ilha | Passe o mouse no topo central da tela |
| Abrir o editor | Bandeja → **Editar widgets…**, ou dois cliques na ilha aberta |
| Ajustar o volume | Arraste o anel em volta do play, ou use a roda do mouse sobre ele |
| Silenciar | Clique com o botão direito no play |
| Sair | Bandeja → **Sair** |

Se você abrir o app de novo enquanto ele já está rodando, o editor abre na instância que já existe.

## Widgets

| Widget | O que mostra |
|---|---|
| **Rumo a…** | Uma meta com prazo e o progresso até ela |
| **Hábitos** | Checklist diário com sequência de dias |
| **Semana** | Visão dos dias da semana |
| **Agenda** | Compromissos da rotina |
| **Relógio** | Hora e data |
| **Pomodoro** | Foco e pausa com aviso ao terminar |
| **IAs** | Uso dos limites de Claude, Codex e Gemini |
| **Tocando agora** | Música atual, capa, progresso e volume |
| **Água** | Meta diária de copos com lembrete |
| **Nota** | Um texto rápido sempre à vista |
| **Contagem** | Dias até (ou desde) uma data |

A ilha mostra até 4 widgets ao mesmo tempo. Você escolhe quais e em que ordem no editor.

## Card IAs: Claude, Codex e Gemini

Cada IA ocupa uma linha:
- o limite mais apertado em destaque;
- uma barra que muda de cor conforme o uso;
- quando a cota renova.

Os dados são atualizados a cada minuto.

| IA | Onde o login fica | Consulta |
|---|---|---|
| **Claude** | `~/.claude/.credentials.json` (Claude Code) | `api.anthropic.com/api/oauth/usage`, com janelas de 5 h e de semana |
| **Codex** | `~/.codex/auth.json` (Codex CLI) | `chatgpt.com/backend-api/wham/usage`, com janelas de 5 h, dia, semana ou mês conforme o plano |
| **Gemini** | Gerenciador de Credenciais do Windows, alvo `gemini:antigravity` (Antigravity CLI) | `cloudcode-pa.googleapis.com/v1internal`, métodos `loadCodeAssist` e `fetchAvailableModels` |

### Detalhes do Gemini

- **Leitura do login:** a credencial é lida por `src/wincred.ps1`, que chama a API `CredRead`. Nada é gravado de volta.
- **Identificação:** o servidor só aceita pedidos que se identifiquem como Antigravity no `User-Agent`. Sem isso, responde `403` com `UNSUPPORTED_CLIENT`.
- **Renovação:** quando o token vence, ele é renovado **só em memória**. O cliente OAuth usado é o do `agy.exe` instalado, lido do binário quando o app roda, então nenhum segredo fica no repositório.
- **Agrupamento:** todos os modelos Gemini dividem uma cota, e os modelos Claude do Antigravity, outra.

### Mensagens possíveis

| Mensagem | Significado |
|---|---|
| `entre no Antigravity` / `faça login` | Não há sessão salva para essa IA |
| `entre de novo no Antigravity` | A sessão foi revogada; faça login de novo na ferramenta |
| `sem conexão` | Sem internet, ou o servidor não respondeu |

## Tocando agora e volume

- **Fonte:** os dados vêm do **SMTC** (System Media Transport Controls) do Windows. Funciona com Spotify, navegadores, players de vídeo e qualquer app que apareça no painel de mídia do Windows.
- **Capa:** convertida pelo WinRT e usada para extrair a **cor de destaque** do widget.
- **Volume:** controla o volume geral do Windows pela API Core Audio (`IAudioEndpointVolume`).
- **Desempenho:** mídia e volume rodam em processos PowerShell **persistentes**, que recebem comandos pela entrada padrão. Assim não se abre um processo novo a cada consulta.

## Editor

- **Janela:** barra de título própria e visual escuro integrado.
- **Prévia:** a ilha aparece no tamanho real (1000 × 268), escalada para caber na janela, sem barra de rolagem.
- **Biblioteca:** os widgets ficam à esquerda; as abas e os formulários de cada widget, à direita.
- **Arrastar e soltar** com animação FLIP:
  - da biblioteca para a ilha, insere ou troca um widget;
  - dentro da ilha, reordena;
  - arrastar para fora da ilha remove.

## Arquitetura

```
src/
├── main.js        Processo principal: janelas, bandeja, IPC, início automático
├── preload.js     Ponte segura (contextBridge) → window.notchd
├── store.js       Padrões e leitura/gravação de dados.json
├── island.html/js/css   A ilha: abrir ao passar o mouse, cliques atravessando, timers
├── editor.html/js/css   O editor visual
├── shared.js      Renderização dos widgets (usada pela ilha e pela prévia do editor)
├── claude.js      Uso do Claude + atividade pelos arquivos .jsonl do Claude Code
├── codex.js       Uso do Codex
├── gemini.js      Uso do Gemini (Antigravity)
├── media.js / media.ps1     Mídia pelo SMTC (processo persistente)
├── volume.js / volume.ps1   Volume pelo Core Audio (processo persistente)
└── wincred.ps1    Leitura do Gerenciador de Credenciais do Windows
```

**Fluxo:**
1. A ilha pede dados ao processo principal por IPC.
2. O processo principal consulta as fontes: arquivos, APIs e helpers PowerShell.
3. As respostas voltam pelo `preload`. A interface não tem acesso direto ao Node (`contextIsolation`).

**Janela da ilha:**
- tamanho de 1040 × 300, sem moldura, transparente e sempre por cima;
- `setIgnoreMouseEvents(true, { forward: true })` deixa os cliques passarem;
- ao passar o mouse sobre um widget, a janela volta a receber cliques (detecção por `elementFromPoint`).

## Dados e privacidade

- Os dados do app ficam em `%APPDATA%\notchd-win\dados.json`, que você pode copiar ou apagar quando quiser.
- **Nenhuma telemetria.** O app só fala com os servidores das próprias IAs, para ler o uso.
- Os tokens de cada IA são enviados **apenas** ao servidor do provedor correspondente.
- As credenciais são lidas, não copiadas. A única gravação acontece quando Claude ou Codex renovam o token: a gravação é atômica, com backup, e mantém o mesmo formato que a ferramenta oficial usa.
- Nenhum segredo fica no código-fonte.

## Solução de problemas

<details>
<summary><b>A ilha não aparece</b></summary>

Ela fica na tela **principal**, no topo central. Confira se o app está rodando (ícone na bandeja). Com vários monitores, defina o monitor principal nas configurações de tela do Windows.
</details>

<details>
<summary><b>O Tocando agora não mostra a música</b></summary>

O player precisa aparecer no painel de mídia do Windows (o mesmo das teclas de volume). Alguns apps antigos não publicam no SMTC.
</details>

<details>
<summary><b>O card IAs mostra "faça login"</b></summary>

Abra a ferramenta correspondente (Claude Code, Codex CLI ou Antigravity CLI) no mesmo usuário do Windows e faça login. O card atualiza em até 1 minuto.
</details>

<details>
<summary><b>O PowerShell está bloqueado por política de execução</b></summary>

Os helpers rodam com `-ExecutionPolicy Bypass` só para o próprio processo, sem mudar a configuração do sistema. Se uma política corporativa bloquear isso, o widget correspondente fica vazio.
</details>

## Roteiro

- [ ] Eventos do Calendário do Windows / Outlook
- [ ] Aviso quando o Claude Code pedir permissão
- [ ] Interface em inglês
- [ ] Instalador (`.exe`) com atualização automática
- [ ] Escolher em qual monitor a ilha fica

## Contribuindo

1. Faça um fork e crie uma branch: `git checkout -b feat/minha-ideia`
2. Rode com `npm start` e teste no Windows 10 ou 11.
3. Mensagens de commit no formato [Conventional Commits](https://www.conventionalcommits.org/pt-br/) (`feat:`, `fix:`, `docs:`…).
4. Abra um pull request explicando o que muda e como testar.

Novo widget? Adicione o renderizador em `src/shared.js` (em `KINDS`) e o formulário em `src/editor.js`.

## Licença

Distribuído sob a licença **MIT**. Veja [LICENSE](LICENSE).

<div align="center">
Feito por <a href="https://github.com/lwl2601">Léo Wisbistcki Ludwig</a>
</div>
