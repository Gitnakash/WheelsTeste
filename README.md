# HW Collection — Site Hot Wheels

Site estático sobre Hot Wheels com múltiplas páginas, navegação entre elas, estilização temática e sem JavaScript.

## Estrutura do Projeto

```
WheelsTeste/
├── index.html              → Página inicial
├── lotes.html              → Listagem de todos os lotes
├── novidades.html          → Últimas novidades e lançamentos
├── variacoes.html          → Variações de modelos
├── raridades.html          → Raridades (Super TH, TH)
├── css/
│   └── style.css           → Estilo global do site
├── images/
│   ├── [imagens do site]
│   └── logo.png            ← COLOQUE SUA LOGO AQUI
└── lotes/
    ├── lote-sortido-50.html
    ├── lote-completo-67.html
    ├── pack-oficial-20.html
    ├── pack-flames-5.html
    ├── lote-premium-40.html
    └── lote-colecionador-33.html
```

## Como Adicionar a Logo

1. Salve o arquivo da sua logo como `images/logo.png` (ou outro formato)
2. Em **cada arquivo HTML**, localize o comentário `<!-- COLOQUE SUA LOGO AQUI -->` dentro da `div.logo-placeholder`
3. Substitua o texto `HW` pela tag de imagem:

```html
<div class="logo-placeholder">
  <img src="images/logo.png" alt="Logo HW Collection" />
</div>
```

> Para páginas dentro da pasta `lotes/`, o caminho deve ser `../images/logo.png`

## Paleta de Cores

| Variável CSS       | Cor         | Uso                        |
|--------------------|-------------|----------------------------|
| `--hw-red`         | `#E31E24`   | Cor principal (vermelho HW)|
| `--hw-orange`      | `#FF6B00`   | Destaque laranja           |
| `--hw-yellow`      | `#FFD700`   | Preços e destaques         |
| `--hw-gold`        | `#C9A84C`   | Super TH e premium         |
| `--hw-black`       | `#1A1A1A`   | Fundo principal            |
| `--hw-dark`        | `#2C2C2C`   | Cards e seções             |

## Tecnologias

- HTML5 semântico (sem JavaScript)
- CSS3 puro (variáveis, grid, flexbox, gradientes, animações)
- Responsivo para mobile, tablet e desktop
