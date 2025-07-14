# Projeto Agenda Neurodivergentes
* ## INTRODUÇÃO
    Nos últimos anos a sociedade em geral começou a dar bastante atenção a doenças mentais, um assunto que está bem em alta são os neurodivergentes, mas o que é uma pessoa neurodivergente.
    
    Neurodivergentes são indivíduos cujo funcionamento neurológico ou desenvolvimento cognitivo se desvia do que é considerado típico ou padrão. Isso pode se manifestar em condições como Transtorno do Espectro Autista (TEA), dislexia e Transtorno do Déficit de Atenção com Hiperatividade (TDAH).
    
    O termo ‘neurodivergência’ faz menção a um indivíduo, enquanto neurodiversidade se refere a um grupo de pessoas. Não se trata de um termo médico, mas de uma palavra que gera identidade.

    De acordo com o Centro de Controle e Prevenção de Doenças dos Estados Unidos (CDC), a prevalência global do autismo é estimada em cerca de uma a cada 160 crianças. No Brasil não existem dados precisos sobre a prevalência do autismo, mas estima-se que a condição afete aproximadamente 1% da população mundial.

    Com relação ao TDAH, a Organização Mundial da Saúde (OMS) estima que a condição afete entre 5% e 7% das crianças, em idade escolar, em todo o mundo. Assim como no autismo, informações sobre a prevalência do TDAH no Brasil também são limitadas.

## 1.Declaração do problema

Pessoas com TDAH frequentemente enfrentam dificuldades para:
* Organizar tarefas diárias
* Manter o foco em atividades importantes
* Lembrar de compromissos
* Priorizar atividades
* Evitar procrastinação
* Controlar gastos financeiros
* impulsividade

## 2.Declaração da Solução

Uma aplicação de agenda especializada que oferecerá:
- Lembretes persistentes e personalizáveis
- Sistema de priorização visual
- Quebra de tarefas complexas em subtarefas
- Auxilio na organização de planos de estudo

## 3.Requisitos de Alto Nível

### Funcionais
1. Priorizar tarefas por nível de urgência(alta, média, baixa)
2. Design prático e intuitivo
3. Sistemas de lembrete multiplataforma
4. Gerenciador de planos de estudo
5. Cronômetros personalizados para estudos como o pomodoro
6. O sistema deve permitir cadastrar tarefas com data e hora.
7. Interface visualmente interativa 
8. definir quantidade de adiamentos de tarefas 

### Não Funcionais
1. Tempo de resposta inferior a 2 segundos
2. Interface acessível para pessoas com daltonismo 
3. O sistema deve ter modo de alto contraste para usuários com sensibilidade visual
4. O sistema utilizará alertas personalizados para pessoas com sensibilidade auditiva
5. Emitir mais de uma notificação para a mesma tarefa
6. Integração multiplataforma

## 4 Histórias de Usuário

### 1-Priorizar tarefas por nível de urgência(alta, média, baixa)
- "Como usuário com TDAH, **eu quero** poder definir o nível de urgência das minhas tarefas para saber qual fazer primeiro."

*  Critérios de Aceitação (Funcionalidades Implementadas)

1.1. Definição de Urgência
 * Opções de prioridade:

    * Alta (Vermelho 🔴): Tarefas críticas (ex.: prazos curtos, compromissos inadiáveis).
    * Média (Amarelo 🟡): Tarefas importantes, mas flexíveis (ex.: estudar para prova na próxima semana).
    * Baixa (Verde 🟢): Tarefas sem urgência (ex.: organizar armário).

 * Como atribuir:

    * Seleção via dropdown no cadastro/edição da tarefa.
    * Atalho rápido (ex.: toque longo na tarefa + ícones de cores).

1.2. Visualização Diferenciada
 * Cores e Ícones:

   * Tarefas alta prioridade devem ter borda vermelha e ícone de exclamação (❗).
   * Tarefas média prioridade ficam com fundo amarelo claro.
   * Tarefas baixa prioridade têm ícone de folha (🍃) e fonte mais clara.

 * Ordenação Automática:

   * Lista padrão exibe sempre: Alta → Média → Baixa.
   * Opção de filtrar por prioridade (ex.: mostrar só "Altas").

1.3. Integração com Outras Funcionalidades
 * Lembretes:

   * Tarefas altas disparam lembretes 2x mais frequentes (ex.: a cada 1h vs. 2h para médias).

### 2-Design Prático e Intuitivo
- Como usuário com dislexia, eu tenho dificuldade em lidar com muitas informações ao mesmo tempo, queria utilizar um sistema com design simples e intuitivo para que eu não tenha dificuldade em aprender a utiliza-lo.

* Critérios de Aceitação (Princípios de Design)
2.1. Simplificação Visual

 * Layout Limpo:

    * Máximo de 3 elementos principais por tela (ex.: lista de tarefas + botão de adicionar + filtro).
    * Espaçamento amplo entre itens (mínimo de 1.5x a altura da fonte).

 * Hierarquia Clara:
    * Títulos em fontes sans-serif (ex.: Arial, Open Dyslexic).
    * Destaque para ações primárias (ex.: botão "+" sempre fixo no canto inferior direito).

2.2. Tipografia e Cores
 * Fontes Acessíveis:

    * Opção de usar OpenDyslexic ou Arial (sem serifas, maior espaçamento entre letras).
    * Tamanho padrão de fonte: 16px (ajustável até 22px).

 * Contraste:

    * Fundo branco/bege claro com texto preto/azul escuro (taxa de contraste ≥ 4.5:1).
    * Nenhum texto sobre imagens ou cores vibrantes.

2.3. Navegação Intuitiva
 * Fluxo Linear:

   * Telas com no máximo 2 níveis de profundidade (ex.: lista → detalhes da tarefa).
   * Menu inferior fixo com ícones + rótulos textuais (ex.: 🏠 Início, 📅 Calendário).

 * Consistência:

   * Mesma posição para ações similares em todas as telas (ex.: "Salvar" sempre no canto superior direito).

### 3-Sistemas de lembrete multiplataforma
- "Utilizo moto como meio de transporte, em dias de chuva não acho seguro sair com o meu notebook na mochila, gostaria que eu pudesse ter acesso aos meus lembretes pelo meu celular, já que é mais fácil e pratico do que ter que levar meu notebook toda vez que sair de casa."

* Critérios de Aceitação (Funcionalidades Implementadas)
3.1. Sincronização em Tempo Real

 * Multiplataforma:

    * Dados sincronizados automaticamente entre app mobile (Android/iOS) e versão web.
    * Suporte a offline-first: Editar lembretes sem internet, com sincronização quando houver conexão.

 * Tecnologias:

    * Backend: Firebase Realtime Database ou API com WebSockets para sincronização instantânea.
    * Mobile: SQLite para armazenamento local (modo offline).

3.2. Notificações Inteligentes
 * Push Notifications:

    * Alertas no celular mesmo com o app em segundo plano (usando Firebase Cloud Messaging ou OneSignal).
    * Personalização de horários (ex.: lembrete 1h antes + 10 min antes do evento).
    * SMS para Casos Críticos:
    * Opção de enviar lembrete via SMS (útil quando o usuário não tem internet).

3.3. Design Adaptável
 * Responsividade:

    * Versão mobile com UI simplificada (botões maiores, menos informações por tela).
    * Versão web com funcionalidades extras (ex.: relatórios detalhados).

### 4-Gerenciador de planos de estudo

- "Como usuário portador de autismo, eu tenho muita dificuldade para organizar meus estudos. Gostaria de um aplicativo que me ajudasse a montar um plano de estudos que os horários sejam compatíveis com os meus compromissos na agenda."

* Critérios de Aceitação (Funcionalidades Implementadas)
4.1. Integração com Agenda Existente
 * Sincronização Automática:

    * Conectar com Google Calendar/Outlook para evitar conflitos de horários.
    * Bloquear automaticamente períodos marcados como "compromissos".

 * Visualização Unificada:

    * Mostrar compromissos e sessões de estudo na mesma linha do tempo (cores distintas).

4.2. Criação de Planos de Estudo Personalizados
 * Assistente de Configuração:
  * Passo a passo guiado para definir:

    * Matérias/tópicos
    * Dificuldade de cada assunto (⭐ Fácil a ⭐⭐⭐⭐⭐ Difícil)
    * Horários preferenciais (manhã/tarde/noite)

 *Geração Automática:
  * Algoritmo que distribui matérias evitando sobrecarga cognitiva:
    * Sessões curtas (25-40 minutos)
    * Intervalos fixos (5-15 min)
    * Matérias difíceis nos horários de maior produtividade (configurável).

4.3. Adaptação a Necessidades Específicas

 * Rotinas Previsíveis:
  * Opção de repetir o mesmo horário para certas matérias (ex.: Matemática sempre às 14h).
 * Sensibilidade Sensorial:
  * Personalizar:

   * Cor de fundo das sessões
   * Som de notificação (ou vibração apenas)
   * Intensidade de lembretes

### 5-Cronômetros personalizados para estudos como o pomodoro
- "Sou universitário, curso engenharia da computação e possuo TDAH, por ser um curso complexo e com varias matérias eu tenho uma dificuldade em manter o foco, eu queria que o software tivesse a opção de estudar utilizando técnicas de estudos especificas para pessoas com dificuldade em concentração, gosto bastante de estudar utilizando a técnica pomodoro, gostaria que o sistema me oferecesse essa função."

* Critérios de Aceitação (Funcionalidades Implementadas)

5.1. Modo Pomodoro Personalizável

 * Configurações Flexíveis:

    * Tempo padrão: 25min estudo + 5min pausa (ajustável em incrementos de 5min).
    * Pausas longas automáticas: 15min a cada 4 ciclos.

 * Controle de Fluxo:

   * Botão de pausa emergencial (para interrupções inesperadas).
   * Opção de "pausa flexível" (o usuário define quando retornar).

5.2. Integração com o Plano de Estudos

 * Associação a Matérias:

   * Vincular cada sessão Pomodoro a uma matéria específica (ex.: "Algoritmos – 2 Pomodoros").
   * Barra de progresso por disciplina (ex.: ▰▰▱▱▱ 2/5 sessões concluídas).

 * Adaptação à Dificuldade:

  * Sugerir tempos diferentes por matéria:

   * Matérias difíceis: 20min estudo + 10min pausa.
   * Matérias práticas: 30min estudo + 5min pausa.

5.3. Alertas Sensoriais
 * Notificações Multimodais:

   * Visual: Tela muda de cor (verde → vermelho no fim do tempo).
   * Auditivo: Sons distintos para início/fim (configurável: campainha, natureza).
   * Vibração (para celular).

* Modo "Foco Máximo":

   * Esconde todas as notificações externas durante o Pomodoro.

### 6-O sistema deve permitir cadastrar tarefas com data e hora.
- "Sou usuário e apenas adicionar a tarefa por data não é o suficiente, gostaria de poder definir a data e hora limite para concluir uma tarefa"

* Critérios de Aceitação (Funcionalidades Implementadas)
6.1. Interface de Cadastro

 * Campos Obrigatórios:

   * Data (DD/MM/AAAA) com seletor visual (date picker).
   * Hora (HH:MM) em formato 24h ou AM/PM (configurável).

 * Valores Padrão:

   * Data: Dia atual.
   * Hora: Próxima hora redonda (ex.: se agora são 14:23, sugere 15:00).

6.2. Validações

 * Impedir Datas Passadas:

   * Bloquear seleção de dias/horas anteriores ao momento atual (exceto para tarefas recorrentes).

 * Formato Consistente:

   * Máscara automática (ex.: digitar "020624" → transforma em "02/06/2024").

6.3. Visualização na Agenda
 * Lista Diária:

Ordenar tarefas por hora (ex.:

`08:00 - Café da manhã  `
`10:30 - Reunião com orientador  `
`14:00 - Estudar cálculo  `

* Destaque para Tarefas Urgentes:

   * Tarefas com menos de 1h para o prazo ficam em vermelho.

### 7-Interface visualmente interativa 
- "Como usuário com TDAH, quero que a interface reaja visualmente quando eu interajo com tarefas (toque, arraste, concluir) para ter confirmação instantânea da minha ação e manter o engajamento."

* Critérios de Aceitação (Obrigatórios)

7.1. Feedback por Tipo de Interação

 7.1.1. Toque em Tarefas

  * Efeito Visual:

   * Leve "afundamento" do elemento (transform: scale(0.98) em CSS).
   * Mudança temporária de cor de fundo (ex.: de branco para azul claro por 200ms).

  *Feedback Tátil/Sonoro (opcional):

   * Vibração curta (50ms) em dispositivos móveis.
   * Som discreto de clique (similar a um "toque" suave).

7.1.2. Arrastar e Soltar (Drag-and-Drop)

 * Durante o Arraste:

   * Sombra semitransparente seguindo o movimento do dedo/cursor.
   * Guias visuais (linhas ou áreas destacadas) mostrando onde a tarefa pode ser solta.

 * Ao Soltar:

   * Animação de "encaixe" (o item se ajusta suavemente à nova posição).
   * Vibração de confirmação (100ms) em dispositivos móveis.

7.1.3. Conclusão de Tarefas
  * Animação:

   * Texto riscado progressivamente (em 500ms).
   * Efeito de "confete discreto" (pequenos pontos coloridos que desaparecem rapidamente).

 * Feedback Sonoro:

   * Som curto e positivo (ex.: um "ding" musical).

7.1.4. Erros ou Ações Inválidas
 * Visual:

   * Tremor lateral rápido (shake animation) + borda vermelha piscante.

 * Sonoro:

   * Som de alerta baixo (ex.: "error" não estridente).

7.1.5. Personalização (Opcional)
 * Os usuários poderão ajustar:

   * Intensidade dos efeitos (leve/moderado/alto).
   * Cores dos feedbacks (ex.: verde para conclusão, laranja para toque).
   * Sons/Vibração (ligar/desligar).

### 8-Definir quantidade de adiamentos de tarefas 
- "Como usuário com TDAH, quero definir um número máximo de vezes que posso adiar uma tarefa para evitar procrastinação infinita e me manter responsável."

* Critérios de Aceitação
8.1. Configuração do Limite de Adiamentos
 * Escolha Global:

   * Opção nas configurações para definir limite padrão (ex.: 1 a 5 adiamentos).
   * Valor recomendado inicial: 3 adiamentos (baseado em técnicas comportamentais para TDAH).

 * Personalização por Tarefa:

   * Permitir definir limites individuais (ex.: tarefa crítica = 1 adiamento; tarefa flexível = 5).

8.2. Feedback Visual Progressivo
 * Contador Visível:

  * Exibir mensagens como:

   * *"Você adiou 2/3 vezes. Último adiamento permitido!"*

 * Mudança de cor da tarefa a cada adiamento:

   * 1º adiamento: Amarelo 🟡
   * 2º adiamento: Laranja 🟠
   * 3º adiamento: Vermelho 🔴

8.3. Bloqueio Pós-Limite
 * Restrições:

  * Após atingir o limite, a tarefa:

   * Não pode mais ser adiada.
   * Exibe mensagem: "Limite atingido! Hora de concluir ou dividir em subtarefas."

 * Alternativas Sugeridas:

   * Opção de quebrar tarefa em subtarefas menores (se disponível no sistema).

8.4. Exceções Controladas
 * Adiamento Emergencial:

   * Permitir 1 adiamento extra com justificativa obrigatória (ex.: "Estou sobrecarregado hoje").
   * Registra no histórico para autoanálise futura.

## Autoanálise

### Compreensão do Problema
- Ser portador de alguma neuro divergência é difícil ainda mais quando estamos no ambiente acadêmico que exige um grande foco e força de vontade, pessoas que tem essa condições acabam adquirindo outras comorbidades como depressão, ansiedade, síndrome do impostor, procrastinação e desempenho abaixo do que esperado.

### Adequação para Stakeholders
- O software auxilia neuro divergentes a organizar suas tarefas de maneira simples e intuitiva, com uma interface personalizável que se adequa a diversas limitações motoras e intelectuais. Além de auxiliar os usuários ele também auxilia familiares, terapeutas e outras pessoas que estão diretamente ligadas ao usuário principal, já que pode ser utilizado como ferramenta de auxilio em tratamentos.

## Diagrama de Negócio

![diagrama de atividade 2 0](https://github.com/user-attachments/assets/9670b730-4f40-4b8a-8013-f2790217c50a)

No diagrama acima vemos a interação entre usuário, psicólogo através do sistema da agenda, onde o usuário consegue *registrar compromissos*, *criar planos de estudos* e definir a urgência entre baixa, média, alta.

O ator principal (*usuário*) é o responsável por utilizar o sistema, no sistema ele tem as opções de registrar eventos, deletar eventos, compartilhar eventos e cronometrar eventos.
O ator secundário é o psicólogo, médico ou responsável, que consegue acompanhar os andamentos do evento.

### Registrar eventos
O usuário consegue registrar suas tarefas na agenda, organizando o dia, data e hora.

### Deletar eventos
Caso necessário o usuário consegue deletar os eventos criados anteriormente.

### Compartilhar eventos
O usuário se permitir, pode compartilhar a conclusão dos eventos com o seu médico responsável para o mesmo acompanhar se ele está cumprindo as rotinas da agenda.

### Acompanhar evento
O ator secundário do negócio(terapeuta) pode acompanhar o andamento do evento, e até fazer alterações para um melhor cumprimento das rotinas.

# DIAGRAMA DE ATIVIDADE

## Registrar evento

![registrar evento](https://github.com/user-attachments/assets/fbfc3179-ff5d-4b26-a449-952a2e734539)

No diagrama de atividade acima é representada a inclusão de um evento, onde o usuário cria um novo evento em sua agenda, e o psicólogo do paciente acompanha esse evento criado.

## Cancelar Evento

![cancelar evento](https://github.com/user-attachments/assets/65f5a92a-5f91-43a6-8c47-96b4d9d5c658)

No diagrama de atividade acima é representado o cancelamento de um evento, onde o usuário cancela um evento e o psicólogo acompanha esse o cancelamento desse evento.

# Diagrama de Classes

<img width="744" height="602" alt="diagrama de classe final" src="https://github.com/user-attachments/assets/7b8b920e-0533-4efc-acb1-4781268588dd" />

## Usuario

### Atributos:
1. Email: string → Email para login.
1. Senha: string → Senha para acesso.

### Operações:
1. +fazerLogin(email: String, senha: String): void
→ Realiza a autenticação do usuário.
1. +redefinirSenha(novaSenha: String): void
→ Permite alterar a senha atual.
1. +cadastrarPerfil(perfil: Perfil): void
→ Associa um perfil ao usuário.
1. +visualizarAgenda(): Agenda
→ Retorna a agenda associada ao usuário.

Na classe usuário os atributos são Email e senha, esses atributos são necessários para fazer o login, redefinir senha, cadastrar perfil e visualizar agenda, todos os atributos são privados. Para classe usuário é obrigatório ter a classe perfil.

## Perfil

Representa os dados pessoais e preferências do usuário.

### Atributos:
1. Nome: String → Nome do usuário.
1. Idade: int → Idade do usuário.
1. Neurodivergencia: EnumNeurodivergencia → Neurodivergência selecionada (ex: TDAH, Autismo, Dislexia).

### Operações:
1. +atualizarPerfil(nome: String, idade: int, neurodivergencia: boolean): void
→ Atualiza os dados do perfil.
1. +exibirInformacoes(): String
→ Retorna uma string com as informações do perfil formatadas.

Na classe perfil os atributos são Nome, Idade e Neurodivergência. Nome e idade são atributos privados, já o atributo Neurodivergência é um atributo do tipo Enumeration onde irão vir cadastradas as opções Autismo, TDAH e Dislexia para o usuário selecionar no cadastro do seu perfil. Para existir um perfil precisa existir um usuário, um perfil pode ter varias tarefas e para existir uma tarefa é obrigatório ter um perfil. As operações permitem atualizar as informações do perfil e exibir as informações do perfil.

## Agenda 

Representa a agenda de tarefas do usuário.

### Atributos:
1. Titulo: String → Título da tarefa.
1. Descricao: String → Descrição da tarefa.
1. Status: EnumStatus → Situação da tarefa (Concluído, Pendente etc).
1. Prioridade: EnumPrioridade → Prioridade da tarefa (Alta, Média, Baixa).
1. dataHoraInicio: DateTime → Data e hora de início da tarefa.
1. dataHoraFim: DateTime → Data e hora de término da tarefa.

### Operações:
1. +adicionarTarefa(tarefa: tarefa): void
→ Adiciona uma nova tarefa.
1. +removerTarefa(titulo: String): void
→ Remove uma tarefa com base no título.
1. +listarTarefas(): List<tarefa>
→ Lista todas as tarefas da agenda.
1. +ordenarPorPrioridade(): List<Tarefa>
→ Retorna as tarefas ordenadas por prioridade.
1. +marcarComoConcluida(): void
→ Marca uma tarefa como concluída.
1. +editarTarefa(novaDescricao: String, novaData: DateTime): void
→ Edita a descrição e a data de uma tarefa.
1. +verificarStatus(): boolean
→ Verifica se a tarefa está concluída ou pendente.

## Notificação

Lida com lembretes e alertas para o usuário.

### Atributos:
1. Mensagem: String → Conteúdo da notificação.
1. horarioEnvio: DateTime → Quando a notificação será enviada.
1. Tipo: String → Tipo da notificação (pode ser som, popup etc).

### Operações:
1. +agendarNotificacao(): void
→ Agenda o envio da notificação.
1. +cancelarNotificacao(): void
→ Cancela uma notificação agendada.
1. +enviarNotificacao(): void
→ Envia imediatamente a notificação.

# ENUMERAÇÕES

### EnumNeurodivergencia
Lista os tipos de neurodivergência disponíveis:

* Autismo: String
* TDAH: String
* Dislexia: String

-Esses valores são fixos e utilizados para padronizar o preenchimento no campo Neurodivergencia do perfil.

### EnumPrioridade
Define os níveis de prioridade de uma tarefa:

* Baixa: String
* Media: String
* Alta: String

### EnumStatus
Define os estados possíveis de uma tarefa:

* Concluido: String
* Pendente: String
* Cancelado: String

# RELACIONAMENTOS ENTRE CLASSES

* Perfil ↔ Usuario: relação 1:1
→ Um usuário tem um perfil e vice-versa.

* Perfil ↔ Agenda: relação 1 para muitos
→ Um perfil pode ter várias tarefas na agenda.

* Agenda ↔ Notificacao: relação 1 para muitos
→ Uma tarefa pode ter várias notificações associadas.