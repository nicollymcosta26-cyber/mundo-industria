# Mundo Indústria

Protótipo do onboarding gamificado de 30 dias do Sistema Indústria (CNI, SESI, SENAI e IEL).

A pessoa cria um avatar 3D, entra pelo Edifício Roberto Simonsen e percorre um mapa 3D com seis mundos: Hub CNI, SESI, SENAI, IEL, Sua Diretoria e Vida na Sede. Cada dia tem uma missão em três etapas (assistir, praticar e aplicar), destravada pelo check-in no encontro presencial. A cada cinco dias há um chefe de fase que vale um carimbo no passaporte.

## Como abrir

- **No computador:** baixe o repositório e abra o `index.html` no navegador. Não precisa instalar nada.
- **Como site:** em *Settings → Pages*, escolha a branch `main` e a pasta raiz. O jogo fica em `https://nicollymcosta26-cyber.github.io/mundo-industria/`.

O avatar e o mapa 3D usam three.js, carregado de um CDN. Sem WebGL, o mapa volta para a versão em pixel art e os dias continuam clicáveis.

## O que tem no jogo

- **Abertura e entrada em 3D:** a ilha do Mundo Indústria gira atrás do título. Depois do avatar, o Guia Simonsen recebe a pessoa na frente do Edifício Roberto Simonsen, e a câmera voa até o mapa.
- **Avatar 3D:** 12 abas de personalização: pele, rosto (olhos, boca, sardas), 14 cabelos em 12 cores, barba, 9 roupas, calça e calçado, tatuagens, chapéus, brincos e acessórios (mochila, relógio, cachecol, bolsa, gravata-borboleta), óculos, crachá da casa e itens que se ganham com carimbos.
- **Mapa 3D como hub:** cada mundo tem seu marco.
  - CNI: fábricas.
  - SESI: saúde e segurança.
  - SENAI: escola e tecnologia.
  - IEL: carreira.

  Ao lado do mapa ficam a missão de hoje, as missões secundárias de integração (crachá, padrinho ou madrinha, almoço com outra casa) e a meta da turma. No celular, o mapa pode ser arrastado.
- **Missões:** quizzes com combo e placar lateral, "faz ou não faz" com arrastar, ordenação e chefes com tempo e energia. Cada dia vale até três estrelas.
- **Passaporte:** reúne nível, carimbos, conquistas com ícones, jornada de 30 dias, afinidade com as casas, pontos para revisar e certificado.
- **Extras:** sons 8-bit, que podem ser desligados no botão de som, e modo CRT.

O progresso fica salvo no próprio navegador (`localStorage`). O botão *Recomeçar*, no mapa, zera tudo.

## O que não está aqui

O Telão do facilitador e o Painel RH são páginas separadas e de uso interno. Por isso, ficam fora deste repositório público. As médias da turma que aparecem no jogo são simuladas para demonstração.
