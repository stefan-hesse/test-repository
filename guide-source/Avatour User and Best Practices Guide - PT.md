# Avatour User and Best Practices Guide

## 1. Para todos os usuários do Avatour {#for-all-avatour-users}

Se você ainda não conhece o Avatour, os recursos a seguir oferecem uma introdução útil à plataforma e aos seus recursos:

1. [Vídeo “Como funciona o Avatour”](https://avatour.com/how-it-works)  
Uma breve visão geral dos principais recursos do Avatour e de como a plataforma possibilita uma colaboração remota imersiva.
2. [Perguntas frequentes](https://avatour.com/faqs)  
Respostas às perguntas mais comuns.
3. [Glossário](https://avatour.com/glossary)  
Definições dos principais termos e conceitos do Avatour usados com frequência.
4. Site  
Dê uma olhada especialmente nas [Funcionalidades do Avatour](https://avatour.com/features), juntamente com as seções dedicadas a Casos de Uso e Setores, para saber como o Avatour pode atender às suas necessidades específicas.

> **Vídeos em 360° e 2D:** O Avatour foi desenvolvido para vídeos em 360°, mas também oferece suporte total a vídeos em 2D – ao vivo e gravados. Você pode realizar reuniões com uma câmera comum, como a de um smartphone, enviar vídeos 2D de qualquer câmera e usar os recursos de colaboração e IA com eles. Apenas alguns recursos específicos para vídeos em 360°, como os indicadores de ponto de vista (POV), não se aplicam a vídeos 2D.

## 2. Tipos de usuários do Avatour  {#avatour-user-types}

### 2.1 Participantes da reunião (não é necessária conta)
Os usuários podem participar da reunião sem se cadastrar para obter uma conta no Avatour. Exceção: Se o anfitrião tiver marcado a configuração da reunião “Autenticação necessária” (veja também 4.2.1 Configurações para espaços de trabalho e reuniões) — por exemplo, para permitir que apenas funcionários internos participem por meio do Single Sign-On (SSO) —, o convite do calendário indicará que os participantes devem fazer login para se autenticar.

Os usuários acessam a reunião da seguinte forma:

- Recebem um link da reunião do anfitrião.
- Digitam uma senha da reunião, caso o anfitrião tenha ativado uma.
- Os participantes podem entrar sem uma conta no Avatour, a menos que a reunião seja restrita e exija login para autenticação.

#### 2.1.1 Participante 

- Pode entrar e interagir plenamente (câmera, microfone, chat e funcionalidade de apresentação).
- Máximo de 20 participantes interativos por reunião.

#### 2.1.2 Espectador

- Pode assistir à reunião e participar apenas por meio do chat.
- Não pode compartilhar vídeo, usar microfone, fazer apresentações, reproduzir/pausar recursos nem capturar instantâneos.
- Máximo de 10 espectadores por reunião.
- Juntamente com os participantes, uma reunião pode acomodar até 30 participantes.
- Os espectadores precisam de um link de reunião para espectadores (consulte também 4.2.1 Configurações para espaços de trabalho e reuniões)

### 2.2 Usuários registrados

Usuários registrados possuem uma conta no Avatour. As contas são criadas de uma das seguintes maneiras:

- **Convidados pelo administrador:** Durante a integração, o Avatour configura um **tenant dedicado** para a organização e cria uma ou mais **contas de administrador**. Os administradores podem então **convidar usuários** dentro da organização e atribuí-los a **grupos**, que definem sua função na plataforma (Convidado, Anfitrião ou Administrador). Os usuários convidados recebem um **link de cadastro** para concluir a configuração da conta e definir uma senha.  
- **Convidado pelo anfitrião:** Os anfitriões podem adicionar usuários como **colaboradores editores** a um Espaço de Trabalho. Isso consome uma **licença de anfitrião** e garante que o usuário tenha acesso no nível de anfitrião.  
- **Provisionamento automático por SSO (somente nos planos Enterprise/Business):** As contas podem ser criadas automaticamente pelo IdP. Por padrão, as contas provisionadas por SSO são adicionadas ao **grupo Convidado**, a menos que isso seja substituído por meio de **mapeamentos de grupos SAML**. Os administradores ainda podem convidar usuários e atribuir a participação em grupos diretamente, mesmo quando o SSO estiver ativado.

**Resumo:**  

Os usuários registrados e suas associações a grupos podem ser gerenciados de várias maneiras:

- **Gerenciamento por administradores:** Um administrador no console do Avatour pode criar usuários e atribuí-los a grupos, o que define sua função na plataforma (Convidado, Anfitrião ou Administrador).  
- **Provisionamento por SSO:** Para clientes dos planos Enterprise ou Business com SSO ativado, o IdP pode provisionar contas automaticamente e atribuir a participação em grupos, o que define a função do usuário na plataforma.  
- **Usuários convidados pelo Anfitrião:** Os Anfitriões podem convidar outros usuários como colaboradores Editores para Espaços de Trabalho específicos. A atribuição da função de colaborador Editor consome uma licença de Anfitrião.

**Prática recomendada (clientes Enterprise):**  
Para organizações que esperam um grande número de usuários que precisam de acesso ao Avatour, recomenda-se **integrar o Single Sign-On (SSO)** e gerenciar usuários e associações a grupos a partir do **IdP**. Essa abordagem agiliza o provisionamento de contas, a atribuição de grupos e o gerenciamento de licenças, reduzindo a sobrecarga administrativa e garantindo um controle de acesso consistente.

#### 2.2.1 Usuários convidados

- Adicionados ao **grupo Convidado**.  
- Podem **visualizar ativos** nos espaços de trabalho nos quais foram adicionados como **colaboradores visualizadores**.  
- Não podem criar espaços de trabalho, hospedar reuniões nem enviar conteúdo.  
- As contas de convidados provisionadas por SSO **são autenticadas por meio do IdP**; não é necessária nenhuma senha gerenciada pelo Avatour.

---

#### 2.2.2 Usuários licenciados (acesso ao console da web)

##### Usuários anfitriões (Grupo: Anfitrião)

- Podem criar/gerenciar Espaços de Trabalho, convidar colaboradores para um espaço de trabalho, **organizar reuniões ao vivo** e enviar **Capturas Rápidas**.  
- Têm acesso ao **Painel do Anfitrião** e ao **Avatour 360° Camera App** em câmeras 360° compatíveis.  
- Podem usar a **Avatour Camera Control App** para iOS e Android para controlar uma Pano X V2 remotamente ou para capturar e enviar imagens com uma Insta360 (consulte a seção 5.4).  

##### Usuários administradores (Grupo: Admin)

- Inclui todos os recursos do Anfitrião, além da administração completa da conta.

**Privilégios adicionais de administrador incluem:**

**Gerenciamento de contas**  

- Criar novos usuários e atribuí-los a grupos.
- Redefinir senhas quando gerenciadas pelo Avatour (não se aplica quando o SSO está habilitado). 
- Elevar usuários convidados ao nível de Anfitrião.  
- Desativar usuários (as contas de administrador devem primeiro ser convertidas para Anfitrião antes da exclusão).  
- Transferir ativos de um usuário Anfitrião para outro durante a exclusão.

**Configurações**  

- Configurar **configurações de segurança para toda a organização** para ativos, espaços de trabalho e reuniões hospedadas na plataforma (por exemplo, se um Anfitrião deve estar presente para iniciar uma reunião, se os rostos devem ser desfocados em todos os vídeos enviados para a plataforma).  
- Ativar ou desativar **recursos de IA** ou **gravação**.  
- Aplicar a identidade visual da empresa de maneira consistente em toda a plataforma, caso um **domínio personalizado** esteja configurado.
  

**Recursos e Análises** 
 
- Visualizar todos os recursos enviados por qualquer usuário da organização.  
- Analisar o uso da plataforma em toda a organização.

---

#### 2.2.3 Permissões de colaboradores do espaço de trabalho

As permissões do espaço de trabalho definem o que um usuário pode fazer **dentro de um espaço de trabalho específico**. Elas são distintas da filiação a grupos no nível da plataforma (Convidado, Anfitrião, Administrador).

- **Colaborador Editor:** Usuários com essa permissão podem:
    - Gerenciar ativos (carregar, remover, desfocar rostos, gerar resumos)  
    - Gerenciar configurações de reuniões (ativar/desativar gravação, permitir ou remover participantes) 
 - Agendar e conduzir reuniões ao vivo 
 - Gerar relatórios com base em modelos predefinidos 
 - Adicionar ou remover colaboradores do Espaço de Trabalho  

- **Colaborador visualizador:** Usuários com essa permissão têm acesso somente para leitura aos ativos do Espaço de Trabalho. Eles **não podem modificar ativos, gerenciar reuniões nem gerenciar colaboradores**, mas **podem criar notas nos ativos**. 
  
## 3. Para participantes de reuniões remotas e visitantes do espaço de trabalho {#for-remote-meeting-participants-and-workspace-visitors}

O Avatour permite que os usuários colaborem de duas maneiras principais:

- **Participar de uma reunião no Avatour (colaboração síncrona):**  
  Você pode receber um **convite de calendário** para participar de uma reunião no Avatour. Durante a reunião, os participantes podem realizar uma **visita remota ao local em tempo real** ou analisar recursos em conjunto de forma síncrona.

- **Visitar um Espaço de Trabalho (Colaboração assíncrona):**  
  Você também pode ser convidado como **colaborador de um Espaço de Trabalho** para analisar ativos **de forma assíncrona** (conforme sua disponibilidade).

### 3.1 Como participar de uma reunião do Avatour e visitar um Espaço de Trabalho do Avatour {#how-to-join-an-avatour-meeting-and-visit-an-avatour-workspace}
#### 3.1.1 Qualquer dispositivo com “tela plana” e navegador da web {#any-flat-screen}
Você pode participar de uma reunião do Avatour a partir de **qualquer computador desktop ou laptop, smartphone ou tablet** usando um navegador da web.  

##### Participando de uma reunião do Avatour

> **Observação:** Para participar de uma reunião do Avatour, é necessário **conceder permissões de microfone**. Aceite todas as solicitações de permissão exibidas pelo seu navegador.

1. **Por meio de convite de calendário (recomendado):** 
 - Normalmente, você receberá um **convite de calendário** com um **link direto para participar** (por exemplo: `https://avatour.live/join?s=xxxxx`).  
    - Ao clicar no link, o **código da reunião de 5 caracteres** será preenchido automaticamente e você será direcionado para a reunião.
    - **Autenticação necessária:** Algumas reuniões são restritas a usuários registrados. Nesse caso, o convite indicará que você precisa **fazer login para acessar a reunião**.  
    - **Reuniões protegidas por senha:** Algumas reuniões podem exigir uma senha. Nesse caso, o convite incluirá a senha que você deve digitar para participar.

2. **Por meio do código da reunião:**  
    - Se o anfitrião compartilhar um **código de reunião de 5 caracteres** separadamente, acesse [https://avatour.live/join](https://avatour.live/join), insira seu **nome** e o **código de reunião** e participe da reunião.  
    - Se a reunião for **protegida por senha**, digite a senha fornecida pelo anfitrião. 
 - Se a reunião exigir **autenticação**, você precisará **fazer login com sua conta do Avatour** antes de participar.

> **Dica 1:** Se sua câmera ou microfone não funcionar, pode ser que estejam sendo usados por outro aplicativo (por exemplo, Microsoft Teams ou Zoom). Feche todos os aplicativos que possam estar usando sua câmera ou microfone e, em seguida, saia e entre novamente na reunião do Avatour.  

> **Dica 2:** Se você ainda não conseguir participar da reunião, execute este teste: [https://avatour.live/test](https://avatour.live/test).  
> O teste pode identificar se o seu **firewall corporativo ou rede** está bloqueando o acesso e fornecerá informações para orientar as discussões com sua equipe de TI.  

> **Dica 3:** Você não precisa de um aplicativo para participar de uma reunião do Avatour – participe diretamente pelo seu navegador. O **Avatour Camera Control App** para iOS e Android é destinado a operadores de câmera: use-o para controlar um Pano X V2 remotamente ou para capturar e enviar imagens com uma Insta360 (consulte a seção 5.4).

##### Acessando um Espaço de Trabalho do Avatour (sem participar de uma reunião do Avatour)

Você pode acessar um Espaço de Trabalho das seguintes maneiras:

- **Espaço de Trabalho Público:**  
  Se o Espaço de Trabalho for público, o link pode ser acessado diretamente — sem necessidade de login.

- **Espaço de Trabalho restrito:**  
  Se o Espaço de Trabalho for restrito, você deverá ser adicionado como **colaborador** com permissões de **Editor** ou **Visualizador**.

    1. Ao ser adicionado como colaborador, você receberá uma **notificação por e-mail** com um link para o Espaço de Trabalho.
    2. Clique no link do e-mail para abrir o Espaço de Trabalho. Se ainda não estiver conectado, será solicitado que você **faça login ou conclua o cadastro**.
    3. Após fazer login, o Espaço de Trabalho será aberto automaticamente.

  Como alternativa, você pode fazer login em [https://avatour.live/login](https://avatour.live/login) e acessar o Espaço de Trabalho a partir da sua **lista de Espaços de Trabalho**.

#### 3.1.2 Óculos de RV {#vr-headset}
Você pode participar de uma reunião e visitar um Workspace usando diversos modelos compatíveis de óculos de RV da Meta e da Pico. Para fazer isso: 

1. Instale nosso aplicativo Avatour a partir da loja de aplicativos de RV de sua escolha: [Como instalar o aplicativo Avatour VR](https://avatour.com/support/which-vr-headsets-can-i-use-with-avatour)
2. Abra nosso aplicativo e insira o código da reunião ou selecione um Espaço de Trabalho para participar de uma reunião. Para obter mais informações sobre como usar nosso aplicativo de RV, consulte nosso artigo da Base de Conhecimento [aqui](https://avatour.com/support/what-features-are-available-to-vr-guests).

### 3.2 Ferramentas de colaboração em reuniões e espaços de trabalho {#meeting-tools}

Avatour permite a colaboração em dois contextos principais:

1. **Reuniões (síncronas):** colabore em tempo real com outros participantes, incluindo visitas ao local ao vivo ou a revisão conjunta de recursos gravados.  
2. **Espaços de Trabalho (assíncronos):** revise e interaja com os recursos de acordo com sua própria programação, 24 horas por dia, 7 dias por semana.

As **ferramentas de colaboração são, em grande parte, semelhantes** entre reuniões e espaços de trabalho, com algumas diferenças decorrentes do contexto síncrono versus assíncrono.

#### 3.2.1 Layout da interface

A interface do Avatour está organizada em torno de três áreas principais:

- **Painel esquerdo** – Recursos do espaço de trabalho e ferramentas de apoio  
- **Área central** – Área principal de visualização para vídeo ao vivo, recursos e o painel do espaço de trabalho  
- **Painel direito** – Informações contextuais, como participantes, reuniões ou chat  

A maioria das interações é iniciada a partir do **menu inferior**.  
Clicar em uma opção do menu abre um **painel lateral** no lado esquerdo ou direito da tela, enquanto a **área central** permanece como a área de visualização principal.

---
#### 3.2.2 Exemplo de visualização de reunião

Aqui está um exemplo de visualização em uma reunião do Avatour:

![Interface do Avatour Meeting com Painel de Recursos, tela em branco e Painel de Participantes](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-meeting-assets-blank-participants.png)  
*Reunião do Avatour com Painel de Recursos (à esquerda), tela (no centro) e Painel de Participantes (à direita)*

---

#### 3.2.3 Exemplo de visualização do Espaço de Trabalho

Aqui está um exemplo de visualização do Espaço de Trabalho:

![Espaço de Trabalho do Avatour com Painel de Recursos, tela em branco e Painel de Reuniões](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-workspace-assets-blank-meetings.png)  
*Espaço de Trabalho do Avatour com Painel de Recursos (à esquerda), tela (centro) e painel de reuniões (direita)*

---

#### 3.2.4 Visão geral do menu inferior

O menu inferior fornece acesso aos principais controles e painéis da interface:

**Menu inferior da reunião**  

![Menu inferior da reunião do Avatour](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-meeting-bottom-menu.png)  
*Menu inferior da reunião do Avatour*

- **Recursos** – Visualize os arquivos da área de trabalho, incluindo vídeos gravados, imagens, capturas de tela e PDFs. 
- **Bate-papo** – Envie mensagens para todos os participantes da reunião.  
- **Câmera** – Ligue ou desligue sua webcam.  
- **Microfone** – Silenciar ou ativar o som.  
- **Apresentar** – Apresente um recurso, a área de trabalho ou a imagem da webcam (consulte a seção “Apresentar” abaixo).  
- **Ferramentas do anfitrião** (somente para anfitriões): 
 - **Bloquear foco** – Bloqueia a visualização para todos os participantes.  
    - **Silenciar todos** – Silenciar todos os participantes.  
- **Ativar tela cheia** – Colocar a aba da reunião em tela cheia.  
- **Sair da reunião** – Sair da reunião.  
- **Iniciar gravação** – Use este botão para iniciar e parar a gravação manualmente durante uma reunião. Como alternativa, as reuniões podem ser gravadas automaticamente se a opção **iniciar gravação automaticamente** estiver ativada nas configurações do espaço de trabalho. Em ambos os casos, as gravações são salvas nos recursos do espaço de trabalho.
- **Mapa** – Abra ou feche o painel do mapa para ver o movimento da câmera para recursos com trilha de GPS. Clicar em um local leva ao ponto exato no vídeo. O mapa é atualizado em tempo real à medida que o vídeo é reproduzido. As anotações também são exibidas no mapa.
- **Participantes** – Abra ou feche o painel de participantes.  
- **Informações da reunião** – Visualize o código da reunião, o link da reunião e acesse tutoriais relacionados.  

![Informações da reunião do Avatour](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-meeting-info-side-pane.png)  
*Painel lateral de informações da reunião do Avatour*

- **Configurações** – Ajuste as configurações de idioma, áudio e vídeo. Para reuniões com vídeo ao vivo em 360°, use **Mostrar taxa de bits** para monitorar as estatísticas de conectividade.

> Dica: envie o link da reunião ou adicione-o a um evento do calendário para convidar participantes.

---

##### Menu “Apresentar”

A opção **Apresentar** no menu inferior da reunião permite que você compartilhe conteúdo com todos os participantes.

- **Câmera** – Compartilhe a câmera do seu dispositivo (laptop, smartphone etc.). Isso também pode ser usado durante uma videoconferência ao vivo em 360° para sobrepor uma visão secundária para close-ups ou detalhes específicos. Ao compartilhar a câmera de um smartphone (frontal ou traseira), os participantes remotos da reunião podem usar o zoom do smartphone e também ligar e desligar a lanterna.
- **Área de trabalho** – Compartilhe a tela da sua área de trabalho com todos os participantes.  
- **Recurso** – Apresente um recurso da área de trabalho. Ao selecionar um recurso, a **barra de ferramentas de recursos** é aberta, oferecendo controles de reprodução e ferramentas de colaboração específicas para o recurso que está sendo apresentado.

##### Barras de ferramentas de ativos e Live 360° em reuniões

Ao apresentar um ativo em uma reunião, a **Barra de ferramentas de ativos** aparece acima da tela. Aqui estão as ferramentas e os itens de menu disponíveis ao <u>apresentar um ativo em uma reunião</u> – explicados da esquerda para a direita.

![Menu do Avatour durante a apresentação de um recurso em uma reunião](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-meeting.png) *Menu do Avatour ao apresentar um recurso em uma reunião*

Quando um vídeo 360° ao vivo está sendo transmitido em uma reunião, esse menu aparece na parte inferior da tela.

<img src="https://res.cloudinary.com/avatour/image/upload/c_fill,g_auto,w_600,h_120/avatour-screenshot-live360video-menu-meeting_cguwzb.png" alt="Menu do Avatour com vídeo ao vivo em 360° em uma reunião" style="width:50%; display:block; border:1px solid #DDE5EA; border-radius:6px; margin:20px 0 4px;"> *Menu do Avatour com vídeo ao vivo em 360° durante uma reunião*

Aqui está uma descrição de todos os elementos exibidos nos menus acima.

- **Linha do tempo do vídeo / Barra de progresso** – Mostra o progresso do vídeo com anotações e tópicos principais extraídos do áudio. Clique em uma anotação ou tópico para pular para aquele momento e abrir a anotação. Inclui controles de **Reproduzir / Pausar**.   
- **Instantâneo** – Capture uma imagem em 360° ou 2D a partir do recurso ou de uma transmissão ao vivo. Durante uma reunião com vídeo ao vivo em 360°, há a opção de tirar um instantâneo em 360° com o recurso “SuperFreeze”. Trata-se de um instantâneo de alta resolução (6k), para o qual a transmissão ao vivo é pausada a fim de usar a câmera por alguns segundos para capturar esse instantâneo. O operador da câmera também precisa autorizar um instantâneo SuperFreeze.  
- **Spotlight** – Destaque uma área específica para todos os participantes durante sessões ao vivo.  
- **Mostrar/Ocultar Ponto de Vista (POV)** – Exiba para onde cada participante está olhando no vídeo em 360°.  
- **Notas** – Crie notas vinculadas a momentos e posições específicas em um recurso ou durante uma transmissão de vídeo ao vivo. (Observação: Durante uma transmissão ao vivo, um ativo = instantâneo será criado automaticamente para capturar a nota) 

>**Notas** são, em essência, conversas que possibilitam a colaboração diretamente em um ativo, fornecendo o contexto visual completo. Cada nota tem um autor e pode ser categorizada (Observação, Problema, Ação, Recomendação), acompanhada por status (Aberto → Em andamento → Resolvido), atribuída a um responsável e compartilhada por meio de links diretos. Se o recurso tiver um rastramento de GPS, as notas também exibirão as coordenadas de GPS. As notas também podem ser movidas para outra posição (arraste o ícone da nota para alterar a posição) e deslocadas na linha do tempo (avance ou recue na linha do tempo). Você também pode anexar um arquivo a uma resposta em uma nota. As notas podem ser criadas (1) clicando no ícone de nota no menu na parte inferior da tela (o cursor mudará e você poderá criar a nota no recurso ou na transmissão ao vivo) e (2) com a ajuda da IA com base nas informações faladas em um recurso.

  ![Nota do Avatour e Filtro de Notas](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-meeting-showing-notes-and-filters.png) *Notas do Avatour e Filtros de Notas*

>**Notas geradas por IA: Comandos de voz** – São geradas automaticamente com comandos de voz explícitos como “inserir nota”, “fazer uma nota” ou “criar uma nota” durante a gravação do recurso. Essas notas aparecem na linha do tempo e precisam ser **posicionadas e finalizadas** pelo usuário. A IA também ajudará no posicionamento da nota, tentando localizar o(s) objeto(s) mencionado(s).

  ![Notas do Avatour – Geradas por comando de voz](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-notes-voice-command-generated.png) *Notas do Avatour – Geradas por comando de voz*

>**Notas geradas por IA: evidências verbais implícitas** – São geradas automaticamente quando a gravação detecta menções na trilha de áudio do vídeo que soam como questões que precisam ser registradas para acompanhamento. As notas geradas por IA precisam primeiro ser aprovadas pelo proprietário da nota (veja o Painel de Trabalho abaixo). Uma vez aprovadas, elas são semelhantes às Notas de comando de voz, pois aparecem na linha do tempo e precisam ser **posicionadas e finalizadas** pelo usuário. A IA também ajudará no posicionamento da nota, tentando localizar o(s) objeto(s)(s) mencionado(s).

- **Painel de Notas e Resumo** – Abre um painel lateral que exibe todas as notas, os principais tópicos e um resumo executivo do ativo. Clicar em um item leva você até aquele momento no vídeo.  

  ![Resumo Executivo do Ativo do Avatour](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-meeting-showing-exec-summary.png) *Resumo Executivo do Avatour durante a apresentação de um ativo em uma reunião*

  ![Tópicos do Avatour](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-meeting-showing-topics.png) *Tópicos do Avatour durante a apresentação de um ativo em uma reunião*

  No **painel lateral**, você pode **imprimir um relatório de ativos** ou **baixá-lo como arquivo TXT ou CSV**. Os relatórios podem incluir vários elementos que você pode **escolher antes de exportar**. 

  ![Menus de impressão do relatório de ativos do Avatour](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-asset-report-print-menus.png)  
    *Menus de impressão/download do relatório de ativos do Avatour* 

 ![Seleção de elementos para impressão do relatório de ativos do Avatour](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-asset-report-element-selection.png)  
    *Menu de seleção de elementos do Relatório de Ativos do Avatour*

- **Compartilhar link** – Compartilhe um link para uma nota ou cena específica no ativo.  
- **Legendas (CC)** – Exiba a transcrição do texto na tela durante a reprodução do vídeo.

##### Barra de ferramentas do recurso (Espaço de trabalho)

Ao revisar um recurso em um espaço de trabalho, a barra de ferramentas é semelhante, mas otimizada para uso individual:

![Menu do Avatour ao apresentar um recurso fora de uma reunião, por exemplo, ao acessar uma área de trabalho](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-workspace.png) *Menu do Avatour ao apresentar um recurso em uma área de trabalho*

- **Linha do tempo do vídeo / Barra de progresso** – Mostra o progresso do vídeo com notas e tópicos-chave extraídos da trilha de áudio. Clique em qualquer ponto da linha do tempo para avançar ou retroceder no vídeo. Clique em uma nota ou tópico para pular para aquele momento e abrir a nota. Inclui controles de **Reproduzir / Pausar**.  
- **Instantâneo, Notas, Painel de Notas e Resumo, Compartilhar link, Legendas**  
- Indisponível: **Spotlight, POV** (esses recursos exigem participantes ao vivo)  
- Controles adicionais:
    - **Intervalos de 10 segundos** – Avançar/retroceder 
 - **Velocidade de reprodução** – Ajustar a velocidade (0,5×–2×) 
 - **Cortar vídeo** – Cortar o início ou o final do arquivo


## 4. Para usuários do tipo “Host” e “Admin” — Console da Web do Avatour {#for-host-and-admin-users-avatour-web-console}

Ao fazer login na sua conta de usuário do Avatour, você acessará o **Consol da Web**.  

### 4.1 Consol da Web - Visão geral do menu principal {#web-console-overview-main-menu}

No lado esquerdo, você verá os seguintes itens de menu:

![Console da Web do Avatour - Menu principal](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu.png) *Console da Web do Avatour - Menu principal*

- **Espaços de Trabalho** – Organize seu conteúdo com eficiência. Cada espaço de trabalho contém **Recursos**, **Colaboradores**, **Reuniões** e **Configurações**.  
- **Recursos** – Acesse e gerencie todos os seus recursos (vídeos, imagens, PDFs). Os administradores podem visualizar todos os recursos da conta, e os recursos compartilhados ficam visíveis para todos os usuários.  
- **Perfil** – Gerencie seu idioma, senha e autenticação de dois fatores (2FA).  
- **Análises** – Acompanhe a atividade das sessões, o uso do espaço de trabalho e as métricas de ROI.  
- **Configurações** *(somente para administradores)* – Configure as configurações padrão do espaço de trabalho, das reuniões e dos ativos em toda a organização. Os administradores também podem personalizar a identidade visual (logotipo, cores, planos de fundo).  
- **Conta** *(somente para administradores)* – Gerencie usuários registrados e câmeras 360°.  
- **Login do dispositivo** – Digite o código exibido na sua câmera 360° para emparelhá-la com sua conta. Veja também abaixo, em 5.3 Conta.
- **Tutoriais** – Acesse tutoriais guiados e este Guia do Usuário e de Melhores Práticas 
- **Sair** – Saia do console.

> Seções como Perfil, Login do dispositivo, Tutoriais e Sair são autoexplicativas e não possuem subseções detalhadas.

---

### 4.2 Console da Web – Detalhes por item do menu (com imagens) {#web-console-details-by-menu-item}

#### 4.2.1 Espaços de trabalho

Os espaços de trabalho são unidades organizacionais flexíveis que permitem gerenciar ativos, colaboradores e reuniões em um único lugar. Você pode criar um novo espaço de trabalho com o botão **Novo espaço de trabalho** no canto superior direito.

![Console da Web do Avatour - Item do menu principal “Espaços de trabalho”](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-workspaces.png) *Console da Web do Avatour - Item do menu principal “Espaços de trabalho”*

Clique no ícone de sino para ver um resumo das atividades do espaço de trabalho nos últimos 7 dias.

![Console da Web do Avatour - Atividades recentes do espaço de trabalho](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-workspace-recent-activities.png) *Atividades recentes do espaço de trabalho*

Dentro de um espaço de trabalho:

![Espaço de trabalho do Avatour com painel de ativos, painel de controle e painel de reuniões](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-workspace-dashboard.png) *Espaço de trabalho com ativos (à esquerda), painel de controle do espaço de trabalho (ao centro), reuniões (à direita)*

No centro, você vê o painel de controle do espaço de trabalho, que oferece uma visão geral de todas as notas nos ativos alocados a esse espaço de trabalho, com vários menus suspensos para selecionar por diversos atributos das notas. Aqui você também pode aceitar ou excluir as notas sugeridas pela IA. Também é possível exportar todas as notas a partir desta visualização.

Nos menus inferiores, você encontrará:

- **Ativos** – Gerencie arquivos alocados a este espaço de trabalho e adicione novos.  
- **Colaboradores** – 
  Controle o acesso aos espaços de trabalho por 
 - **Visualizador** – Pode visualizar ativos. O convite cria um usuário Convidado, se necessário. 
 - **Editor** – Controle total do espaço de trabalho, com os mesmos direitos que o Anfitrião. O convite eleva o usuário à função de Anfitrião, se necessário.  
> Vários usuários podem acessar um espaço de trabalho simultaneamente sem a necessidade de uma reunião. Espaços de trabalho públicos e configurações de acesso à reunião oferecem alternativas de acesso.  
- **Relatório** – Gere um relatório usando um modelo de inspeção nos ativos selecionados do espaço de trabalho. As respostas são geradas por IA com base nas faixas de áudio dos vídeos selecionados e podem ser editadas.  

![Relatório do Espaço de Trabalho Avatour e Seleção de Ativos](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-asset-selection-and-workspace-report.png) *Relatório do Espaço de Trabalho e Seleção de Ativos*

- **Mapa** – Exiba as localizações dos ativos com GPS em um mapa, conforme descrito acima para reuniões. 
- **Reuniões** – Organize reuniões no espaço de trabalho com as seguintes opções: 
 - **Iniciar Reunião** – Inicie uma reunião ad hoc. O botão exibirá **Participar da Reunião** quando uma reunião já estiver em andamento.
    - **Copiar Link da Reunião** – Copie o link da reunião para a sua área de transferência interna e insira-o onde for necessário (por exemplo, em um convite no sistema de calendário de sua escolha ou em um e-mail).
    - **Convidar com calendário externo** – Use os sistemas de calendário do Microsoft Teams, Microsoft 365, Outlook, Google ou Apple para enviar seus convites.
    - **Adicionar** – Gere um convite com o Avatour. No entanto, as alterações no item do calendário podem não ser atualizadas corretamente. É melhor convidar usando as opções acima: **Copiar link da reunião** e **Convidar com calendário externo**.
- **Configurações** – Configure os padrões do espaço de trabalho e das reuniões:

![Configurações do Avatour – Visualização do Espaço de Trabalho](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-workspace-settings.png) *Configurações do Espaço de Trabalho*

**Configurações do Espaço de Trabalho**

- **Modelo de Relatório** – Selecione um modelo de inspeção para relatórios gerados por IA. Você pode fazer o upload desses modelos na conta (veja abaixo).  
- **Ativar Notificações** – E-mails diários com resumo das alterações no status das notas.  

![Notificações por e-mail – Exemplo](https://res.cloudinary.com/avatour/image/upload/c_crop,h_600,w_600,x_170,y_60/avatour-screenshot-email-notification.png) *Exemplo de notificações por e-mail*

- **Espaço de trabalho público** – Qualquer pessoa com o link pode visualizar os recursos diretamente.

**Configurações da reunião**
  
* **Autenticação necessária** – Os participantes devem fazer login.  
* **Permitir acesso de convidados** – Permite que usuários não registrados visualizem os recursos. 
* **Início automático da gravação / Início manual** – Escolha se as reuniões serão gravadas automaticamente ou iniciadas manualmente. 
* **Exigir anfitrião** – O anfitrião deve admitir os participantes; a reunião termina quando o anfitrião sai.
* **Permitir acesso de espectadores** – Participar sem microfone ou câmera; comunicar-se por chat. Quando ativado, um link de reunião para espectadores é exibido.
* **Reuniões protegidas por senha** – Exigir uma senha para participar.
* **Mostrar pergunta sobre economia de deslocamento** – Pergunte aos participantes se a reunião reduziu a necessidade de deslocamento.

> As configurações podem ser combinadas (por exemplo, sem necessidade de anfitrião, mas protegida por senha).

---

#### 4.2.2 Recursos

Gerencie todos os vídeos em 360°/2D (MP4, MOV e Insta360 INSV), imagens (PNG, JPEG/JPG, HEIC, GIF, BMP, TIFF e Insta360 INSP) e PDFs. Faça upload/download de ativos, aloque-os a espaços de trabalho, compartilhe com outros usuários, renomeie, imprima/baixe relatórios, ative o desfoque de rosto e a síntese por IA. Os arquivos Insta360 são unificados automaticamente na nuvem e também podem ser enviados diretamente pela Avatour Camera Control App (consulte a seção 5.4.4).

![Console da Web do Avatour - Item do menu principal “Recursos”](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-assets.png) *Item do menu principal “Recursos”*

Você também pode gerar o código HTML para habilitar a incorporação pública de um ativo, por exemplo, em seu site. Basta marcar a caixa de seleção “Habilitar incorporação pública” e, em seguida, clicar em “Salvar” para obter o código.

![Console da Web do Avatour - Item do menu principal “Ativos”](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-assets-embed-code.png) *Item do menu principal “Ativos”*

#### 4.2.3 Configurações

Os usuários administradores têm acesso a este menu para gerenciar **as configurações de forma centralizada para toda a plataforma Avatour, em TODOS os espaços de trabalho. As alterações nessas configurações serão aplicadas a partir do momento em que forem feitas (por exemplo, em espaços de trabalho recém-criados e não nos já existentes)**. Cada configuração pode ser marcada ou desmarcada para se tornar a configuração padrão em toda a plataforma. Cada configuração também pode ser bloqueada, o que significa que a configuração padrão não poderá ser alterada por outros usuários da plataforma. Também oferecemos domínios personalizados e personalização da marca.

![Console da Web do Avatour - Item do menu principal “Configurações”](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-settings-1-of-2?_v_2026-10-31.png)

![Console da Web do Avatour - Configurações do item do menu principal](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-settings-2-of-2.png) *Seção de configurações*

#### 4.2.4 Conta

Aqui você pode ver os detalhes da sua conta e gerenciar as contas de usuários registrados (Anfitrião, Administrador, Convidado), incluindo o acesso deles ao espaço de trabalho, bem como fazer upload de modelos de inspeção para gerar relatórios do espaço de trabalho (veja acima).

![Console da Web do Avatour - Item do menu principal “Conta”](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-account-1-of-3.png) *Visão geral da conta – Seções superiores*

![Console Web do Avatour - Item do menu principal “Conta”](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-account-2-of-3.png) *Visão geral da conta - Gerenciamento de acesso ao espaço de trabalho*

![Console da Web do Avatour - Item do menu principal “Conta”](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-account-3-of-3.png) *Visão geral da conta - Seções inferiores*

#### 4.2.5 Análises

Fornece informações sobre reuniões, uso do espaço de trabalho e métricas de ROI.

![Console da Web do Avatour - Item do menu principal “Análises” (1 de 3)](https://res.cloudinary.com/avatour/image/upload/v1794224327/avatour-screenshot-main-menu-analytics-1-of-3.png) *Análises - Reuniões ao vivo e engajamento no espaço de trabalho*

![Console da Web do Avatour - Item do menu principal “Análises” (2 de 3)](https://res.cloudinary.com/avatour/image/upload/v1794402103/avatour-screenshot-main-menu-analytics-2-of-3.png) *Atividade no Espaço de Trabalho e Recursos Visualizados*

![Console da Web do Avatour – Item do menu principal “Análises” (3 de 3)](https://res.cloudinary.com/avatour/image/upload/v1794384113/avatour-screenshot-main-menu-analytics-3-of-3.png) *Economias e uso de licenças de dispositivos* 

## 5. No local – Como usar o kit pronto para uso da Avatour {#onsite-how-to-use-the-avatour-turnkey-kit}

### 5.1 Introdução
Aqui você encontrará um guia on-line bastante completo para dar seus primeiros passos com o Kit Avatour Turnkey: [Guia de Início Rápido – Kit Avatour Turnkey 3.1 (configuração do Pilot PanoX V2)](https://avatour.com/quickstart-panox-v2)

E aqui está também a imagem com instruções que você encontrará dentro da tampa da maleta do kit 3.1.
![Imagem dentro da tampa da maleta do Kit Avatour](https://res.cloudinary.com/avatour/image/upload/avatour-turnkey-kit-3.1-inside-lid-picture.png) *Imagem dentro da tampa da maleta do Kit Avatour* 

Siga o guia e as instruções para desembalar, montar e ligar sua câmera.

---

### 5.2 Dicas úteis

#### Bateria externa – Reuniões ao vivo mais longas e melhor desempenho térmico 

A bateria interna da câmera dura de 30 a 45 minutos. Um alerta será exibido quando a bateria estiver ficando fraca. Com uma bateria externa, você pode prolongar o tempo de funcionamento e até mesmo torná-lo infinito, já que é possível trocar as baterias durante o uso.

- **Se o seu kit incluir uma bateria Ulanzi:** Encaixe-a entre a base do tripé e a haste extensível e, em seguida, conecte a bateria à câmera via USB-C.  

- **Se o seu kit incluir uma haste de bateria Telesin:** Monte a câmera diretamente na haste de bateria extensível Telesin e conecte-a via USB-C.  

Como usar a bateria externa:

1. Aumenta a duração total da bateria de 30 a 45 minutos (apenas com a bateria da câmera) para 2 a 3 horas.  
2. Aumenta a estabilidade da configuração da câmera.  
3. Ajuda a evitar um possível superaquecimento.  

**Observações importantes:** 
> Recomendamos sempre usar a bateria externa desde o início, especialmente para reuniões ao vivo. 
> 
> Você pode usar qualquer bateria externa, mas as soluções de bateria mencionadas acima se integram perfeitamente à câmera 360°. 
> 
> Você também pode conectar a câmera 360° diretamente à tomada, mas isso limitará a mobilidade.

#### Considerações sobre áudio para reuniões ao vivo e gravações

- **Ambientes ruidosos:** 
  Use os fones de ouvido Shokz incluídos no seu kit para uma captura de áudio nítida. 
 - **Ligar/Desligar:** Mantenha pressionado o botão “+” por 3 segundos (LED azul = ligado, LED vermelho = desligado).  
    - **Modo de emparelhamento Bluetooth:** Com o fone desligado, mantenha pressionado o botão “+” por 5 segundos (o LED pisca em azul/vermelho). 
 - **Volume:** Use os botões “+” e “-”.  

- **Ambientes mais silenciosos / vários participantes próximos à câmera:** 
  Use o alto-falante clipável NoxGear. Ele não tem a mesma alta fidelidade que alto-falantes de conferência (por exemplo, o Jabra Speak), mas é fácil de prender na camisa e capta vozes próximas com eficácia. 
 - **Ligar/Desligar:** Mantenha pressionado o botão Reproduzir/Pausar por 2 segundos.  
    - **Modo de emparelhamento Bluetooth:** Entra automaticamente no modo de emparelhamento ao ser ligado (o LED pisca em azul/vermelho; fica azul constante quando emparelhado). 
 - **Volume:** Use os botões “+” e “-”.  

- **Usando seu próprio dispositivo:** Se preferir uma alternativa (por exemplo, um alto-falante de conferência ou fone de ouvido pessoal), você pode emparelhá-lo pela câmera: Configurações → Bluetooth.

**Observações importantes:** 
> Quando um dispositivo de áudio estiver conectado com sucesso, você ouvirá uma mensagem de confirmação e verá, na parte superior da tela da câmera, um ícone de fone de ouvido.
> 
> Mantenha-se bem dentro do alcance da conexão Bluetooth, caso contrário, você corre o risco de perder a conexão de áudio. 

#### Conectividade
**Antes de começar:** Garanta a conexão com a internet por meio de:

- **Wi-Fi local** (preferencial)
- **Rede móvel** (se estiver fora do alcance do Wi-Fi)

**Largura de banda recomendada:** 10 Mbps de upload/download para streaming completo em 360° (~5 Mbps). Largura de banda menor (1–2 Mbps) só funciona quando você estiver parado.

##### Teste a velocidade da rede
- **Teste em um único local:** Use qualquer verificador de velocidade que você costuma usar (por exemplo, [Speedtest](https://www.speedtest.net)) para verificar tanto a largura de banda de upload quanto a de download.   
- **Teste caminhando pelo local:** Na câmera: Configurações → Rede → Teste de conexão. Caminhe por todo o espaço para confirmar a cobertura e a largura de banda.

##### Wi-Fi local
- Altamente recomendado para conexões estáveis.  
- Se o departamento de TI exigir inclusão na lista de permissões, localize o endereço MAC: Configurações → Sobre → Endereço Wi-Fi.

##### Rede móvel
**Opção A: Hotspot e SIM fornecidos no kit**  

- Conecte o hotspot GlocalMe ao bastão de bateria Telesin (ímã).  
- Isso garante que não haja interferência e mantém a conexão caso você se afaste da câmera.  
- Solução de problemas:
    - Confirme se o chip SIM pré-instalado está presente (não o Cloud SIM). 
 - Ative o 5G no Gerenciador de Cartões SIM.  
    - Verifique se o APN está correto para sua região ([Guia de configuração do APN](https://avatour.com/support/how-do-i-change-the-apn-on-my-glocalme-hotspot)).

**Opção B: Hotspot pessoal / SIM**
- Use seu próprio smartphone ou um hotspot dedicado.  

**Observações importantes:**  
> Mantenha o hotspot desligado enquanto estiver conectado ao Wi-Fi; ative-o somente quando estiver fora do alcance. O sistema operacional da câmera alterna dinamicamente entre redes Wi-Fi com base na intensidade do sinal e pode, inadvertidamente, mudar para o hotspot mesmo quando o Wi-Fi estiver disponível.

> Mantenha sempre o hotspot em linha direta com a câmera 360°, por exemplo, não coloque o hotspot no , pois seu próprio corpo ficará no caminho.

> As redes móveis podem limitar a largura de banda inesperadamente. Verifique com sua operadora os limites do plano de dados ou entre em contato com o suporte da Avatour se estiver usando nosso hotspot e cartão SIM.
 
> Em alguns casos, as redes 4G/LTE podem oferecer um sinal melhor do que as redes 5G. Sempre teste as duas opções.

##### Situações de baixa largura de banda
- Grave vídeos do local com antecedência para reprodução posterior ([guia de gravação](https://avatour.com/support/how-do-you-record-and-upload-360-videos-with-the-avatour-app)).  
- Compartilhe a transmissão da câmera do smartphone para complementar áreas com baixa largura de banda (0,1–0,3 Mbps de upload).

##### Sem conectividade
- Apenas vídeos pré-gravados podem ser usados ([guia de gravação](https://avatour.com/support/how-do-you-record-and-upload-360-videos-with-the-avatour-app)).

#### Outros participantes no local – Melhores práticas

Quando vários participantes entram em uma reunião ao vivo do Avatour a partir do mesmo local da câmera 360°, é fundamental gerenciar cuidadosamente o **áudio e a largura de banda**:  

- Cada smartphone, tablet ou laptop conectado no local consome largura de banda da rede e pode afetar negativamente a transmissão da câmera 360°.  
- Vários microfones e alto-falantes no mesmo espaço podem causar **retroalimentação de áudio**, tornando a experiência da reunião desagradável para todos os participantes.

Para lidar com esses desafios, siga estas **melhores práticas**:

- **Use fones de ouvido com fio ou sem fio:** de preferência com cancelamento de ruído para evitar eco e feedback.  
- **Modo no Local:** participe da reunião no modo no local quando estiver fisicamente presente próximo à câmera 360°, pois esse modo é otimizado para uso no local:
    - Silencia o microfone e o alto-falante do participante por padrão.
    - **Não** transmite a imagem da câmera do participante.
    - **Não** exibe a imagem da câmera 360° no navegador do participante.
    - Economiza largura de banda da rede, garantindo que a câmera 360° tenha o máximo de upload disponível para a transmissão ao vivo.
    - Útil quando um usuário deseja compartilhar detalhes específicos; você **pode compartilhar sua câmera** para vistas direcionadas.
- **Silenciar quando não estiver falando ativamente:** Evita feedback de áudio indesejado e distrações.
- **Use uma rede separada, se possível:** mantenha seu smartphone conectado a uma rede diferente daquela da câmera para reduzir interferências.

Seguir essas orientações garante um tour ao vivo tranquilo e de alta qualidade tanto para os participantes no local quanto para os remotos.

### 5.3 Aplicativo Avatour 360° Camera App {#avatour-360-camera-app}

O aplicativo Avatour 360° Camera App é executado diretamente no Pano X V2. Você também pode controlar a câmera pelo celular com o aplicativo Avatour Camera Control App (consulte a seção 5.4.2), mas os envios ainda ocorrem aqui, na Galeria da câmera.

Aqui estão (1) o menu principal, (2) Configurações e (3) Configurações de rede.

![Avatour 360° Camera App - Três Menus](https://res.cloudinary.com/avatour/image/upload/v1795447938/avatour-screenshot-cam-app-3-menu-screens.png) *Avatour 360° Camera App – 3 Menus*

**Captura Rápida** — Para uma gravação conveniente de vídeos em 360° offline no cartão de memória SD da câmera 360. — Para uma descrição detalhada, consulte [Como gravar e enviar vídeos em 360° com o aplicativo Avatour?](https://avatour.com/support/how-do-you-record-and-upload-360-videos-with-the-avatour-app). Recomendamos o uso de um dispositivo de áudio externo (conectado via Bluetooth). Observação: você também pode alterar o ângulo do vídeo de 360° para 270°, 180° e para vídeos e fotos 2D padrão, por exemplo, para focar ou ocultar áreas confidenciais — basta alterar os modos no canto inferior direito uma vez na tela de Captura Rápida (*no entanto, isso só é possível com uma resolução 4K selecionada nas Configurações para Captura Rápida — veja abaixo*)

**Reunião ao Vivo** — Para videoconferências ao vivo em 360°. Você verá seus espaços de trabalho e, ao clicar em um deles, iniciará a transmissão de vídeo ao vivo pela câmera 360°. Antes de participar da reunião com sua câmera 360°, você precisa conectar um dispositivo de áudio via Bluetooth. Para uma descrição detalhada, consulte [Como iniciar uma reunião de Captura ao Vivo com sua câmera Pilot?](https://avatour.com/support/como-iniciar-uma-reunião-no-Live-Capture-com-sua-câmera-Pilot)

Ao hospedar uma reunião do Live Capture com sua câmera 360°, você terá à disposição ferramentas de reunião semelhantes às disponíveis ao participar da reunião por meio de um navegador. Aqui está uma visão geral das diferentes telas às quais você terá acesso durante uma reunião ao vivo. Basta deslizar para o lado para alternar entre as visualizações.

![Avatour 360° Camera App - Três menus](https://res.cloudinary.com/avatour/image/upload/v1792394922/avatour-screenshot-cam-app-5-live-meeting-screens.png) *Avatour 360° Camera App - 5 telas durante uma reunião ao vivo*

Ao tocar na tela, você terá acesso a algumas configurações, a maioria das quais já foi descrita acima. Aqui está outra visão geral.

![Avatour 360° Camera App - Configurações durante reuniões ao vivo](https://res.cloudinary.com/avatour/image/upload/v1792394922/avatour-screenshot-cam-app-5-live-meeting-settings-screens.png) *Avatour 360° Camera App – Configurações durante reuniões ao vivo*

A opção “Otimizar movimento” serve principalmente para quando os espectadores estão usando óculos de realidade virtual, a fim de reduzir o risco potencial de enjoo e tremulação visual. O “Trava de direção” e a alteração do ângulo do vídeo são descritos acima.

**Galeria** — Encontre aqui todos os seus vídeos e fotos em 360°, prontos para serem enviados para o Avatour Web Console — não são necessárias etapas manuais adicionais, como costura de imagens ou conversões de formato de arquivo. Você pode enviar e excluir recursos em lote — toque em “Selecionar” na parte superior da tela. Antes do envio, você pode escolher várias etapas de processamento, como “Desfocar rostos”, gerar “Resumo por IA” e otimizar o sinal de áudio com “Melhorar a fala”. Você pode até mesmo escolher um espaço de trabalho para alocar o recurso — ele, é claro, também estará na seção geral de recursos do Web Console.

**Configurações** — Nas Configurações, você tem as seguintes opções:

- **Rede**: essa opção permite alterar a rede Wi-Fi à qual a câmera está conectada ou executar um teste de conexão de rede para verificar a taxa de transferência da transmissão
- **Áudio Bluetooth**: Conecte aqui qualquer dispositivo de áudio Bluetooth para Reuniões ao Vivo (obrigatório) e Captura Rápida (altamente recomendado). O microfone e o alto-falante embutidos na câmera não são muito potentes.
- **Captura ao Vivo**: Ajuste suas configurações de Captura ao Vivo de acordo com a largura de banda disponível, a sensibilidade de RV do convidado ou se as lentes de proteção da câmera estiverem instaladas:

    - **Taxa de quadros alvo (opcional)**: Ajuste a taxa de quadros do seu vídeo de Captura ao Vivo entre 15 fps, 24 fps e 30 fps. Taxas de quadros mais altas produzem um vídeo mais suave, mas exigirão mais largura de banda de upload. Padrão: 15 fps
    - **Taxa de bits alvo**: permite aumentar ou diminuir a taxa de bits máxima de streaming para sua Captura ao Vivo. Você pode definir sua taxa de bits alvo entre 1 Mbps e 10 Mbps. Taxas de bits mais altas resultam em maior resolução de vídeo, mas exigem mais largura de banda de upload. Padrão: 5 Mbps
    - **Otimizar movimento**: Isso diminuirá a taxa de quadros do vídeo, gerando menos carga na largura de banda de upload da sua rede e aumentando sua taxa de bits de streaming. Além disso, essa opção ajuda a reduzir a sensação de enjoo em participantes de RV. Padrão: Desativado
    - **Bloqueio de direção**: Isso “bloqueará” a visão de 360°, independentemente de como você mover a câmera 360°. Se você quiser que o vídeo em 360° acompanhe o movimento da câmera — por exemplo, se quiser “apontar” com a lente frontal para algo —, defina o Bloqueio de direção como Não. Assim, a câmera se comportará como uma câmera tradicional, o que pode ser mais útil para visitas guiadas. Padrão: Sim
    - **Orientação inicial**: Ao definir o Bloqueio de Direção como Não, você pode escolher qual lente (frontal ou traseira) deve ser a orientação inicial ao iniciar o vídeo ao vivo. Padrão: Olhando para o Operador, pois essa é a maneira mais natural de iniciar uma reunião ao vivo (= lente traseira). A Captura Rápida funciona de maneira diferente (a lente frontal é a Orientação Inicial por padrão — veja abaixo).

- **Captura Rápida**: Ajuste suas configurações de Captura Rápida de acordo com sua taxa de quadros de vídeo preferida, largura de banda disponível para uploads de vídeos gravados e outras preferências. Recursos relacionados a mapas, conforme explicado acima (por exemplo, visualização do mapa, anotações no mapa) são possíveis quando um sinal de GPS é recebido e a configuração de localização nas configurações nativas da câmera está ativada (deve estar por padrão). O ícone de localização/GPS no canto superior direito da tela da Captura Rápida deve estar verde. Pode levar alguns instantes para receber o sinal de GPS e estabelecer a conexão.
    - **Resolução**: Aqui você pode alterar a resolução. *(As resoluções de 6k são experimentais e exigem uma etapa manual de união na Galeria antes do envio para o Avatour Web Console.)*
 - **4k** - Esta é a resolução padrão e mantém um bom equilíbrio entre qualidade de vídeo e tamanho do arquivo.
 - **6k a 30 fps** *(requer uma etapa adicional de costura na Galeria)*
 - **6k a 10 fps** *(requer uma etapa adicional de costura na Galeria)* - Isso é útil se você quiser manter o tamanho do arquivo menor do que com os 30 fps, quando a suavidade do movimento for menos importante.
 - Para outras resoluções, você também pode usar os aplicativos nativos da câmera, inclusive no PanoX V2; para mais detalhes, consulte [Como gravar e enviar vídeos em 360° com o aplicativo Avatour?](https://avatour.com/support/how-do-you-record-and-upload-360-videos-with-the-avatour-app)
    - **Taxa de quadros alvo** *(disponível apenas para resolução 4K)* - Ajuste a taxa de quadros para suas gravações de vídeo em Captura Rápida entre 15 fps, 24 fps e 30 fps. Taxas de quadros mais altas produzem um vídeo mais suave, mas aumentam o tamanho do arquivo de vídeo e o tempo de envio. Recomendado: 30 fps
    - **Taxa de bits alvo** *(disponível apenas para resolução 4K)* Defina a taxa de bits alvo para uploads do Quick Capture entre 5 Mbps e 20 Mbps. Taxas de bits mais baixas aumentam a velocidade de upload, mas reduzem a qualidade do vídeo. Recomendado: 20 Mbps
    - **Bloqueio de direção**: O mesmo descrito acima na seção “Captura ao vivo”. A orientação inicial padrão é sempre a lente frontal para a Captura Rápida.

  > Consulte também nossa [Calculadora de tamanho de arquivo de vídeo do Avatour 360°](https://avatour.com/support/avatour-360deg-calculadora-de-tamanho-de-arquivo-de-vídeo) para obter mais orientações sobre as configurações acima e os tamanhos dos arquivos de vídeo. Para evitar ficar sem espaço de armazenamento, será exibido um alerta para que você possa interromper a gravação e liberar espaço (por exemplo, enviando vídeos da Galeria para os Recursos do Avatour Web Console).

- **Tutorial**: Acesse o breve tutorial para operadores de câmera.

- **Inicialização / Tela inicial**: Aqui você pode definir o Avatour como sua tela inicial padrão ao ligar a câmera. (Observação: escolha apenas o Avatour ou o Launcher2 entre as opções exibidas).

![Avatour 360° Camera App - Login na conta](https://res.cloudinary.com/avatour/image/upload/v1795508708/avatour-screenshot-cam-app-3-startup-screens) *Avatour 360° Camera App – Inicialização / Seleção da tela inicial*

- **Sobre**: Veja o número de série do dispositivo e a versão do software. Aqui você também pode verificar se há atualizações de software. Se for solicitada uma atualização de software, autorize-a nas configurações.

**Conta / Login** - Para fazer login com sua conta de host ou administrador do Avatour. Quando você estiver desconectado, os itens de menu “Reunião ao vivo” e “Login” ficarão desativados. Clique em “Login” para exibir o código de 6 dígitos, em seguida, acesse a seção “Dispositivo” no Console da Web em seu laptop e insira o código lá (veja também “Login do dispositivo” no item 4.1 acima). Você também pode escanear o código de barras com seu smartphone, o que o levará à seção “Dispositivo” no smartphone, onde poderá inserir o código de 6 dígitos (é necessário que você esteja conectado no seu smartphone).

![Avatour 360° Camera App – Login na conta](https://res.cloudinary.com/avatour/image/upload/v1795448535/avatour-screenshot-cam-app-3-login-screens) *Avatour 360° Camera App – Login na conta*

**Modo mãos livres** — Aqui você pode conectar seu smartphone via Bluetooth à câmera 360° para fazer capturas rápidas e iniciar/interromper uma reunião ao vivo a partir do seu smartphone. Atualmente, oferecemos suporte apenas ao Chrome em celulares Android para a página de conexão (Avatour.live/remote...). Digite o PIN de emparelhamento no seu smartphone e clique em “Conectar”. Siga as instruções no seu celular para emparelhar a câmera. 

![Avatour 360° Camera App - Login na conta](https://res.cloudinary.com/avatour/image/upload/v1795452577/avatour-screenshot-cam-app-1-plus-3-handsfree-screens.png) *Avatour 360° Camera App - Telas de modo mãos livres na câmera e no smartphone*

Após emparelhar com sucesso a câmera 360° com seu smartphone, você verá as duas telas acima à direita na tela do seu smartphone, que permitem usar a Captura Rápida e iniciar/interromper uma Reunião ao Vivo a partir do seu smartphone.

Isso se aplica a casos de uso em que, p.por exemplo, você queira operar a câmera 360° remotamente quando ela estiver montada em um capacete. Para conhecer as diferentes opções de montagem, consulte também [Quais são as várias opções de montagem para a câmera 360°?](https://avatour.com/support/what-are-the-various-mounting-options-for-o-hardware-da-avatour)

> **Dica:** Você também pode usar o Avatour Camera Control App no iOS e no Android como um controle remoto para a Pano X V2 (consulte a seção 5.4.2).

### 5.4 Avatour Camera Control App (iOS e Android) {#avatour-camera-control-app}
 
O aplicativo Avatour Camera Control conecta seu celular ou tablet a uma câmera 360°. O que você pode fazer depende da câmera:
 
|  | Pano X V2 | Insta360 X4, X4 Air, X5, X6 |
| --- | --- | --- |
| Para que serve o aplicativo | Controle remoto (mãos livres) | Captura rápida e envio |
| Captura rápida | Iniciar e parar gravações de vídeo | Fotos e vídeos |
| Reuniões ao vivo | Iniciar e encerrar reuniões ao vivo | Não disponível |
| Upload para o Avatour | A partir da **Galeria** na Avatour 360° Camera App na própria câmera (consulte a seção 5.3) | A partir da Avatour Camera Control App (consulte a seção 5.4.4) |
| Conexão com seu celular | Bluetooth | Bluetooth para localizar a câmera e, em seguida, o Wi-Fi da câmera |

#### 5.4.1 Introdução {#camera-control-app-getting-started}
 
**Você precisa de:**
 
- Uma conta Avatour
- Um celular ou tablet com o aplicativo Avatour Camera Control App instalado
- Uma câmera 360° compatível: Pano X V2 ou Insta360 X4, X4 Air, X5 ou X6
 
**Faça login:**
 
1. Abra o aplicativo e digite seu e-mail e senha da Avatour.
2. Se for necessária a autenticação de dois fatores (2FA), digite o código de 6 dígitos do seu aplicativo autenticador.
 
**A tela inicial possui três blocos:**
 
- **Câmera:** controle uma Pano X V2 remotamente ou conecte uma Insta360 para a Captura Rápida. O bloco indica se uma câmera está conectada.
- **Galeria:** visualize, renomeie, envie e exclua arquivos da sua Insta360 ou do seu celular (consulte a seção 5.4.4).
- **Conta:** veja seu nome, e-mail, empresa, plano e versão do aplicativo, ou saia da conta.
 
![Avatour Camera Control App - Tela inicial, seleção de câmera, Galeria e Conta](https://res.cloudinary.com/avatour/image/upload/v1798818759/avatour-screenshot-mobile-app-home-camera-gallery-and-account-screens_cydlnn.png) *Da esquerda para a direita: a tela inicial, a tela de seleção de câmera, a Galeria e a tela de Conta*

#### 5.4.2 Pano X V2: Controle remoto para captura rápida e reuniões ao vivo {#camera-control-app-pano-x-v2}
 
Com um Pano X V2, seu celular funciona como um controle remoto para a câmera – por exemplo, quando a câmera está montada em um capacete ou em um suporte (consulte [Quais são as diversas opções de montagem para a câmera 360°?](https://avatour.com/support/what-are-the-various-mounting-options-for-the-Avatour-hardware)). Você pode iniciar e interromper gravações de vídeo em Captura Rápida, bem como iniciar e encerrar reuniões ao vivo. A função de tirar fotos pelo aplicativo estará disponível em uma versão futura.
 
> **Importante:** Suas gravações ficam na câmera. Envie-as a partir da **Galeria** na Avatour 360° Camera App, diretamente na própria câmera (consulte a seção 5.3).
 
**Conecte o Pano X V2**

O aplicativo se conecta ao Pano X V2 via Bluetooth. Ative o Bluetooth no seu celular e permaneça a poucos metros da câmera.

1. Ligue a câmera.
2. No aplicativo, toque em **Câmera** e, em seguida, em **Pano X V2**.
3. Toque em **Escanear código QR** e escaneie o código QR exibido na câmera, ou digite o PIN de 6 dígitos e toque em **Conectar**.
 
Um cartão de detalhes aparece brevemente quando a câmera se conecta. Ele mostra o nome e o ID do dispositivo, o nível da bateria e o dispositivo de áudio conectado. Para ver o cartão novamente, toque no ícone da câmera. Para encerrar a conexão, toque em **Desconectar** no cartão.
 
**Gravar (Captura Rápida)**
 
1. Toque em **CAPTURA**.
2. Escolha um modo de lente: **360**, **270**, **180** ou **2D**. Os modos mais estreitos permitem que você foque em uma área específica ou mantenha áreas confidenciais fora da imagem. Eles só funcionam se a resolução da Captura Rápida na câmera estiver definida como **4k** (consulte a seção 5.3).
3. Toque no botão de gravação. Um cronômetro mostra há quanto tempo você está gravando. Para ativar ou desativar o microfone do headset, toque no ícone de Bluetooth.
4. Para parar, toque no botão novamente. A mensagem **Arquivo salvo na galeria** confirma que a gravação foi salva na Galeria da câmera.
 
![Avatour Camera Control App - Emparelhamento do Pano X V2 e Captura Rápida](https://res.cloudinary.com/avatour/image/upload/v1798818779/avatour-screenshot-mobile-app-pano-x-v2-pairing-and-quick-capture_z9ipx0.png) *Da esquerda para a direita: emparelhamento do Pano X V2, o cartão de detalhes após a conexão, escolha do modo de lente e uma gravação em andamento*
 
**Organizar uma reunião ao vivo**

Antes de começar, certifique-se de que:

- a câmera esteja conectada à sua conta do Avatour (consulte a seção 5.3, Conta / Login)
- um fone de ouvido ou alto-falante Bluetooth esteja conectado à câmera (consulte a seção 5.2, Considerações sobre áudio)
- você tenha o código da reunião do espaço de trabalho para o qual deseja transmitir
 
1. Toque em **LIVE**.
2. Digite o código de reunião de 5 caracteres do espaço de trabalho para o qual deseja transmitir. Você o encontrará no link da reunião (`https://avatour.live/join?s=xxxxx`) ou em **Informações da reunião** na própria reunião (consulte a seção 3.2.4).
3. Toque em **Iniciar reunião**. Enquanto a reunião estiver em andamento, o aplicativo exibe **Reunião ao vivo** e o nome do espaço de trabalho.
4. Para encerrar a reunião, toque em **Encerrar reunião**. A mensagem **Reunião ao vivo encerrada** confirma que a reunião foi encerrada.
 
![Avatour Camera Control App - Reunião ao vivo do Pano X V2](https://res.cloudinary.com/avatour/image/upload/v1798818799/avatour-screenshot-mobile-app-pano-x-v2-live-meeting_fza7z8.png) *Da esquerda para a direita: o campo do código da reunião, um código de reunião inserido e pronto para começar, uma reunião ao vivo em andamento e a reunião encerrada*

> **Observação:** Se uma reunião não puder começar, o aplicativo exibe uma mensagem explicando o motivo.

#### 5.4.3 Insta360: Captura Rápida {#camera-control-app-insta360-quick-capture}
 
Com uma Insta360, você grava fotos e vídeos em 360° usando o aplicativo e, em seguida, os envia para o Avatour (consulte a seção 5.4.4). As reuniões ao vivo não estão disponíveis com câmeras Insta360 no aplicativo.
 
**Antes de começar**
 
> **Configurações da câmera:** No aplicativo Insta360 ou na própria câmera, defina o modo de vídeo como 4K, 5,7K, 5,7K+ ou superior. Não use modos de loop, que dividem uma captura em vários segmentos.
 
- Carregue a câmera e verifique se há um cartão de memória inserido.
- Recomendamos um microfone externo, especialmente se você quiser usar o **resumo por IA**. Um áudio nítido proporciona melhores resultados (consulte a seção 6.5).
 
**Conecte a Insta360**

O aplicativo localiza a Insta360 via Bluetooth e, em seguida, se conecta à rede Wi-Fi da própria câmera. Ative o Bluetooth e o Wi-Fi no seu celular. Enquanto o celular estiver conectado à rede Wi-Fi da câmera, ele não terá conexão com a internet – o aplicativo solicitará que você troque de rede ao fazer o upload (consulte a seção 5.4.4).
 
1. Ligue a câmera e mantenha-a próxima ao seu celular.
2. No aplicativo, toque em **Câmera** e, em seguida, em **Insta360**.
3. Aguarde enquanto o aplicativo inicia a rede Wi-Fi da câmera e se conecta a ela. Você não precisa alterar nenhuma configuração de Wi-Fi manualmente.
 
Um cartão de detalhes aparece brevemente quando a câmera se conecta. Ele mostra a bateria e o carregamento, o espaço no cartão SD, o modelo, o número de série e o firmware – verifique-o antes de iniciar uma captura longa. Para ver o cartão novamente, toque no ícone da câmera na tela de captura. Para encerrar a conexão, toque em **Desconectar** no cartão.
 
**Tire fotos e grave vídeos**
 
1. Arraste a pré-visualização ao vivo com o dedo para olhar ao redor em 360°.
2. Escolha **FOTO** ou **VÍDEO**.
3. Toque no botão do obturador. Para vídeos, um cronômetro mostra há quanto tempo você está gravando.
4. Para parar um vídeo, toque no botão novamente.
 
Uma confirmação aparece após cada foto.
 
![Avatour Camera Control App - Captura Rápida Insta360](https://res.cloudinary.com/avatour/image/upload/v1798818740/avatour-screenshot-mobile-app-insta360-quick-capture_tgkbkk.png) *Da esquerda para a direita: conectando-se à rede da câmera, o cartão de detalhes após a conexão, a visualização ao vivo e uma gravação em andamento*
 
> **Observação:** Atualmente, as gravações da Insta360 são sempre em 360° completos. Ângulos de visão mais estreitos (270°, 180° ou 2D), como na Pano X V2, ainda não estão disponíveis para as câmeras Insta360.
 
> **Dica:** O aplicativo avisa quando o cartão SD da câmera estiver com pelo menos 75% da capacidade ocupada. Envie seus arquivos e exclua aqueles que não são mais necessários antes de continuar.

#### 5.4.4 Insta360: Galeria e envio {#camera-control-app-insta360-gallery-and-upload}
 
Enquanto uma Insta360 estiver conectada, a **Galeria** exibe os arquivos no cartão SD da câmera. Você também pode enviar fotos e vídeos da própria galeria do seu celular: toque em **Incluir fotos e vídeos deste dispositivo** e, em seguida, selecione-os e envie-os da mesma maneira.
 
- **Arquivo único:** toque nele e escolha **Enviar** ou **Excluir**, ou toque no ícone de lápis para renomeá-lo.
- **Vários arquivos:** toque em **Selecionar**, escolha os arquivos e, em seguida, toque no ícone de envio ou exclusão.
- **Atualizar a lista:** deslize para baixo.
 
> **Observação:** Renomear define o título do recurso no Avatour. O nome original do arquivo permanece o mesmo.
 
> **Importante:** **Excluir** remove o arquivo do Insta360 ou do celular que você está visualizando. Certifique-se de que o arquivo tenha sido enviado primeiro.
 
**Depois de tocar em “Enviar”:**
 
1. Escolha suas opções de processamento. As configurações da sua organização determinam quais opções você vê.
    - **Desfocar rostos** oculta os rostos.
    - **Melhorar a fala** torna as vozes no vídeo mais nítidas.
    - **Resumo por IA** cria um resumo e destaca os principais tópicos a partir do áudio do vídeo.
2. Toque em **Próximo** e, em seguida, adicione os arquivos a qualquer espaço de trabalho do qual você seja proprietário ou tenha permissão para editar, ou pule esta etapa.
3. Toque em **Enviar**. Se o aplicativo solicitar que você mude de rede, conecte-se a uma rede Wi-Fi com acesso ao Avatour ou use dados móveis.
4. O aplicativo copia cada arquivo da câmera para o seu celular e, em seguida, o envia. Mantenha o aplicativo aberto até que apareça uma marca de seleção em cada arquivo.
 
![Avatour Camera Control App – Galeria Insta360 e envio](https://res.cloudinary.com/avatour/image/upload/v1798818819/avatour-screenshot-mobile-app-insta360-gallery-and-upload_k9dghf.png) *Da esquerda para a direita: seleção de arquivos na Galeria, opções de processamento, adição dos arquivos às áreas de trabalho e um arquivo sendo copiado da câmera antes do envio*
 
> **Observação:** Após um upload bem-sucedido, a cópia no seu celular é excluída automaticamente. O original permanece no cartão SD da Insta360 até que você o exclua.
 
> **Importante:** arquivos em 360° podem ser muito grandes, portanto, use uma boa conexão Wi-Fi. O upload via LTE ou 5G pode esgotar seu plano de dados.
 
> **Observação:** Os arquivos da Insta360 (.insv e .insp) são unificados na nuvem e exportados na resolução mais alta. Você poderá encontrá-los em **Ativos** no Console da Web (consulte a seção 4.2.2).

## 6. Recomendações sobre melhores práticas {#best-practice-advice}

### 6.1 Primeiros usos (informais) e familiarização

Para seus primeiros usos e para se familiarizar com o Avatour Web Console e o Avatour Turnkey Kit, recomendamos as seguintes etapas:

1. Leve o kit para casa e experimente-o com a família e os amigos usando sua conexão de internet doméstica.
2. Leve o kit para o escritório e conecte-se à rede corporativa (podem surgir questões relacionadas à empresa, como firewalls corporativos — mas você já sabe, desde a etapa um, que o Avatour está funcionando, e esse é um assunto a ser resolvido pela sua equipe de TI com a ajuda da Avatour).
3. Comece a usar o Avatour no local (fora do escritório), no local da reunião para o qual os participantes remotos normalmente precisariam se deslocar. Outras questões relacionadas à conectividade podem surgir. O Avatour ajudará em cooperação com sua equipe de TI.
4. Comece a usar com participantes remotos internos e externos.

### 6.2 Antes de uma reunião ao vivo com vídeo em 360°

- Recomendamos fazer um tour gravado em vídeo 360° antes de qualquer tour ao vivo, se o tempo permitir, por três motivos: (1) Ter uma solução alternativa para o tour ao vivo, (2) ter algo para documentação e revisão posterior (além do tour ao vivo gravado) e (3) começar a criar uma biblioteca de vídeos em 360° de todos os seus locais, o que pode ser útil para diversos casos de uso. 
- Todos os componentes do kit devem ser carregados por pelo menos 90 minutos antes da reunião ao vivo. Recomendamos manter todos os dispositivos em carregamento contínuo quando não estiverem em uso. Dessa forma, todos os dispositivos estarão sempre prontos, inclusive para reuniões improvisadas e não planejadas.
- Tenha o kit totalmente montado (1. base do tripé + 2. bateria Ulanzi / bastão extensível Telesin + 3. câmera 360°).
- Confirme se um Workspace foi criado para hospedar uma reunião ao vivo e inclua todos os recursos relevantes.
- Convide todos os participantes para a reunião por meio do seu Espaço de Trabalho. Isso cria um convite nos calendários de todos os participantes e inclui o link de convite para a reunião.
- Emparelhe e conecte à câmera os fones de ouvido ou alto-falantes Bluetooth que você planeja usar durante o tour.
- Todos os usuários de smartphones no local devem se conectar a uma rede diferente daquela da câmera. Isso reduzirá a carga na largura de banda da rede da câmera.
- Se você estiver sozinho como operador de câmera, leve um smartphone com você caso queira compartilhar a tela do smartphone e mostrar detalhes mais precisos.
- Confirme se a câmera 360 pode se conectar ao seu Wi-Fi local.
- Antes de uma reunião do Avatour, planeje o trajeto que você seguirá pelas instalações. Faça uma reunião de teste do Avatour com a câmera e verifique se todas as áreas têm taxas de bits acima de 1 Mbps de largura de banda. Isso pode ser visto na própria tela da câmera ou, como participante remoto, acessando “Configurações” e ativando a opção “Mostrar taxa de bits”.
- Se você perceber que algumas áreas têm pouca ou nenhuma largura de banda, é melhor tirar fotos ou fazer uma gravação. Esses materiais podem então ser apresentados durante a reunião para que os participantes remotos possam analisá-los. Você pode seguir o guia acima, que explica nosso recurso “Captura Rápida” para gravação offline e envio de vídeos/imagens.
- Se houver participantes remotos na reunião que nunca tenham usado o Avatour antes, forneça a eles um breve resumo da plataforma, suas funcionalidades (vídeo ao vivo em 360°, recursos, capturas de tela, anotações, destaque) e as ferramentas da reunião.
- Você pode começar em outra solução de videoconferência (por exemplo, Teams, Zoom, Google Meet), mas, antes de migrar para o Avatour, feche completamente o outro aplicativo de videoconferência. Em alguns casos, esses outros aplicativos priorizam o microfone, os alto-falantes e a webcam do seu dispositivo, fazendo com que eles sejam desativados para o Avatour. Além disso, NÃO execute o Avatour E outra videoconferência ao mesmo tempo, pois isso reduzirá a largura de banda disponível.
- Se você planeja usar a câmera 360° em um ambiente com temperatura elevada, recomenda-se usar o módulo de resfriamento (apenas no Pilot Pano). Isso ajudará a reduzir as chances de a câmera superaquecer e desligar automaticamente.

### 6.3 Ao operar a câmera no local para uma reunião ao vivo com vídeo em 360°

- Ao operar a câmera, certifique-se de **andar devagar** e **parar com frequência para apoiar a câmera no tripé**. Isso contribui para (1) a qualidade do vídeo, já que você gera menos dados de vídeo ao não mover a câmera desnecessariamente, e (2) reduz qualquer possível interrupção no vídeo quando a conexão de rede da câmera alterna entre pontos de acesso Wi-Fi (APs).
- Segure a câmera à sua frente, acima do nível dos olhos. Isso permite que todos os participantes remotos vejam a maior parte da área ao seu redor.
- Nos casos em que a câmera precisar permanecer estável, use o tripé e ajuste a câmera na altura correta, de preferência ao nível dos olhos.
- Sempre que possível, conecte a câmera à sua rede Wi-Fi local. Em áreas sem acesso a Wi-Fi, use o hotspot fornecido ou o seu próprio. Mantenha o hotspot sempre desligado quando não estiver em uso em ambientes internos, pois, caso contrário, a câmera 360° poderá se conectar ao hotspot, o que não é desejável em ambientes internos. Sempre mantenha o hotspot em linha reta com a câmera 360°, por exemplo, não coloque o hotspot no bolso de trás da calça, pois seu próprio corpo ficará no caminho.
- Quando a taxa de bits da câmera começar a cair abaixo de 2 Mbps, ande mais devagar ou pare completamente até que o sinal se estabilize novamente. Isso geralmente acontece quando você muda de um ponto de acesso Wi-Fi para outro. 
- Se você souber que a conectividade e o vídeo vão falhar ao se deslocar para um local específico (exemplo: ao sair de uma área de produção interna para uma área externa), avise os participantes remotos com antecedência.
- Se precisar mostrar algo com muitos detalhes ou letras pequenas, você pode se aproximar bastante com a câmera 360° e também usar seu próprio smartphone ou o de um participante no local para participar da reunião e exibir a câmera (traseira) do seu/dele.
- Se possível, recomendamos que haja mais uma pessoa no local para ajudar com o compartilhamento da câmera do smartphone descrito acima, pois isso costuma ser útil ou necessário.
- O ideal é que os usuários de smartphones no local participem da reunião (1) no modo presencial e (2) em uma rede diferente daquela que a câmera está usando, para não ocupar largura de banda de upload essencial da câmera 360°.
- Todos os participantes no local que estiverem participando por meio de seus smartphones devem ter o microfone silenciado, a menos que estejam falando ativamente.

### 6.4 Ao operar a câmera no local para captura rápida (gravação de vídeo 360° offline)

- As orientações acima, não relacionadas à conectividade, também se aplicam, em geral, à gravação offline (por exemplo, vá devagar).
- Sempre use um fone de ouvido Bluetooth externo.
- Verifique se o GPS está funcionando quando necessário.
- Antecipe o que os espectadores vão querer ver; por exemplo, detalhes: aproxime-se bastante com a câmera 360° e aguarde alguns instantes.
- Coloque a câmera no chão e aponte para os objetos que deseja destacar. Se você definir o “Bloqueio de direção” como “Não”, poderá até mesmo apontar para algo com a câmera 360° (por exemplo, usando a lente frontal).  
- Se você estiver gravando para um relatório gerado por IA, consulte a próxima seção.
- Está gravando com uma Insta360? Use a Avatour Camera Control App para capturar e enviar (consulte as seções 5.4.3 e 5.4.4).

### 6.5 Obtendo os melhores resultados dos relatórios de IA {#ai-best-practice}

Tenha o objetivo final em mente: seu relatório. Pense no seu tour como um prompt composto por áudio e vídeo – quanto mais claro e bem estruturado ele for, melhor a IA poderá gerar seu **relatório de ativos** (resumo executivo, resumo por locais, notas, tópicos, transcrição) e, se você usar um modelo de inspeção, seu **relatório de espaço de trabalho**.

**Antes do passeio**

- Sempre use um dispositivo de áudio Bluetooth externo – um sinal de áudio nítido é fundamental para o processamento da IA.
- Planeje a rota que você deseja percorrer.
- Se desejar um relatório do espaço de trabalho, envie seu **modelo de inspeção** (na seção Conta) e selecione-o como **Modelo de Relatório** nas configurações do Espaço de Trabalho. Familiarize-se com suas seções e perguntas.

**Durante a visita**

- Mencione informações gerais (por exemplo, nome do local, tamanho do local, data da inspeção) no início da visita.
- Nomeie cada seção do local (por exemplo, sala, área, nível) ao entrar nela e diga quando sair. Visite uma seção após a outra. Se você retornar a uma seção mais tarde, diga que está de volta a ela – caso contrário, a IA poderá atribuir seus comentários à seção errada.
- Comente sobre as coisas enquanto estiver na seção correta e enquanto elas estiverem à vista, para que seus comentários sejam ancorados no momento certo na linha do tempo – e, se a IA puder detectar o objeto, até mesmo na posição correta no vídeo.
- Descreva os problemas e as ações necessárias com clareza. A IA detecta essas menções e cria **Notas Geradas pela IA (Evidência Verbal Implícita)** a partir delas.
- Nomeie o objeto específico sobre o qual você está comentando enquanto ele estiver em exibição – a IA usa isso para posicionar a nota nesse objeto no vídeo.
- Para garantir que uma nota seja criada em um ponto específico, use um comando de voz (“fazer uma nota”, “anotar” ou “inserir nota”) para criar uma **Nota por Comando de Voz**.
- Se você usar um modelo de inspeção, consulte suas seções e perguntas e use a mesma terminologia, para que a IA possa associar seus comentários a elas.
- Não é possível fazer medições a partir do vídeo: meça com um dispositivo adequado e leia os valores em voz alta, incluindo as unidades.
- Fale alto e claro, faça uma breve pausa entre os itens e evite conversas paralelas – tudo o que for dito passa a fazer parte da transcrição.

**Após a visita guiada**

- Ao fazer o upload a partir da Galeria (no Pano X V2 ou na Avatour Camera Control App), selecione **Resumo por IA** e **Aprimorar fala**.
- Aprove as notas geradas pela IA no **Painel de Controle do Espaço de Trabalho** e, em seguida, posicione-as e finalize-as junto com suas notas de comando de voz.
- Verifique os resumos e o relatório da área de trabalho e edite-os quando necessário. Os resultados da IA são rascunhos para sua revisão.

Quanto mais apoio você der à IA durante a visita guiada, menos edições serão necessárias no seu relatório final.



