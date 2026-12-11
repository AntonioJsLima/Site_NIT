# Site NIT — Núcleo de Inovação Tecnológica

Aplicação web institucional para apresentar o Núcleo de Inovação Tecnológica (NIT), suas áreas de atuação e conteúdos de referência sobre inovação e propriedade intelectual. O projeto combina navegação por seções, páginas de conteúdo e uma animação de partículas interativa.

## Problema que o projeto aborda

O projeto organiza informações do NIT e caminhos de acesso a políticas, procedimentos e modelos jurídicos em uma interface própria. A proposta é tornar esse conteúdo mais visual e fácil de explorar do que na apresentação atual baseada em SharePoint.

O site é uma interface de apresentação: nos arquivos analisados, não há backend, autenticação nem integração que disponibilize ou processe documentos.

## Principais frentes

1. **Apresentação interativa do NIT** — tela inicial com partículas que formam a logo e reagem ao movimento do cursor.
2. **Informações institucionais** — seção Sobre o NIT e página com o perfil da responsável pelo programa.
3. **Gestão de documentos** — páginas de políticas, procedimentos e modelos de instrumentos jurídicos, com busca e filtros na biblioteca jurídica.

## Fluxo de navegação

```mermaid
flowchart TD
    A[Início: logo interativa] -->|rolagem por Scroll Snap| B[Sobre o NIT]
    B -->|rolagem| C[Gestão de Documentos]
    C --> D[Políticas do NIT]
    C --> E[Procedimentos do NIT]
    C --> F[Modelos de Instrumentos Jurídicos]
    G[Responsável no cabeçalho] --> H[Perfil da responsável]
    D -->|voltar| C
    E -->|voltar| C
    F -->|voltar| C
```

Nas seções da página principal, a rolagem muda a forma de repouso das partículas. Nas páginas individuais, o motor utiliza destinos específicos para a animação de fundo.

## Regras de negócio e decisões técnicas

- A página principal organiza Início, Sobre e Gestão de Documentos em seções com navegação por Scroll Snap.
- Políticas, procedimentos, modelos jurídicos e perfil da responsável são acessados como telas próprias.
- A animação usa a logo do NIT e imagens de referência para calcular destinos das partículas. A interação com o cursor registra seu movimento e aplica forças às partículas.
- A página de modelos jurídicos apresenta **23 cards que representam 25 documentos**. Os Modelos 6, 7 e 8 compartilham um card e são contabilizados como três documentos.
- A busca da biblioteca pesquisa nome, número, identificador e descrição, ignorando diferenças entre letras acentuadas e não acentuadas. Os filtros separam “Modelos de Instrumentos e Finalidades” de “Instrumentos do Marco Legal”.
- Os botões dos documentos jurídicos e dos procedimentos não têm destinos configurados. Os botões de políticas e as ações “Estrutura e Operação” e “Saiba Mais” também não realizam navegação atualmente.
- O link para a fonte da AGU e o perfil da responsável no LinkedIn têm destinos externos configurados. O botão “Contato” está desativado.

## Arquitetura e estrutura de pastas

```text
senai-particles/
├── public/
│   ├── images/                 # Logos, foto e imagens usadas como referência visual
│   ├── favicon.svg
│   └── icons.svg
├── src/
│   ├── assets/
│   │   └── ParticleLogo.tsx    # Motor de partículas com Three.js
│   ├── App.tsx                 # Seções, páginas, navegação e conteúdo
│   ├── App.css                 # Estilos das páginas e componentes
│   ├── index.css               # Estilos globais
│   └── main.tsx                # Inicialização do React
├── index.html
├── package.json                # Dependências e comandos do projeto
├── package-lock.json
├── tsconfig.json
├── tsconfig.app.json
├── tsconfig.node.json
└── vite.config.ts
```

As telas são controladas no `App.tsx` usando o caminho da URL e a History API do navegador; o projeto não utiliza uma biblioteca de roteamento dedicada.

## Tecnologias utilizadas

- **React 19** para a interface.
- **TypeScript** para tipagem do código.
- **Three.js** e **WebGL** para renderizar e animar as partículas.
- **Canvas 2D** para ler pixels das imagens e gerar posições de destino para as partículas.
- **Vite** para desenvolvimento e build.
- **CSS** para layout, responsividade, efeitos de transparência e Scroll Snap.

## Execução local

Requisitos: Node.js e npm instalados.

```bash
npm install
npm run dev
```

O Vite informa no terminal o endereço local para abrir no navegador. Outros comandos disponíveis:

```bash
npm run build
npm run preview
npm run lint
```

`npm run build` executa a verificação de tipos do TypeScript e gera a versão de produção. `npm run preview` serve essa versão localmente após o build. O projeto não possui agendamento de tarefas.

## Segurança e cuidados antes de publicar

- Não incluir credenciais, tokens, senhas ou arquivos de configuração local no repositório.
- Conferir se o `.gitignore` do repositório cobre dependências, builds e arquivos locais antes de publicar.
- Confirmar autorização para publicar a foto e os demais materiais de identidade visual armazenados em `public/images`.
- Revisar o conteúdo institucional e os links externos, inclusive a referência à AGU.
- Os textos dos documentos estão incorporados no código e não vêm de um serviço externo. Os arquivos dos documentos não estão conectados aos cards nesta versão.
- Como o projeto usa caminhos internos para as telas, configurar o fallback de SPA na hospedagem para que o acesso direto ou a atualização nessas rotas carregue a aplicação.

## Valor demonstrado

O projeto demonstra a construção de uma interface institucional com navegação por seções e páginas, uma visualização de partículas interativa e uma biblioteca de conteúdo com busca e filtros. Também evidencia decisões de integração entre React, TypeScript, Three.js e recursos do navegador, mantendo explícitos os pontos que ainda precisam de destinos ou integração documental.
