# Aleatoriedades

Coleção organizada de páginas HTML, jogos, convites interativos, ferramentas offline e experimentos 3D.

- **Página inicial (GitHub Pages):** https://sirjuliosouza.github.io/aleatoriedades/

## Páginas disponíveis

| Categoria | Projeto | Pasta | Link direto |
| :--- | :--- | :--- | :--- |
| **Jogo** | Trilha no Pântano — Números Inteiros | `jogos/trilha-no-pantano/` | [Abrir jogo](https://sirjuliosouza.github.io/aleatoriedades/jogos/trilha-no-pantano/) |
| **Jogo** | Operação Sábado • Rafaela & Julio | `jogos/operacao-sabado/` | [Abrir jogo](https://sirjuliosouza.github.io/aleatoriedades/jogos/operacao-sabado/) |
| **Convite** | Expedição Sábado à Noite (Carta Mágica) | `convites/carta-magica/` | [Abrir convite](https://sirjuliosouza.github.io/aleatoriedades/convites/carta-magica/) |
| **Convite** | Protocolo Doomsday (Avengers) | `convites/avengers/` | [Abrir convite](https://sirjuliosouza.github.io/aleatoriedades/convites/avengers/) |
| **Ferramenta** | Gerador de Provas Offline (LaTeX & IndexedDB) | `ferramentas/gerador-de-provas/` | [Abrir ferramenta](https://sirjuliosouza.github.io/aleatoriedades/ferramentas/gerador-de-provas/) |
| **Projeto 3D** | Casinha Antirruído 5 Camadas 3D | `projetos/casinha-antirruido-3d/` | [Abrir visualizador](https://sirjuliosouza.github.io/aleatoriedades/projetos/casinha-antirruido-3d/) |

## Estrutura do repositório

```text
aleatoriedades/
├── index.html                           # Página inicial com filtros e links diretos
├── styles.css                           # Estilos da página inicial
├── README.md                            # Documentação e índice das páginas
├── .nojekyll                            # Publicação estática direta no GitHub Pages
├── jogos/
│   ├── operacao-sabado/index.html
│   └── trilha-no-pantano/index.html
├── convites/
│   ├── carta-magica/index.html
│   └── avengers/index.html
├── ferramentas/
│   └── gerador-de-provas/index.html
└── projetos/
    └── casinha-antirruido-3d/index.html
```

## Como adicionar novas páginas

1. Crie uma pasta sem espaços ou acentos dentro da categoria desejada (ex.: `jogos/meu-jogo/`).
2. Salve o arquivo principal como `index.html` dentro dessa pasta — assim a URL fica limpa (`/aleatoriedades/jogos/meu-jogo/`).
3. Adicione o card correspondente em `index.html` e a linha na tabela deste `README.md`.
