# Plano do perfil GitHub de Israel Kessler

## Objetivo e público

Em cinco segundos, quem recruta deve conseguir identificar a especialidade de Israel, a vaga que procura e como entrar em contato. Quem quiser avaliar o trabalho técnico deve chegar ao código ou a uma demonstração com um clique.

A primeira entrega é o README do perfil. Depois vêm a bio, os repositórios fixados e as páginas de cada projeto.

## Posicionamento e voz

- Dar prioridade a **Applied AI Engineering**. A formulação proposta foi “Applied AI Engineering - Software Developer & Game Development”. Na primeira versão, usar “Software Developer” na apresentação e “Game Development” como segunda área no banner.
- Apresentar Israel como desenvolvedor brasileiro formado em Jogos Digitais. Manter o inglês do perfil atual como ponto de partida e escrever em primeira pessoa.
- Informar a busca por vaga júnior remota em desenvolvimento de software ou jogos. Manter LinkedIn e e-mail em uma linha, com link mailto funcional.
- Mostrar engenharia de IA por meio de exemplos concretos, como seleção de contexto, uso de ferramentas e revisão de mudanças no Nav. O uso de IA no próprio fluxo de desenvolvimento é outra questão. Antes de incluir uma frase sobre isso, confirmar como Israel delega, revisa e testa o trabalho.
- Usar apenas TypeScript, Python, C#, C++, Unity e Unreal Engine na linha de tecnologias principais. Evitar adjetivos genéricos, níveis de proficiência, gráficos de atividade, streaks e coleções de logotipos.

## Estrutura do README

Manter a apresentação, a disponibilidade e os contatos em cerca de meia tela. A galeria pode continuar abaixo. A ordem deve funcionar também com as imagens desativadas.

1. Banner horizontal com nome, especialidade em destaque e área complementar.
2. Duas frases curtas sobre formação e trabalho atual, seguidas da disponibilidade e dos contatos.
3. Edict em destaque, com descrição, tecnologias, captura da Sophia e link para a demonstração.
4. Quatro projetos em uma tabela de duas colunas, com links, uma frase por projeto e tecnologias essenciais. A primeira linha mostra IA aplicada e a segunda aproxima jogos e software.
5. Uma linha de stack principal.

| Coluna esquerda | Coluna direita |
| --- | --- |
| Nav · agentes para VS Code | Friday · tutoria de idiomas por voz |
| Action Roguelike · gameplay em C++ | KesslerLog · acompanhamento de partidas |

Se a grade ficar apertada em telas estreitas, avaliar uma linha por projeto com prévia à esquerda e texto à direita.

## Curadoria e demonstrações

| Projeto | Evidência pública | Próxima demonstração |
| --- | --- | --- |
| [Edict](https://github.com/itzRaellK/edict-system) | A [demonstração da Sophia](https://github.com/itzRaellK/edict-system/blob/main/docs/reference/assets/readme/sophia.gif) mostra uma consulta a processos com dados fictícios. | Mostrar uma alteração de registro proposta pela Sophia e aprovada por quem usa o app. |
| [Nav](https://github.com/itzRaellK/nav-extension) | O README atual usa Nav. A descrição do repositório ainda menciona NextDev. | Gravar uma tarefa pequena, o uso de uma ferramenta e a revisão do diff no VS Code. |
| [Friday](https://github.com/itzRaellK/friday-voice-tutor) | O [GIF da esfera](https://github.com/itzRaellK/friday-voice-tutor/blob/main/docs/images/orb-speaking.gif) mostra o estado de fala. | Mostrar uma pergunta, a resposta e uma correção com legendas. Deixar o áudio para uma demonstração completa no projeto. |
| [Action Roguelike](https://github.com/itzRaellK/ue5-action-roguelike) | Estudo em Unreal Engine 5 com o curso de Tom Looman. Identificar a origem no perfil. | Capturar o personagem lançando um projétil mágico em uma cena de teste. |
| [KesslerLog](https://github.com/itzRaellK/kesslerlog) | Aplicação web para registrar sessões de jogo. | Iniciar o cronômetro, encerrar a sessão e abrir o histórico com dados fictícios. |

Revisar a seleção sempre que um projeto mudar de nome, escopo ou disponibilidade.

### Projeto privado de agentes

Manter fora do README público enquanto a exposição estiver em avaliação. O próprio plano está em um repositório público quando publicado. Não incluir nomes internos, código, prompts, dados reais ou detalhes confidenciais aqui.

- Definir o que pode ser mostrado sobre agentes, coordenação entre agentes e ferramentas.
- Escolher o nível de acesso entre manter privado, publicar uma demonstração sem código, abrir componentes selecionados ou disponibilizar o código completo.
- Antes de publicar, conferir direitos sobre dependências e materiais, definir permissões de uso e revisar a licença. Tratar o controle de acesso separadamente da licença.
- Preparar uma demonstração isolada com dados fictícios. Só incluir na grade após autorização e revisão do material público.

## Direção visual

Começar com uma composição minimalista que combine grafos de agentes e geometria 3D. Usar um banner SVG local com fundo próprio para funcionar nos dois temas. Manter títulos, descrições e links dos projetos em texto nativo do GitHub.

| Uso | Cores |
| --- | --- |
| Fundo e superfícies | #0D1117 e #161B22 |
| Texto principal e secundário | #E6EDF3 e #8B949E |
| Conexões e detalhes | #58A6FF e #A371F7 |

Referências tipográficas para peças futuras incluem Space Grotesk, Inter e JetBrains Mono. No SVG, escolher fontes com alternativas de sistema. Se uma peça precisar de variantes por tema, usar picture com fallback. Evitar fontes remotas, animação de digitação, decoração em movimento e dependência de serviços de estatísticas.

### Padrão das prévias

- Usar uma captura real do Edict, manter capas vetoriais estáticas na grade e oferecer as demonstrações do Edict e da Friday por link.
- Guardar o banner em assets/branding/ e as capas e gravações em assets/previews/. Usar caminhos relativos e nomes estáveis.
- Para gravações, testar 16:9, 5 a 10 segundos, 12 a 18 fps e até 3 MB por arquivo. Priorizar texto legível, uma ação por clipe e retorno natural ao início.
- Comparar GIF e WebP animado no GitHub. Limitar a duas animações simultâneas na primeira experiência. Preferir capa com link se houver distração, lentidão ou perda de legibilidade.
- Conferir cada quadro em busca de credenciais, caminhos locais, notificações e dados pessoais. Incluir descrição textual e legendas quando o áudio for importante.

## Implementação e critérios de aceite

- [x] Definir a hierarquia com Edict como projeto principal e quatro projetos na grade.
- [x] Montar o README em inglês com banner, destaque, grade, stack e contato.
- [x] Validar arquivos locais, links de projetos e marcação.
- [ ] Revisar no GitHub em temas claro e escuro e em larguras de celular e desktop. Verificar cortes, rolagem horizontal, contraste, ordem de leitura e links com imagens desativadas.
- [ ] Confirmar título, disponibilidade, contatos e descrição do fluxo de trabalho com IA antes de publicar.
- [ ] Gravar as demonstrações, comparar peso e legibilidade e escolher quais incorporar.
- [ ] Alinhar bio e repositórios fixados com a grade. Padronizar READMEs, descrições, tópicos e imagens sociais. Revisar projetos antigos e de estudo individualmente.
