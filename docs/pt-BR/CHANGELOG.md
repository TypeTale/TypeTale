# TypeTale · Novidades

[简体中文](../../README.md#更新日志) · [繁體中文](../zh-Hant/CHANGELOG.md) · [English](../en-US/CHANGELOG.md) · [日本語](../ja-JP/CHANGELOG.md) · [한국어](../ko-KR/CHANGELOG.md) · [Español](../es-ES/CHANGELOG.md)<br>
**Português** · [Tiếng Việt](../vi-VN/CHANGELOG.md) · [Français](../fr-FR/CHANGELOG.md) · [Deutsch](../de-DE/CHANGELOG.md) · [Bahasa Indonesia](../id-ID/CHANGELOG.md) · [Русский](../ru-RU/CHANGELOG.md)

[Voltar ao TypeTale](./README.md) · [Histórico completo em chinês simplificado](../../README.md#更新日志)

## v9.1.103

### 1. Modelos e geração

**1.1** HappyWan disponível nas versões promocional, padrão e Prime, com 480p, 720p e 1080p e duração de 2 a 45 segundos.

| CNY por segundo no lançamento | 480p | 720p | 1080p |
| --- | ---: | ---: | ---: |
| HappyWan (Com desconto) | 0.15 | 0.30 | 0.60 |
| HappyWan | 0.26 | 0.51 | 1.02 |
| HappyWan Prime | 0.43 | 0.86 | 1.71 |

**1.2** Os modos Rápido e Alta qualidade selecionam um modelo de imagem e trocam automaticamente em caso de falha. Novos modelos MiniMax H3 e omni-image-2.6 (flare e sunburst).

**1.3** Modos Alta qualidade e Econômico para linguagem. A lista reduzida inclui MiniMax-M4 e step-5. As escolhas antigas continuam funcionando.

**1.4** Os dois modos de vídeo com referências aceitam prompts para os quadros inicial e final. Nomes de famílias revisados no Jimeng CLI.

**1.5** Conversão mais compatível, correção de tela preta sob demanda e extração mais precisa do último quadro.

**1.6** O plano não fica mais em geração quando a plataforma indica falha.

### 2. De texto para vídeo

**2.1** Projetos novos usam um único prompt por plano com estilo visual e instrução para omitir legendas. Projetos antigos permanecem iguais.

**2.2** Planos consecutivos da mesma cena usam uma captura do cenário anterior em vez de anexar o vídeo automaticamente.

**2.3** Avalie o resultado abaixo das versões do vídeo. Telas grandes oferecem mais espaço para vídeo, ideias e extração em tempo real.

**2.4** A geração de ideias continua ao reabrir o projeto. Removido o limite total de duas horas por lote.

**2.5** Correções para mistura de recursos entre projetos simultâneos, falhas na consulta de modelos e estimativas com preços demorados, união de cenas e análise da iluminação.

### 3. TypeTale Agent e criação com IA

**3.1** Arraste imagens e vídeos para a tela de criação. O agente identifica os arquivos e cria o projeto.

**3.2** Suporte a MiniMax-M4 e step-5. A lista de conversas carrega mais rápido.

### 4. Visualizações personalizadas e oficina

**4.1** Continue em uma nova conversa. As anteriores ficam arquivadas para leitura. O contexto reduzido diminui o consumo.

**4.2** Ative ou instale em um clique os plugins necessários à visualização. Publique dependências privadas junto com ela.

### 5. Tela de criação, Jimeng CLI e Skills

**5.1** Correções na geração local de imagens, na renovação da sessão e no salvamento. A espera para enviar tarefas à tela de criação passa a 3 minutos.

**5.2** O Jimeng CLI aguarda o resultado ou cancelamento manual sem encerrar por tempo excedido.

**5.3** Corrigidos saltos de progresso, falhas ao retomar tarefas ativas e avisos incorretos de erro na criação do projeto.

### 6. Remix de vídeo, conversão de roteiro e exportação

**6.1** Defina a duração máxima por plano. Detecção de duração e extração de quadros, legendas e áudio mais confiáveis.

**6.2** A conversão em roteiro exibe o progresso e trata atrasos. Correções nos separadores de modelos criptografados, na recuperação de erros de análise e na retomada após reiniciar.

**6.3** Correções nas legendas gravadas no MP4 e nas imagens de referência. Sem mídia para exportar, pastas vazias não são abertas.

## v9.1.88

### 1. Visualizações personalizadas e loja

**1.1** Adicione visualizações a projetos, barra lateral, configurações, biblioteca e tela de criação.

**1.2** Crie e ajuste visualizações conversando com a IA da oficina, inclusive após a instalação.

**1.3** Publique, compre, instale, atualize e desinstale visualizações na loja.

**1.4** Mantenha pressionado para ordenar botões na barra lateral, no seletor de visualizações, na biblioteca e nas configurações. Oculte ou restaure botões nativos.

### 2. Tela de criação

**2.1** A tela de criação local abre e alterna mais rápido e aceita visualizações personalizadas.

### 3. Edição e exportação

**3.1** Exporte em MP4 escolhendo resolução, taxa de quadros, áudio original, dublagem, música e legendas.

**3.2** Transições, velocidade, legendas, fades e importação de mídia local.

**3.3** Alterne entre Eleven Music v2 e MiniMax Music 2.6 com estimativas em tempo real.

**3.4** As prévias e miniaturas preservam a proporção, inclusive de imagens verticais.

**3.5** Correções em vídeos longos cortados, reprodução após sair da página, volume e silenciamento da música.

**3.6** Aumento de resolução mais rápido na exportação e correção da seleção múltipla indevida de colunas.

### 4. Idiomas

**4.1** Total de 12 idiomas com chinês tradicional, inglês, japonês, coreano, espanhol, português, francês, alemão, vietnamita, indonésio e russo.

**4.2** Exporte modelos e importe pacotes nas configurações. As atualizações preservam os pacotes.

### 5. Modelos e ferramentas de vídeo

**5.1** A plataforma TypeTale recebeu Seedance 2.5 Flash para vídeo e os modelos de linguagem abaixo.

- OmniO-6.2-astra / OmniO-6.2-sol
- qwen4-max / qwen3.8-flash / qwen3.8-omni-flash
- GLM 5.2 / 5.3 / 5.3 Flash

**5.2** Continuidade de vídeo, detecção e remoção automática de legendas e aumento de resolução na nuvem.

### 6. TypeTale Agent

**6.1** Modo aberto a todos. F1 substitui o botão da barra de título e alterna entre a área de trabalho e o agente.

**6.2** Temas claro e escuro, menções @, inclusão dos cartões selecionados à direita, abas e preenchimento automático.

**6.3** Execução em segundo plano, custo por rodada e aviso de conclusão. Por padrão, apenas ações pagas pedem confirmação.

**6.4** Copie uma Skill para uma IA externa em um clique. Arraste ou cole pastas e arquivos compactados para importar.

### 7. De texto para vídeo

**7.1** Escolha modelos de imagem e vídeo e duração máxima. Se o novo limite for menor, volte ao modelo anterior ou gere apenas clipes compatíveis.

**7.2** Baixe todas as imagens e salve automaticamente. Alterne as versões de cada plano, pause e retome a geração de prompts.

**7.3** As variantes de personagens podem usar a imagem original. Planos sem referência são ignorados com um aviso antes de prosseguir.

**7.4** Correções na prévia de vozes sem som, no progresso desatualizado ao voltar e em desconexões durante conversões longas.

### 8. Criação com Skills

**8.1** Removida a verificação de qualidade. Restam roteiro, extração de recursos e divisão em planos. O refinamento de prompts continua disponível.

**8.2** A lista oficial mantém apenas Skills selecionadas e ferramentas do assistente.

### 9. Outras melhorias e correções

**9.1** Removidos a página de processamento de texto e seu atalho.

**9.2** Filtre os modelos de prompt por origem oficial, criptografia e categoria do modelo. Crie categorias próprias.

**9.3** Anexe até 9 imagens ou vídeos e confira as mídias enviadas pelo suporte.

**9.4** Inicialização mais rápida. Correções nos filtros com a barra recolhida, em duplicatas de personagens, cenários e objetos e no resumo de custos.

**9.5** Adicionadas 80 vozes predefinidas.

**9.6** Altere a duração abaixo do botão de geração.

**9.7** Clique com o botão direito em uma ação individual para abrir a operação em lote correspondente.

## v9.1.69

### 1. Tela de criação

**1.1** A tela integrada usa a conta e as funções da versão web.

**1.2** Todos os planos aparecem ao abrir. Clique com o botão direito para localizar um plano.

**1.3** Crie planos na tela e sincronize imagens de personagens, cenários e objetos nos dois sentidos.

### 2. Modelos de vídeo

**2.1** MiniMax H3 Express custa 0,01 CNY por segundo. Opção rápida e econômica de qualidade básica, aceita texto e referências visuais em 480p ou 608p, sem referência de áudio.

**2.2** MiniMax H3 Pro em 480p, 768p, 1080p e 2K. A seleção de 768p não volta mais para 480p.

**2.3** A promoção temporária exige ao menos 3 segundos e não aceita quadros inicial e final nem sincronização labial. As configurações anteriores são ajustadas.

**2.4** Resolução, proporção e duração são sincronizadas entre projetos abertos que usam o mesmo modelo.

### 3. Personagens, cenários e objetos

**3.1** Exclusão em lote e envio de imagens à lixeira.

**3.2** Importação e exportação JSON para transferir dados entre computadores.

**3.3** Reabrir o projeto não reenvia imagens em geração.

### 4. De texto para vídeo

**4.1** Estilos agrupados em filmagem real, 3D e 2D. Projetos antigos preservam estilos descontinuados.

**4.2** A divisão respeita a proporção escolhida. Sem duração informada, o diálogo define o tempo em vez de agrupar planos em blocos de 5 segundos.

**4.3** Novas tentativas, desconexões e esperas não duplicam a geração nem a cobrança de planos enviados ou concluídos.

**4.4** Usar o vídeo anterior mantém as imagens de referência.

**4.5** Os vídeos continuam disponíveis ao reabrir. A geração pode ser retomada após fechar o projeto.

**4.6** Botões ficam desativados durante a execução anterior, sem alertas repetidos.

**4.7** O fluxo para e informa se faltam imagens de referência, saldo ou chave.

### 5. Criação com Skills

**5.1** Escreva o roteiro, extraia os recursos, planeje os planos e crie o projeto.

**5.2** O texto distribuído pelos planos reproduz o roteiro. A primeira Skill define o formato.

**5.3** O cancelamento interrompe a cobrança imediatamente. O trabalho restante pode ser retomado.

### 6. Assistente de IA

**6.1** Compare versões de texto e prompts e desfaça alterações individuais.

**6.2** A rodada termina quando a tarefa entra na fila. O resultado volta à conversa quando fica pronto.

**6.3** Pesquisa na web.

### 7. Inferência, geração e contas

**7.1** Os planos anterior e seguinte voltam a incluir seus prompts.

**7.2** Prompts truncados não são salvos. Resultados recebidos antes da desconexão ficam no plano.

**7.3** Downloads que não são vídeos indicam falha. Vídeos danificados podem ser baixados novamente.

**7.4** O saldo aparece com a chave do TypeTale. Recargas próximas não exigem novos logins.

**7.5** O progresso na página inicial conta os planos com vídeos gerados.

[Histórico completo em chinês simplificado](../../README.md#更新日志) · [Voltar ao TypeTale](./README.md)
