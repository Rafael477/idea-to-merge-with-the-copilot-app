# Da Ideia ao Merge no App Copilot

_Leve uma ideia de uma sessão até um pull request integrado (merge) — inteiramente no App GitHub Copilot — enquanto constrói um pequeno aplicativo de favoritos._

## Bem-vindo

- **Para quem é**: Desenvolvedores que desejam executar um fluxo de trabalho completo do GitHub sem sair do App GitHub Copilot.
- **O que você aprenderá**: Instruções personalizadas, sessões de agente, merge de agente e telas (canvases) para visualização e planejamento — os movimentos principais do App Copilot.
- **O que você construirá**: **Aplicativo Gerenciador de Favoritos da Mona** — um pequeno aplicativo **Astro** que salva cada URL com um slug curto gerado (como `mona-7fk2`), persistido no navegador com `localStorage`.
- **Pré-requisitos**:
  - Uma assinatura do GitHub Copilot (Free, Pro, Pro+, Business ou Enterprise) — você instalará e fará login no **App GitHub Copilot** na Etapa 1.
  - **Node.js 22.23.4+ e npm** instalados localmente (exigido pelo Astro 7; usado para executar o aplicativo na Etapa 4).
  - Familiaridade básica com issues e pull requests do GitHub.
- **Duração**: Aproximadamente **55 minutos**; reserve um pouco mais de tempo na sua primeira execução.

Neste exercício, você irá:

1. Criar um item de trabalho (**issue**) a partir de uma sessão.
2. Definir as regras do projeto em **`.github/copilot-instructions.md`** na branch `main`.
3. Construir o aplicativo de favoritos em uma **sessão dedicada**, depois abrir, **revisar e integrar (merge)** o pull request — fechando automaticamente a issue vinculada.
4. Visualizar o aplicativo em execução em uma **tela do navegador** e enviar sua comprovação.
5. Planejar o próximo lançamento em uma **tela do editor** e transformá-lo em issues rastreadas.

## Para leitura adicional

- Explore o [GitHub Copilot Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion) para seleção e orquestração de modelos.

### Como iniciar este exercício

Basta copiar o exercício para a sua conta, dar ao seu Octocat favorito (Mona) **cerca de 20 segundos** para preparar a primeira lição e, em seguida, **atualizar a página**.

[![](https://img.shields.io/badge/Copiar%20Exerc%C3%ADcio-%E2%86%92-1f883d?style=for-the-badge&logo=github&labelColor=197935)](https://github.com/new?template_owner=skills&template_name=idea-to-merge-with-the-copilot-app&owner=%40me&name=skills-idea-to-merge-with-the-copilot-app&description=Exercise:+Idea+to+Merge+with+the+Copilot+App&visibility=public)

<details>
<summary>Está com problemas? 🤷</summary><br/>

Ao copiar o exercício, recomendamos as seguintes configurações:

- Para o proprietário (owner), escolha sua conta pessoal ou uma organização para hospedar o repositório.

- Recomendamos a criação de um repositório público, já que repositórios privados consumirão minutos do GitHub Actions.

Se o exercício não estiver pronto em 20 segundos, verifique a aba [Actions](../../actions).

- Verifique se há algum trabalho (job) em execução. Às vezes, ele simplesmente leva um pouco mais de tempo.

- Se a página mostrar um trabalho com falha, por favor, registre uma issue. Legal, você encontrou um bug! 🐛

</details>

---

&copy; 2026 GitHub &bull; [Código de Conduta](https://www.contributor-covenant.org/version/2/1/code_of_conduct/code_of_conduct.md) &bull; [Licença MIT](https://gh.io/mit) &bull; Fontes: [Monaspace](https://github.com/githubnext/monaspace) ([OFL 1.1](./public/fonts/LICENSE.txt))