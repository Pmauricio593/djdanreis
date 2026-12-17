# DJ Dan Reiss

Cópia estática do site, preparada para publicação na Hostinger e versionamento neste repositório.

## Arquivos

- `index.html`: página de entrada.
- `assets/`: JavaScript e CSS compilados, imagens e fontes.
- `videos/`: 7 vídeos MP4 e suas 7 imagens de capa, incluindo a subpasta `events/`.
- `.htaccess`: configuração recuperada de HTTPS, rotas e cache.
- `favicon.png`, `og-image.webp` e `robots.txt`: arquivos públicos do site.

## Publicação

O site já está compilado: não há instalação de dependências nem comando de build.
Publique os arquivos do site na raiz de documentos do domínio, preservando os nomes,
a estrutura das pastas e o arquivo oculto `.htaccess`. Não publique a pasta `.git/`.

A conexão entre GitHub e Hostinger precisa ser configurada no painel da hospedagem;
um commit neste repositório, por si só, não atualiza o site hospedado.

## Origem da cópia

Os arquivos foram recuperados da pasta local `djdanreis-site`.
Esta cópia contém o resultado compilado do site React. O código-fonte original
dos componentes e a configuração de build não estavam presentes na pasta recuperada.

## Conferência com o site publicado

Em 17/12/2026, a cópia foi comparada com [djdanreis.com.br](https://djdanreis.com.br/).
Os 48 arquivos de JavaScript, CSS, fontes, favicon, imagens da página, vídeos e capas
correspondiam à versão publicada (desconsiderando quebras de linha nos arquivos de texto).

A imagem de compartilhamento original foi recuperada em `og-image.webp`, com 1200 × 630 pixels,
para manter a mesma apresentação e servir o arquivo pela própria hospedagem.
Os endereços de canonical, Open Graph e dados estruturados foram alinhados ao domínio
`https://djdanreis.com.br/`, informado pelo cliente.
