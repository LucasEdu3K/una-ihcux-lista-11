# ReCiclo – Protótipo de Baixa Fidelidade

## Aluno

**Lucas Eduardo C. do Nascimento**

---

## Proposta de Valor

O **ReCiclo** conecta pessoas que querem doar itens que não usam mais com quem precisa deles, de forma simples, local e sustentável. O principal benefício para o usuário é **dar nova vida a objetos que seriam descartados**, reduzindo o lixo urbano e fortalecendo a comunidade ao redor — tudo isso com a satisfação de acompanhar, em tempo real, o impacto ambiental positivo gerado pelas suas ações.

> "Doe o que você não usa. Receba o que você precisa. Cuide do planeta juntos."

---

## Descrição das Telas

### Tela 1 – Feed / Home
Tela inicial do aplicativo. Exibe os itens disponíveis para doação próximos à localização do usuário em formato de cards, com foto, nome do item, distância e estado de conservação. Possui barra de busca, chips de categoria para filtragem rápida e um botão flutuante (FAB) para cadastrar uma nova doação.

### Tela 2 – Filtros de Busca
Painel de busca avançada acessado a partir do botão "Filtros" na Home. Permite ao usuário refinar os resultados por **distância máxima** (slider), **categoria** (checkboxes), **estado de conservação** (chips) e **ordenação** (mais próximo, mais recente, A-Z). Ao final, o botão "Aplicar Filtros" retorna os resultados filtrados para o Feed.

### Tela 3 – Detalhes do Item
Exibe todas as informações de um item selecionado no Feed. Contém carrossel de fotos, título, badge de estado de conservação, localização, avaliações, descrição completa e o perfil resumido do doador (nome, nível Eco e número de doações). Os botões de ação permitem ao usuário demonstrar interesse (abrindo o Chat) ou denunciar o item.

### Tela 4 – Cadastrar Novo Item
Formulário dividido em etapas (passo 1 de 2) para o usuário registrar um item para doação. Inclui upload de fotos, campos de nome, categoria, estado de conservação, descrição e localização. Uma barra de progresso indica em qual etapa o usuário se encontra. Ao final, o botão "Continuar" avança para a revisão e publicação do item.

### Tela 5 – Chat / Mensagens
Interface de conversa direta entre o interessado e o doador. Exibe o histórico de mensagens em bolhas (enviadas e recebidas), com indicador de status online, referência ao item em negociação e campo de texto para novas mensagens. Facilita o combinado de retirada sem expor dados pessoais dos usuários.

### Tela 6 – Perfil + Selos Eco
Área pessoal do usuário com avatar, cidade, estatísticas (doações realizadas, itens recebidos e avaliação média) e botão de edição de perfil. A seção de **Selos Eco** exibe as conquistas desbloqueadas (Iniciante, Reciclador, Guardião) e o próximo selo a ser conquistado, incentivando o engajamento contínuo. Há também um histórico das doações realizadas.

### Tela 7 – Impactômetro ⭐ Extra
Tela de gamificação ambiental que mostra, de forma visual, o impacto positivo acumulado pelo usuário: quilos de CO₂ evitados (gauge circular), equivalências concretas (árvores plantadas, km não percorridos, litros de água poupados) e um gráfico de barras com a evolução mensal. Possui botão para compartilhar o impacto nas redes sociais.

### Tela 8 – Fluxo de Denúncia ⭐ Extra
Modal acionado a partir da Tela de Detalhes. Exibe o item sendo reportado e uma lista de motivos de denúncia (produto ilegal, informações falsas, conteúdo ofensivo, spam, outros). O usuário pode adicionar detalhes adicionais em um campo de texto e confirmar o envio. Após a denúncia, o sistema notifica os moderadores e o usuário recebe uma confirmação.

### Tela 9 – Empty State ⭐ Extra
Estado exibido quando nenhum item é encontrado para a busca ou filtro aplicado. Apresenta uma ilustração, a mensagem "Nenhum item encontrado na sua região" e sugestões ativas para o usuário (ampliar a distância, mudar categoria ou criar um alerta). O botão principal convida o usuário a ativar uma notificação para quando o item aparecer na região.

---

## Jornada Principal

> **Objetivo:** O usuário abre o app pela primeira vez e conclui um interesse em uma doação.

```
1. Abertura do app
   └── Tela 1 (Home/Feed) carrega com itens próximos à localização

2. Exploração
   ├── Usuário rola o Feed visualizando os cards de itens disponíveis
   └── [Opcional] Toca em "Filtros" → Tela 2 (Filtros)
         └── Define distância, categoria e estado → "Aplicar Filtros" → volta ao Feed

3. Seleção do item
   └── Toca em um card → Tela 3 (Detalhes do Item)
         └── Visualiza fotos, descrição e perfil do doador

4. Demonstração de interesse
   └── Toca em "Tenho interesse!" → Tela 5 (Chat)
         └── Envia mensagem ao doador combinando a retirada

5. Conclusão
   └── Doador confirma no chat → Retirada agendada ✓
```

**Fluxo resumido:**
`Home → (Filtros) → Detalhes → Chat → Combinado de retirada`

---

## Telas Extras Implementadas

| Tela | Descrição |
|------|-----------|
| Impactômetro | Visualização do impacto ambiental positivo do usuário |
| Denúncia | Fluxo completo para reportar itens impróprios |
| Empty State | Estado vazio com sugestões quando não há resultados |

---

## Tecnologias e Ferramentas

- Protótipo desenvolvido em **PDF** com wireframes em tons de cinza
- Linguagem visual: caixas para imagens, linhas para texto, ícones básicos
- Fluxo de navegação indicado por setas tracejadas entre as telas

---

*Atividade de UX/UI – Protótipo de Baixa Fidelidade | ReCiclo App*
