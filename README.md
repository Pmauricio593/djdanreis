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
