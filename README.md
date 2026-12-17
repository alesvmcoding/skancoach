# Skan Coach — AI Hunt Planner

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL%20%2F%20Neon-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![YouTube API](https://img.shields.io/badge/YouTube%20Data%20API-FF0000?style=for-the-badge&logo=youtube&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-222222?style=for-the-badge&logo=githubpages&logoColor=white)

O **Skan Coach** é um catálogo comunitário de hunts de Tibia. Ele reúne vídeos de diferentes criadores em um formato comum para ajudar jogadores a encontrar respawns, comparar XP e profit e escolher hunts adequadas à sua vocação e level.

## O que a aplicação faz

- Importa vídeos públicos de playlists, canais ou links individuais do YouTube.
- Organiza o catálogo por vocação, nome da hunt, modalidade e level.
- Lê os números de XP e profit/waste dos títulos. A XP é normalizada para XP Raw quando o título informa percentual; sem percentual ou indicação de Raw, aplica a regra de 150% presumidos. Waste é exibido como profit negativo.
- Permite buscar, filtrar por level e vocação, comparar resultados e abrir o vídeo original.
- Recebe relatos da comunidade sobre testes de respawn, resultados de XP/profit e vídeos desatualizados.
- Registra doações em Tibia Coins como pendentes. O administrador valida a transferência antes de atualizar o ranking.
- Oferece um portal administrativo para adicionar, atualizar e remover fontes do YouTube e destacar conteúdos patrocinados.

O objetivo é transformar títulos e descrições publicados por criadores diferentes em um catálogo prático, sem substituir o vídeo ou a experiência de quem testa a hunt. A comunidade pode complementar os dados com resultados atuais.

## Organização dos arquivos

```text
skancoach/
├── .github/workflows/pages.yml       # Publicação do frontend no GitHub Pages
├── backend/                          # Servidor web, importador YouTube e regras de XP/profit
│   ├── app.py
│   ├── database.py
│   ├── import_youtube_playlist.py
│   ├── persist_classification.py
│   ├── profit_calculator.py
│   ├── title_classifier.py
│   └── xp_calculator.py
├── frontend/                         # Interface pública, portal admin e divulgação
│   ├── README.md
│   ├── api-config.js
│   ├── app.js
│   ├── catalog-data.js
│   ├── divulgar.html / divulgar.js
│   ├── index.html
│   ├── portal.html / portal.js
│   └── styles.css
├── data/                             # Manifesto das playlists, exportação CSV e SQLite
│   ├── playlist_manifest.json
│   ├── playlist_videos.csv
│   └── skan_coach.db
├── tests/                            # Testes automatizados (classificação, XP e segurança)
├── NEON_SETUP.md                     # Guia de configuração com Neon PostgreSQL
├── Procfile / render.yaml            # Configuração de execução e hospedagem no Render
├── requirements.txt
└── setup_neon.ps1                    # Utilitário local para Neon (.env.local não versionado)
```

## Rodar localmente

Com Python instalado, na pasta raiz do projeto, instale as dependências:

```bash
python -m pip install -r requirements.txt
```

Defina as chaves necessárias no terminal. `YOUTUBE_API_KEY` é necessária para importar do YouTube; o site pode abrir sem ela. `DATABASE_URL` só é necessária quando você quer usar Neon em vez do banco SQLite local.

**Windows (PowerShell):**

```powershell
$env:YOUTUBE_API_KEY = "SUA_CHAVE_DO_YOUTUBE"
$env:SKAN_ADMIN_KEY = "UMA_CHAVE_ADMINISTRATIVA_FORTE"
python -m backend.app
```

**Linux / macOS (Bash):**

```bash
export YOUTUBE_API_KEY="SUA_CHAVE_DO_YOUTUBE"
export SKAN_ADMIN_KEY="UMA_CHAVE_ADMINISTRATIVA_FORTE"
python3 -m backend.app
```

Abra `http://127.0.0.1:8000`. Para desligar, volte ao terminal e pressione `Ctrl+C`.

## Importar ou atualizar playlists

O manifesto `data/playlist_manifest.json` contém as playlists cadastradas. Para importar ou sincronizar todas:

```bash
python -m backend.import_youtube_playlist --sync-config
```

Também é possível importar um canal ou vídeo individual:

```bash
python -m backend.import_youtube_playlist --channel "https://www.youtube.com/@nome-do-canal"
python -m backend.import_youtube_playlist --video "https://www.youtube.com/watch?v=VIDEO_ID" --vocation EK
```

Canais podem conter várias vocações; os vídeos são classificados individualmente. O importador só considera vídeos de canal quando o título tem um número ligado a XP, Profit ou Waste. Para atualizar as fontes cadastradas pelo Portal, use **Atualizar todas as fontes**.

## Classificação das hunts

A modalidade pode vir do título ou de uma lista estruturada de jogadores na descrição. `x2`/`duo` vira Duo, `x3` vira Trio e `x4`/`x5` vira Team Hunt. O título fornece a vocação e o jogador em destaque, sem contar novamente essa pessoa quando ela também aparece na descrição. Se Solo e uma equipe entrarem em conflito, a equipe prevalece e o vídeo fica sinalizado para revisão. Sem evidência de grupo, a modalidade padrão é Solo.

## Banco de dados

Sem `DATABASE_URL`, a aplicação usa `data/skan_coach.db` para desenvolvimento local. Com `DATABASE_URL`, usa PostgreSQL no Neon; mantenha essa URL como variável secreta no serviço de hospedagem. Na primeira inicialização de um banco Neon vazio, o catálogo e os registros locais existentes são carregados a partir do SQLite empacotado.

O arquivo `data/playlist_videos.csv` é uma exportação conveniente para análise. O banco configurado pela aplicação é a fonte usada pelo catálogo e pelo Portal.

## Hospedagem

O Render inicia o servidor pelo comando `python -m backend.app`, definido nos arquivos de deploy. Configure nele `DATABASE_URL`, `YOUTUBE_API_KEY`, `SKAN_ADMIN_KEY` e, se usar notificações, as variáveis SMTP. Não coloque chaves no frontend.

O GitHub Pages publica a pasta `frontend/` pelo workflow em `.github/workflows/pages.yml`. Para separar frontend e API, configure `SKAN_API_BASE` em `frontend/api-config.js` com a URL pública do servidor e `SKAN_ALLOWED_ORIGINS` no Render com a origem do GitHub Pages.

Mais detalhes de configuração estão em [`NEON_SETUP.md`](NEON_SETUP.md) e [`frontend/README.md`](frontend/README.md).

## Executar os testes

Na pasta raiz do projeto:

```bash
python -m unittest discover -s tests -v
```
