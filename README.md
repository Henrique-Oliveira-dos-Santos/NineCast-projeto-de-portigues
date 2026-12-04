# NineCast — Mídia Lourdes Ramalho

Projeto web demonstrativo de uma plataforma de publicações multimídia, desenvolvido para explorar interfaces web e integração com Firebase e Cloud Firestore.

<sub><strong>Estado:</strong> projeto de portfólio/estudo. Não está atualmente em utilização como serviço ativo.</sub>

## Visão geral

A aplicação organiza conteúdos em três áreas: **NineCast**, **Lourdes360** e **Eventos**. A página principal consulta publicações no Cloud Firestore e apresenta cartões com informações e recursos multimídia.

## Funcionalidades presentes no código

- Leitura de publicações da coleção `posts` do Cloud Firestore.
- Separação de conteúdo por categoria.
- Apresentação de título, descrição, autor e data.
- Exibição de imagens e incorporação de vídeos do YouTube.
- Registro de interações de curtida e comentários no Firestore.
- Ação para copiar o título de uma publicação.
- Interface administrativa para cadastrar e excluir publicações.

## Tecnologias

- **HTML5:** estrutura das páginas.
- **CSS3:** estilos e apresentação responsiva.
- **JavaScript ES Modules:** lógica da aplicação.
- **Firebase Web SDK 12.11.0:** integração com os serviços Firebase.
- **Cloud Firestore:** armazenamento e consulta de publicações.
- **YouTube Embed:** exibição de vídeos incorporados.

## Estrutura principal

| Caminho | Responsabilidade |
|---|---|
| `index.html` | Página principal e áreas de conteúdo |
| `style.css` | Estilos da interface |
| `script.js` | Consulta e renderização de publicações e interações |
| `mn89hrols55.html` | Página da interface administrativa |
| `admin.css` | Estilos da interface administrativa |
| `admin.js` | Operações de cadastro e exclusão no Firestore |
| `Img/logo.png` | Imagem de identidade visual |

## Como executar

A versão presente no repositório foi construída para ser servida por HTTP, com suporte a módulos JavaScript.

1. Clone ou baixe o repositório.
2. Configure um projeto Firebase próprio para testes.
3. Ajuste a configuração cliente do Firebase no código para o projeto de teste.
4. Sirva os arquivos por um servidor HTTP estático.
5. Configure as regras do Firestore antes de permitir qualquer operação de escrita.

Abrir diretamente por `file://` pode impedir o carregamento dos módulos JavaScript.

## Estado e limites conhecidos

Este repositório documenta o código de uma versão demonstrativa. O projeto não está atualmente em operação como serviço e não deve ser apresentado como uma plataforma ativa ou pronta para produção.

A configuração cliente do Firebase está no código do navegador. Esse tipo de configuração identifica o projeto Firebase, mas não substitui a proteção dos dados. As regras do Firestore e as permissões administrativas precisam ser verificadas separadamente antes de qualquer reutilização.

Na versão de código revisada, a interface administrativa chama operações de criação e exclusão do Firestore, mas não contém uma etapa de autenticação própria no JavaScript analisado. A autorização efetiva depende das regras configuradas no Firebase, que não são armazenadas neste repositório e não foram verificadas nesta revisão.

Além disso, os campos das publicações são inseridos na página por meio de HTML dinâmico. Antes de reutilizar a aplicação com conteúdo fornecido por terceiros, implemente validação e tratamento seguro dos dados para evitar injeção de HTML.

## O que uma próxima versão exigiria

- Autenticação real para a área administrativa.
- Regras do Firestore restritivas e testadas.
- Validação e sanitização dos dados recebidos.
- Revisão dos fluxos de erro e estados vazios.
- Testes com um projeto Firebase isolado.

## Repositório

[**Consultar o código-fonte no GitHub**](https://github.com/henriq-ycler-js/NineCast-projeto-de-portigues)

---

Projeto demonstrativo desenvolvido por Henrique Oliveira dos Santos.
