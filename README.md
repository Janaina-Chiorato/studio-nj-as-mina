# Studio NJ – As Mina

<p align="center">
  <img src="imagens/logo-studio-nj.jpeg" alt="Logo do Studio NJ – As Mina" width="140">
</p>

<p align="center">
  Site institucional de um studio de beleza em Fortaleza – CE, com catálogo de serviços, painel administrativo e a assistente virtual Mina.
</p>

<p align="center">
  <a href="https://janaina-chiorato.github.io/studio-nj-as-mina/"><strong>Acessar o site</strong></a>
  ·
  <a href="https://github.com/Janaina-Chiorato/studio-nj-as-mina">Repositório</a>
</p>

## Sobre o projeto

O site apresenta os serviços, a equipe, os trabalhos e o ambiente do **Studio NJ – As Mina**. Também permite enviar solicitações de atendimento, conversar com a equipe pelo WhatsApp e consultar a assistente virtual Mina.

A interface utiliza as cores preto, dourado, bronze e branco da identidade visual do Studio. O projeto foi desenvolvido com HTML, CSS e JavaScript, com integração ao Supabase para dados, autenticação e imagens, e ao n8n para o atendimento da Mina.

Este repositório contém a versão estática utilizada na publicação pelo **GitHub Pages**. Os arquivos que vieram da pasta `dist` do pacote exportado estão diretamente na raiz deste repositório.

## Funcionalidades

### Site público

- Layout responsivo para celulares, tablets e computadores.
- Catálogo de serviços com categorias, busca e preços.
- Exibição de profissionais, especialidades e biografias.
- Divulgação de promoções.
- Galeria de trabalhos com filtros e ampliação de imagens.
- Apresentação do espaço do Studio.
- Endereço, horários, mapa e links de contato.
- Botões de atendimento pelo WhatsApp.
- Formulário de solicitação de atendimento integrado ao Supabase.
- Janela de conversa da assistente virtual Mina.

### Painel administrativo

A área administrativa fica em [`/admin/`](https://janaina-chiorato.github.io/studio-nj-as-mina/admin/) e utiliza autenticação do Supabase e verificação de administrador.

O painel reúne recursos para gerenciar:

- Informações do estabelecimento e horários.
- Serviços e preços.
- Profissionais.
- Promoções e avisos.
- Imagens da galeria e do espaço.
- Textos configuráveis do site.
- Solicitações recebidas e seus status.

O acesso depende de uma conta autorizada; abrir a página de login não concede permissões administrativas.

### Assistente virtual Mina

A Mina utiliza o pacote oficial `@n8n/chat` para enviar mensagens ao agente configurado no n8n. A interface mantém o contexto da conversa enquanto a página permanece aberta, inclusive ao fechar e reabrir a janela.

O agente foi preparado para consultar serviços, preços, profissionais e horários e registrar interesses de atendimento com a confirmação da pessoa atendida.

**Solicitações e interesses não representam agendamentos confirmados. A confirmação do atendimento é feita pela equipe do Studio.**

O funcionamento do chat depende do webhook de produção, da publicação do workflow e da permissão de origem no n8n.

## Tecnologias

| Tecnologia | Utilização |
| --- | --- |
| HTML5 | Estrutura das páginas e formulários. |
| CSS3 | Identidade visual, estilos e responsividade. |
| JavaScript com módulos ES | Interações, validações e integrações. |
| Supabase Database | Dados do catálogo, conteúdo e solicitações. |
| Supabase Auth | Autenticação da área administrativa. |
| Supabase Storage | Armazenamento das imagens enviadas pelo painel. |
| Supabase JavaScript | Acesso autenticado aos recursos do painel. |
| n8n e `@n8n/chat` | Integração com o agente de atendimento da Mina. |
| WhatsApp e Google Maps | Contato e localização. |
| Git e GitHub Pages | Versionamento e hospedagem dos arquivos estáticos. |

Não há etapa de compilação nem necessidade de executar `npm install` para servir os arquivos desta versão. O chat carrega seu pacote por CDN; as integrações externas precisam de conexão com a internet.

## Organização dos arquivos

| Arquivo ou pasta | Responsabilidade |
| --- | --- |
| [`index.html`](index.html) | Página pública do Studio. |
| [`style.css`](style.css) e [`script.js`](script.js) | Estilos gerais e inicialização do site. |
| [`config.js`](config.js) e [`api.js`](api.js) | Configurações públicas e comunicação com a API do Supabase. |
| [`servicos.js`](servicos.js) | Catálogo, categorias, busca e preços. |
| [`conteudo.js`](conteudo.js) e [`textos-site.js`](textos-site.js) | Aplicação do conteúdo dinâmico e textos editáveis. |
| [`galeria.js`](galeria.js) e [`espaco.js`](espaco.js) | Galeria de trabalhos e apresentação do ambiente. |
| [`horarios.js`](horarios.js) e [`horario.js`](horario.js) | Tratamento e apresentação dos horários. |
| [`formulario.js`](formulario.js) | Validação e envio das solicitações. |
| [`integracoes.js`](integracoes.js) e [`mina.css`](mina.css) | Integração e personalização da Mina. |
| [`admin/`](admin/) e [`admin.html`](admin.html) | Entradas da área administrativa. |
| [`admin.js`](admin.js), [`admin-api.js`](admin-api.js), [`admin-config.js`](admin-config.js), [`admin-modelo.js`](admin-modelo.js) e [`admin.css`](admin.css) | Interface, regras e acesso aos dados do painel. |
| [`admin-imagens.js`](admin-imagens.js) | Validação e preparação dos arquivos de imagem. |
| [`conteudo-fallback.js`](conteudo-fallback.js) e [`servicos-fallback.js`](servicos-fallback.js) | Conteúdo de reserva para apresentação. |
| [`imagens/`](imagens/) | Imagens que acompanham o site. |
| [`vendor/`](vendor/) | Biblioteca do Supabase e sua licença. |
| [`sw.js`](sw.js) | Cache de recursos estáticos. |
| `.nojekyll` | Arquivo usado na publicação estática. |

## Executar localmente

### Com Visual Studio Code e Live Server

1. Instale o Git e tenha o Visual Studio Code disponível.
2. Clone o repositório:

   ```bash
   git clone https://github.com/Janaina-Chiorato/studio-nj-as-mina.git
   cd studio-nj-as-mina
   ```

3. Abra a pasta no VS Code.
4. Com a extensão **Live Server** instalada, clique com o botão direito em `index.html` e escolha **Open with Live Server**.
5. Use o endereço exibido pela extensão para navegar e testar.

Nesta cópia do repositório, `index.html` já está na raiz: não é necessário entrar em uma pasta `dist`.

### Alternativa com Python

Se o Python estiver instalado, execute na raiz do repositório:

```bash
python -m http.server 5500
```

Acesse [http://localhost:5500/](http://localhost:5500/). A área administrativa fica em [http://localhost:5500/admin/](http://localhost:5500/admin/).

Utilize um servidor HTTP local para que os módulos JavaScript sejam carregados corretamente.

## Integrações e configuração

### Supabase

As configurações públicas utilizadas pelo catálogo e pelo painel estão em `config.js`, incluindo o objeto `CONFIG_CATALOGO`, reexportado em `admin-config.js`.

Entre as tabelas utilizadas pelo site e pelo painel estão:

| Tabela | Finalidade |
| --- | --- |
| `studio` | Dados do estabelecimento. |
| `servicos` | Catálogo, categorias e preços. |
| `profissionais` | Perfis da equipe. |
| `promocoes` | Ofertas e campanhas. |
| `galeria` | Trabalhos e fotos do espaço. |
| `horarios_funcionamento` | Dias e horários de atendimento. |
| `contatos` | Solicitações e interesses registrados. |
| `admins` | Identificadores dos usuários autorizados a administrar. |
| `avisos` | Comunicados do estabelecimento. |
| `configuracoes` | Textos e configurações de conteúdo. |

As imagens enviadas pelo painel utilizam o bucket `site-imagens`.

O banco, as políticas RLS e as permissões do Storage são configurados no Supabase. Clonar os arquivos deste repositório não cria esses recursos. O conteúdo de reserva ajuda na apresentação, mas não substitui o banco no envio de solicitações ou nas operações do painel.

Utilize apenas a chave publicável apropriada no navegador. Chaves secretas, `service_role`, senhas e tokens de serviços devem permanecer fora dos arquivos públicos.

### n8n e Mina

O endereço do webhook é definido em `CONFIG.N8N_CHAT_URL`, em `config.js`. O navegador envia as mensagens para esse endpoint; o agente e suas ferramentas são executados no n8n.

Para atender ao site publicado, confira no Chat Trigger:

- Modo **Embedded Chat**.
- Webhook de produção correspondente à configuração do site.
- Workflow publicado.
- Origem do GitHub Pages permitida em **Allowed Origins (CORS)**.

A origem do site publicado é:

```text
https://janaina-chiorato.github.io
```

O campo de origem não inclui o caminho `/studio-nj-as-mina/`. Para testar o chat localmente, a origem local usada no teste também precisa estar permitida.

As automações de notificação ao Telegram são mantidas no ambiente n8n/Supabase e dependem da configuração desses serviços. Este repositório não contém o workflow nem as credenciais do bot.

### Mudança de endereço

Ao migrar a hospedagem, revise as referências de URL em `config.js`, o código que gera URLs de retorno do painel, os endereços autorizados no Supabase Auth e as origens permitidas no n8n.

No GitHub Pages, o site utiliza o prefixo `/studio-nj-as-mina/`. Preserve esse prefixo nos links internos e os caminhos relativos das imagens e dos módulos.

## Publicação e atualização

A configuração adotada no GitHub Pages é:

| Opção | Valor |
| --- | --- |
| Source | Deploy from a branch |
| Branch | `main` |
| Pasta | `/(root)` |

Para revisar, abra **Settings > Pages** no repositório.

Após editar e verificar os arquivos, execute na raiz do repositório:

```bash
git status
git add .
git commit -m "Atualizar site Studio NJ - As Mina"
git push origin main
```

Revise os arquivos mostrados por `git status` antes do commit. O envio para a branch de publicação inicia a atualização do GitHub Pages. O andamento pode ser acompanhado na aba **Actions**.

Se a versão anterior continuar aparecendo, aguarde a conclusão da publicação e atualize a página com **Ctrl + F5**.

### O que precisa de uma nova publicação?

| Alteração | Como chega ao site |
| --- | --- |
| HTML, CSS, JavaScript ou imagens incluídas no repositório | Enviar os arquivos atualizados para a branch de publicação. |
| Conteúdo salvo pelo painel no Supabase | É consultado pelo site; pode exigir atualizar a página. |
| Workflow ou respostas da Mina | Aplicar a mudança no n8n e publicar a versão correspondente. |
| Projeto editado em outro ambiente | Exportar e conciliar os arquivos com este repositório antes de enviar ao GitHub. |

A cópia publicada no GitHub Pages e a cópia de desenvolvimento em outro ambiente não possuem sincronização automática de arquivos.

## Roteiro de verificação

Antes de divulgar uma atualização, verifique:

- Navegação e menu em celular e computador.
- Carregamento das imagens, profissionais e promoções.
- Busca e filtros do catálogo e da galeria.
- Links do WhatsApp e localização.
- Validação do formulário e registro da solicitação no painel.
- Login administrativo e a operação editada.
- Abertura, fechamento e envio de mensagens pela Mina.
- Consulta de preços e horários pelo chat.
- Registro de interesse com dados fictícios autorizados e notificação correspondente.
- Mensagens de erro no console do navegador.

Este roteiro orienta a validação de cada publicação; sua presença no README não significa que os testes foram executados em todas as versões.

## Documentação de apoio

- [Publicação pelo GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [Chat Trigger do n8n](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-langchain.chattrigger/)

## Autoria

Desenvolvido por **Janaina Chiorato**, estudante de Análise e Desenvolvimento de Sistemas e proprietária do Studio NJ – As Mina, com apoio de ferramentas de inteligência artificial no desenvolvimento e na revisão do projeto.

[Perfil no GitHub](https://github.com/Janaina-Chiorato)
