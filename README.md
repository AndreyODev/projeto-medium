# Projeto Medium

Recriação estática, em HTML e CSS, da página inicial do Medium, feita como exercício de layout. É um projeto de estudo, sem relação oficial com a plataforma.

## O que a página contém

- Cabeçalho com logo e menu (Nossa história, Membros, Escrever, Logar, Começar)
- Área de destaque com o título "Medium é um lugar para escrever, ler e conectar" e o botão "Comece a escrever"
- Seção "Tendências no Medium" com itens numerados e ícones

Os links são provisórios (apontam para `#`) e parte dos textos das tendências é texto de preenchimento.

## Estrutura

```text
.
├── index.html     # Página única
├── css/style.css  # Estilos
└── img/           # Logo (SVG), fundo e ícones
```

## Como executar

Não há dependências nem etapa de build. Abra `index.html` no navegador ou sirva a pasta:

```bash
python3 -m http.server 8000
```

Depois acesse `http://localhost:8000`.

## Tecnologias

HTML5 e CSS3.
