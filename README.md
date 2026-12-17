# Site B2A Engenharia e Construção

Site institucional da B2A Engenharia — construção e reforma de casa em Ribeirão Preto e região. Publicado automaticamente na Vercel a cada atualização deste repositório.

- **Site no ar:** https://b2aengenhariaeconstrucao.com.br
- **Prévia:** https://site-b2a-engenharia-anderson110288-1418s-projects.vercel.app

## Arquivos

- `index.html` — o site inteiro (estrutura, estilo e interações).
- `obras.json` — a lista de obras que aparece em "Obras entregues". É só este arquivo que precisa mudar para publicar uma obra nova.
- `README.md` — este arquivo.

## Como publicar uma obra nova

1. Adicione as fotos da obra em `obras.json`, como `data:image/jpeg;base64,...` (as fotos já entram comprimidas; peça ao Mestre para preparar).
2. Copie um bloco de obra existente dentro de `"obras"` e ajuste os campos:
   - `id`: identificador curto, sem espaços (ex.: `casa-abc`).
   - `nome`: ex.: `Casa A&B`.
   - `local`: bairro e cidade.
   - `area`: ex.: `160,00 m²`.
   - `entregue`: ex.: `Dez/2026`.
   - `descricao`: 1 ou 2 frases sobre a obra.
   - `tags`: lista curta (ex.: `Área gourmet`, `Piscina`).
   - `fotos`: lista de fotos com `src` (a imagem em base64), `alt` (descrição da foto) e `legenda` (nome curto, ex.: `Fachada`).
   - `destaque`: `true` só para a obra que aparece no comparativo "projeto x obra pronta" (só uma obra pode ser destaque). Obra destaque usa `projeto`, `fachada` e `mini_foto` em vez de `fotos`.
3. Faça o commit. A Vercel publica sozinha em poucos minutos.

## Regras das fotos

- Formato JPEG, largura máxima 1400 px, até ~80 KB por foto (o Mestre comprime antes de subir).
- Evitar placas de carro, endereços visíveis, nomes de clientes e objetos pessoais nas fotos.
- Confirmar com o cliente se a casa pode aparecer no site.
