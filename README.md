# Bonsai MCP (fork Open BIM Academy)

Conecte o Claude Desktop (ou outro agente compatível com MCP) ao Blender com Bonsai e converse com um modelo IFC em português: consultar, auditar, criar propriedades e até modelar.

Este repositório é um fork do [Bonsai MCP](https://github.com/JotaDeRodriguez/Bonsai_mcp), de Juan Rodriguez (JotaDeRodriguez), que por sua vez deriva do [BlenderMCP](https://github.com/ahujasid/blender-mcp), de Siddharth Ahuja. O fork é mantido por Carlos Dias ([Open BIM Academy](https://openbimacademy.com.br)) e acrescenta ferramentas de geometria, medição, detecção de interferências e space boundaries.

A documentação original, em inglês, está em [README.en.md](README.en.md).

## Como funciona

```
Claude Desktop  →  servidor MCP (tools.py)  →  add-on no Blender (addon.py)  →  Bonsai / IfcOpenShell  →  arquivo IFC
```

A IA não lê o arquivo diretamente: ela chama ferramentas. O servidor MCP (`tools.py`) recebe os pedidos do Claude e os repassa ao add-on (`addon.py`), que roda dentro do Blender e usa o Bonsai para ler e gravar o IFC.

## Pré-requisitos

- **Blender 4.2 ou mais novo** com a extensão **Bonsai** instalada ([bonsaibim.org](https://bonsaibim.org))
- **Claude Desktop** ([claude.ai/download](https://claude.ai/download))
- **uv**, o gerenciador que executa o servidor (o uv baixa o Python necessário, 3.10 ou mais novo, se você não tiver)
- **git**, opcional: dá para baixar o ZIP pelo GitHub

## Instalação

### 1. Instalar o uv

No PowerShell (Windows):

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Feche e abra um terminal novo e confira com `uv --version`. Se o comando não for reconhecido, inclua a pasta `C:\Users\<seu usuário>\.local\bin` no PATH do Windows.

No macOS: `brew install uv`. Outros sistemas: [guia de instalação do uv](https://docs.astral.sh/uv/getting-started/installation/).

### 2. Baixar este repositório

```bash
git clone https://github.com/c4rlosdias/Bonsai_mcp
```

Para usar exatamente a versão mostrada no aulão de 12/12/2026:

```bash
git clone --branch aulao-2026-12 https://github.com/c4rlosdias/Bonsai_mcp
```

Sem git: botão **Code > Download ZIP** no GitHub, e extraia a pasta. Anote o caminho da pasta: ele vai no passo 4.

### 3. Instalar o add-on no Blender

1. Abra o Blender e vá em **Edit > Preferences > Add-ons**.
2. No menu **⌄** do canto superior direito, escolha **Install from Disk...** (no Blender 4.0/4.1, botão **Install...**).
3. Selecione o arquivo `addon.py` da pasta do repositório.
4. Ative **Interface: Bonsai MCP**.

### 4. Registrar o servidor no Claude Desktop

Abra o arquivo `claude_desktop_config.json` (crie se não existir). No Windows: aperte **Win + R**, digite `%APPDATA%\Claude` e abra o arquivo num editor. Nas versões mais antigas do Claude Desktop, o atalho é **Settings > Developer > Edit Config**.

Se o servidor não aparecer depois de reiniciar, sua instalação pode ser MSIX: procure o arquivo em `%LOCALAPPDATA%\Packages\Claude_...\LocalCache\Roaming\Claude\`. Cole o trecho abaixo, trocando o caminho pelo da sua pasta, com barras duplas:

```json
{
  "mcpServers": {
    "Bonsai-mcp": {
      "command": "uv",
      "args": [
        "--directory",
        "C:\\Users\\SEU_USUARIO\\Bonsai_mcp",
        "run",
        "tools.py"
      ]
    }
  }
}
```

O mesmo trecho está em [claude_desktop_config.exemplo.json](claude_desktop_config.exemplo.json).

**Já tem outro servidor MCP configurado?** Não crie um segundo `mcpServers`: acrescente o `Bonsai-mcp` dentro do que já existe, separado por vírgula:

```json
{
  "mcpServers": {
    "outro-servidor": { "command": "...", "args": ["..."] },
    "Bonsai-mcp": {
      "command": "uv",
      "args": ["--directory", "C:\\Users\\SEU_USUARIO\\Bonsai_mcp", "run", "tools.py"]
    }
  }
}
```

Salve e **feche o Claude Desktop pelo ícone da bandeja do sistema** (fechar pelo X não basta). Depois abra de novo.

### 5. Ligar a ponte e testar

1. No Blender, abra um arquivo IFC pelo Bonsai (não importe como malha).
2. Na viewport 3D, aperte **N**, vá até a aba **Bonsai MCP** e clique em **Start MCP Server**. Deve aparecer "Running on port 9876".
3. No Claude Desktop, pergunte: *"Quais ferramentas do Bonsai MCP você tem?"* e depois *"Qual o nome do projeto deste IFC?"*

Se o Claude listar as ferramentas e responder com o nome do projeto (chamando `get_ifc_project_info`), está tudo conectado.

## Problemas comuns

| Sintoma | Causa provável | Solução |
|---|---|---|
| O Claude não mostra as ferramentas do Bonsai | Claude Desktop não foi reiniciado, ou o JSON tem erro de sintaxe | Feche o Claude pela bandeja e abra de novo; confira vírgulas e chaves do JSON |
| O servidor falha ao iniciar | uv fora do PATH, ou caminho com barra simples no JSON | Teste `uv --version` num terminal novo; use `\\` no caminho |
| A IA tem as ferramentas, mas nada responde | Blender fechado ou servidor não iniciado | Abra o Blender, carregue o IFC e clique em "Start MCP Server" |
| A resposta vem vazia | Nenhum IFC carregado no Bonsai | Abra o arquivo pelo Bonsai |
| Erros de tempo esgotado | Pedido grande demais para um modelo pesado | Divida o pedido em etapas menores |

## Ferramentas

### Consulta ao modelo

| Ferramenta | O que faz |
|---|---|
| `get_ifc_project_info` | Dados do projeto e contagem de entidades |
| `get_ifc_spatial_structure` | Hierarquia espacial: terreno, edifício, pavimentos, espaços |
| `get_ifc_total_structure` | Hierarquia espacial completa com os elementos de cada pavimento |
| `list_ifc_entities` | Lista entidades de uma classe (paredes, portas, espaços...) |
| `get_ifc_properties` | Psets e propriedades de um elemento, por GlobalId ou seleção |
| `get_ifc_relationships` | Relações de um elemento |
| `get_selected_ifc_entities` | O que está selecionado no Blender |
| `get_ifc_quantities` | Quantidades (áreas, volumes) por classe ou seleção |
| `get_user_view` | Captura da viewport para a IA "ver" o modelo |

### Escrita, exportação e entregáveis

| Ferramenta | O que faz |
|---|---|
| `place_ifc_object` | Insere e posiciona um elemento IFC |
| `execute_blender_code` | Executa Python livre no Blender (use com cuidado) |
| `export_ifc_data` | Exporta dados para JSON ou CSV |
| `export_drawing_png` | Exporta plantas e vistas em PNG |
| `generate_ids` | Gera um arquivo IDS a partir de regras |
| `export_bc3_budget` | Exporta orçamento no formato BC3 (FIEBDC-3) |
| `get_ifc_georeferencing_info` / `georeference_ifc_model` | Lê e grava o georreferenciamento |

### Acrescentadas neste fork

| Ferramenta | O que faz |
|---|---|
| `get_element_geometry` | Geometria 3D dos elementos (IfcOpenShell/OpenCASCADE): caixas envolventes, dimensões reais, áreas e volumes |
| `measure_distance` | Distância mínima entre dois elementos (motor do IfcClash) |
| `detect_clashes` | Detecção de interferências entre dois grupos de elementos |
| `draw_dimension` | Desenha uma cota temporária na viewport |
| `draw_bounding_boxes` | Desenha caixas envolventes temporárias com nome e dimensões |
| `clear_temporary_drawings` | Remove os desenhos temporários |
| `get_space_boundaries` | Lista os space boundaries (IfcRelSpaceBoundary) dos espaços |
| `validate_space_boundaries` | Valida os space boundaries contra a geometria real |
| `draw_space_boundaries` | Desenha as superfícies de contorno dos espaços |
| `suggest_space_boundaries` | Prévia (sem alterar o modelo) de boundaries de 2º nível calculados pela geometria |
| `create_space_boundaries` | Grava boundaries de 2º nível calculados pela geometria |
| `remove_space_boundaries` | Remove boundaries (por padrão, só os criados pela ferramenta) |
| `fix_space_boundary_attributes` | Corrige atributos de boundaries existentes (com modo de simulação) |

## Segurança

- `execute_blender_code` roda qualquer código Python dentro do Blender. Trabalhe sempre numa **cópia** do IFC e confira o que a IA gravou.
- A IA erra. As ferramentas que ela chama ficam visíveis no Claude Desktop: a auditoria do resultado continua sendo sua.

## Instalação via Docker

O repositório mantém o Dockerfile do projeto original, que expõe as ferramentas como API REST/OpenAPI (útil para Open WebUI e outros clientes). Veja a seção "Installation via Docker" em [README.en.md](README.en.md).

## Problemas e sugestões

Encontrou um erro neste fork? Abra uma issue em [github.com/c4rlosdias/Bonsai_mcp/issues](https://github.com/c4rlosdias/Bonsai_mcp/issues).

## Créditos e licença

- [Bonsai MCP](https://github.com/JotaDeRodriguez/Bonsai_mcp), de Juan Rodriguez e colaboradores (ferramentas de IDS, BC3 e georreferenciamento)
- [BlenderMCP](https://github.com/ahujasid/blender-mcp), de Siddharth Ahuja
- [Bonsai](https://bonsaibim.org) e [IfcOpenShell](https://ifcopenshell.org)

Licença MIT: veja [LICENSE.md](LICENSE.md).
