# Mídia Lourdes Ramalho — NineCast

Aplicação web de publicação de conteúdos multimídia organizada em três áreas: **NineCast**, **Lourdes360** e **Eventos**.

## Visão geral

A página principal carrega publicações armazenadas no Cloud Firestore e as apresenta em cartões com texto, imagens e vídeos do YouTube.

## Funcionalidades identificadas no código

- Carregamento de publicações da coleção `posts` do Firestore.
- Separação das publicações pelas categorias NineCast, Lourdes360 e Eventos.
- Exibição de título, descrição, autor e data.
- Carrossel de imagens e incorporação de vídeos do YouTube.
- Ação para registrar curtidas e comentários no Firestore.
- Ação para copiar o título de uma publicação.
- Interface administrativa para cadastrar e excluir publicações.

## Tecnologias

- HTML5
- CSS3
- JavaScript com módulos ES
- Firebase Web SDK 12.11.0
- Cloud Firestore
- YouTube Embed

## Estrutura principal

| Arquivo | Finalidade |
|---|---|
| `index.html` | Página pública e seções de conteúdo |
| `style.css` | Estilos e regras responsivas |
| `script.js` | Leitura e renderização das publicações |
| `mn89hrols55.html` | Interface administrativa |
| `admin.css` | Estilos do painel administrativo |
| `admin.js` | Cadastro, listagem e exclusão de publicações |
| `Img/logo.png` | Imagem de identidade visual |

## Como executar

A aplicação depende de um projeto Firebase configurado e de acesso ao Firestore. Abra a página por um servidor HTTP estático ou por uma hospedagem compatível com módulos JavaScript. A abertura direta via `file://` pode impedir o carregamento dos módulos.

A configuração cliente do Firebase fica no código do navegador. Uma chave de API Firebase usada na configuração web não equivale, por si só, a uma senha de servidor; a proteção dos dados depende principalmente das regras do Firestore e das restrições do projeto.

## Segurança — atenção antes de usar em produção

O código do painel administrativo contém operações de criação e exclusão de documentos, mas não implementa uma etapa de autenticação no próprio JavaScript examinado. O acesso efetivo às operações depende das regras configuradas no Firebase, que não estão neste repositório e não puderam ser verificadas nesta auditoria.

Antes de utilizar com dados reais, confirme no Firebase Console que:
- leitura pública está limitada ao que deve ser exibido;
- criação, alteração e exclusão exigem autenticação;
- somente usuários autorizados podem administrar publicações;
- as regras não permitem escrita irrestrita;
- as restrições da chave de API estão adequadas aos serviços utilizados.

Os campos de publicações são inseridos na página por meio de HTML dinâmico. Não permita que conteúdo não confiável seja gravado no Firestore sem validação e tratamento apropriado.

## Demonstração

O endereço de demonstração anteriormente indicado não foi confirmado nesta verificação. Use o repositório como referência até que a URL publicada seja validada.

- [Código-fonte no GitHub](https://github.com/henriq-ycler-js/NineCast-projeto-de-portigues)
