# Documentação completa — TOKEN SURVIVOR

> Nome atual do aplicativo (antes: **Token Usage Dashboard - Economia**). O nome do repositório (slug) continua o mesmo.

Painel pessoal para acompanhar a **cota semanal gratuita do Muse**, o **estado da máquina** onde o assistente roda e o **inventário de skills** instaladas. Três abas, navegadas pela barra inferior: **Cota · Sistema · Skills**.

> **Princípio de honestidade do painel:** o Muse informa o uso **em porcentagem da cota**, nunca em contagem exata de tokens. Por isso este painel trabalha **só com % real**. Qualquer número de tokens que você veja em outro lugar é conversão ou chute — aqui, não existe.

---

## 1. Visão geral

**O que ele pode fazer**

- Mostrar quanto da cota semanal gratuita já foi usado e quanto resta, em %.
- Estimar se a cota dura até o reset, pelo ritmo dos últimos dias.
- Mostrar o consumo dia a dia (mapa de calor e gráfico de 14 dias).
- Medir a máquina ao vivo: disco, CPU, memória, especificações.
- Guardar o histórico das especificações e comparar "antes × agora".
- Listar todas as skills (suas e do sistema), com busca, temas e especialistas.
- Ligar e desligar skills suas de verdade, uma a uma ou por especialista.
- Exportar os dados de cada aba em CSV.

**O que ele não pode fazer**

- **Não conta tokens exatos** — o Muse não fornece esse número a ninguém.
- **Não bloqueia nem limita o uso** — quem impõe o limite é o próprio Muse, fora do painel. O painel só informa.
- **Não gasta cota por ser usado** — abrir o painel, tocar nos botões e exportar CSV não consome nada. Quem consome cota é o assistente trabalhando (conversando, construindo, editando).
- **Não desliga skills do sistema** — a pasta delas é somente leitura (ver tema 9).
- **Não inventa status de conector** — o que não pode ser verificado aparece como "sem verificação" (ver tema 7).

---

## 2. Aba Cota — o cartão principal

Mostra a foto atual da semana:

- **% restante em destaque** (número grande) e o selo de situação: *Sob controle*, *Atenção* ou *Perigo*, conforme os marcos da barra.
- **Barra de progresso** com marcos em **50% (amarelo), 70% (laranja) e 85% (vermelho)** de uso.
- **Cota usada** em %.
- **Reset da cota**: em quantos dias e a data/hora exata do próximo reset.
- **Projeção**: em quantos dias a cota acabaria no ritmo atual — e o aviso quando ela dura até o reset.
- **Última leitura**: data e hora da medição mais recente usada no cartão.

**Exemplo prático:** restante em 51%, usada 49%, reset "em 2 dias", projeção "acaba em 6,8 dias" → a semana está folgada: no ritmo de hoje, a cota passa do reset.

**Pode:** dar a situação da semana de relance e a projeção de duração.
**Não pode:** prometer que a projeção se cumpra — ela é uma média do ritmo passado; um dia pesado muda tudo. Também não converte % em tokens.

---

## 3. Aba Cota — Mapa de uso (mapa de calor)

Um quadradinho por dia, nas **últimas 18 semanas** (colunas = semanas, linhas = dias da semana, estilo GitHub).

- **Verde apagado** → dia sem consumo medido.
- **Verdes cada vez mais fortes** → faixas de consumo do dia: até 3%, até 7%, até 14% e acima de 14% da cota.
- **Tocar num quadradinho** mostra o dia e o % exato daquele dia.
- O mapa enche a cada atualização diária: dia sem medição fica apagado, nunca preenchido com chute.

**Exemplo prático:** dois dias verdes fortes seguidos = dois dias pesados de trabalho do assistente; uma semana quase toda apagada = semana leve.

**Pode:** revelar o seu padrão de uso ao longo dos meses.
**Não pode:** mostrar dias anteriores à primeira medição — o histórico começa no dia em que o painel foi criado.

---

## 4. Aba Cota — Consumo diário (14 dias) e ritmo seguro

Gráfico com os últimos 14 dias em **duas séries de propósito**: o % consumido em cada dia e a linha do **ritmo seguro/dia** (o quanto daria para gastar por dia, em média, para a cota durar a semana inteira).

- Dia **acima** da linha do ritmo seguro = dia "caro".
- Dia **abaixo** = dia econômico.
- Os dois eixos usam a mesma escala, para a comparação ser justa.

**Pode:** mostrar se os dias pesados são exceção ou hábito.
**Não pode:** dizer *em quê* a cota foi gasta — o Muse não separa o consumo por tipo de atividade, então não existe "gastei X em imagens, Y em conversa" neste painel.

---

## 5. Aba Cota — Semana atual × anterior e Reserva de indicações

- **Semana atual × anterior:** compara o % total desta semana com o da semana passada, lado a lado. Na primeira semana de uso ainda não há semana anterior — o bloco passa a valer a partir do primeiro reset.
- **Reserva de indicações:** os tokens de indicação (bônus de convite) aparecem como **reserva secundária**: total, % usado e quanto resta. É um estoque separado, para emergências — **não** é a cota principal.

**Pode:** mostrar tendência (usando mais ou menos que na semana passada) e o tamanho da reserva.
**Não pode:** misturar as duas coisas — a reserva não "completa" a cota semanal; são saldos diferentes.

---

## 6. Atualização das leituras

- **Botão Atualizar** (ícone de recarregar no topo da aba): faz uma leitura oficial nova na hora e grava um registro (snapshot) no banco do painel.
- **Atualização automática diária** (de manhã): lê a cota e grava o dia, para o mapa e o gráfico nunca dependerem de você lembrar.
- Cada leitura grava: data, % do dia, % usada, % restante, data do reset, média diária, projeção e dias até o reset.

**Pode:** manter o histórico sozinho, um registro por dia.
**Não pode:** recuperar dias passados sem leitura — se não houve leitura num dia, ele fica sem medição (e o mapa mostra apagado).

---

## 7. Aba Sistema — Armazenamento e composição do disco

- **Armazenamento:** total do disco, quanto está **livre** e quanto está **usado**, medido na hora, direto no disco.
- Separação honesta do uso: **seus arquivos** (sua pasta de trabalho) × **parte do sistema** (o Muse e o ambiente dele).
- **Composição do disco:** gráfico de rosca com livre × seus arquivos × sistema, em GB e %.
- **Skills ativas:** total de skills ligadas, dividido entre "suas" e "do sistema" (e quantas suas estão desligadas, quando houver).

**Exemplo prático (hipotético):** se o painel mostrar a maior parte do disco livre e os seus arquivos ocupando só uma fração pequena do usado, a leitura é simples — quase tudo é espaço livre, e o que é seu ocupa pouco.

**Pode:** dizer exatamente quanto do disco é seu e quanto é da plataforma.
**Não pode:** apagar arquivos nem liberar espaço — é um painel de leitura, não um limpador de disco.

---

## 8. Aba Sistema — Uso ao vivo, Especificações e Histórico

- **Uso ao vivo:** CPU e memória **no momento da abertura** (muda a cada abertura — é uma foto, não uma média).
- **Especificações:** assistente e modelo, sistema operacional, kernel, modelo e núcleos da CPU, memória total, rede, IP local, tempo ligado e arquitetura.
- **Histórico de especificações:** **toda medição fica gravada** num banco de histórico. Um **seletor de data** permite escolher um dia anterior e ver o comparativo **Antes × Agora**, com destaque no que mudou.

**Exemplo prático (hipotético):** a máquina pode mudar de um modelo de CPU para outro de um dia para o outro — a máquina virtual é substituída de tempos em tempos, e o histórico permite comparar antes × depois e provar "era assim, ficou assado".

**Pode:** registrar a evolução da máquina e comparar qualquer data gravada com o estado atual.
**Não pode:** prever a próxima troca de máquina nem voltar no tempo antes da primeira medição gravada. E atenção: especificação é **sempre medida ao vivo** — nada aqui é texto fixo.

---

## 9. Aba Sistema — Integrações instaladas (conectores)

Lista todas as integrações instaladas, cada uma consultada **ao vivo** pelo seu próprio comando de status:

- **Anel verde neon ao redor do nome** = integração **conectada e ativa**.
- **Nome esmaecido, sem anel** = não conectada **ou** sem como verificar.
- Algumas integrações (como serviços de busca, ingressos e compras) **não têm comando de status**: aparecem como **"sem verificação"** — o painel se recusa a chutar ligado/desligado.
- Rodapé da seção: "X ligadas de Y" — só contam as verificadas ao vivo.

**Pode:** mostrar de relance o que está realmente ligado (e-mail, calendário, arquivos, código etc.).
**Não pode:** conectar ou desconectar nada por aqui — a lista é um espelho do estado real; ligar/desligar é feito na conexão de cada serviço.

---

## 10. Aba Skills — Organização: por tema e por especialista

Duas visões da mesma lista, com um alternador no topo:

- **Por tema:** as skills agrupadas pela área delas (Finanças, Viagens, Saúde, Compras, Mídia, Negócios, Comunicação, Criação, Casa, Pessoal, Privacidade, Escrita, Trabalho e Conhecimento, Muse e Personalização…), com **chips de filtro** por tema e a contagem de cada um.
- **Por especialista:** as skills agrupadas por **agente especialista** (ver tema 12), mais as que estão soltas.
- **Busca** no topo: filtra ao vivo por nome, descrição e resumo, sem distinguir maiúsculas nem acentos, com a contagem de resultados e botão de limpar.

Cada skill aparece numa **lista compacta recolhida**: nome, **resumo curto em até 2 linhas**, estado e interruptor. Descrição completa, tags e botões só aparecem **ao tocar para expandir** — também dentro dos especialistas. Lista é lista: item recolhido curto, detalhe só ao tocar.

**Pode:** achar qualquer skill em segundos e entender para que ela serve sem abrir o arquivo.
**Não pode:** buscar dentro do conteúdo completo da skill — a busca cobre nome, descrição e resumo.

---

## 11. Aba Skills — Abrir, copiar, editar e criar skills

- **Abrir:** tocar na skill mostra o conteúdo real do arquivo dela.
- **Copiar skill:** botão que copia o conteúdo inteiro para a área de transferência ("Copiado ✓"), para colar onde quiser.
- **Editar (só as suas):** as skills próprias têm editor — salvar **grava no arquivo real** da skill, e ela passa a valer com o texto novo.
- **+ Nova skill:** formulário (nome e conteúdo) **ou envio de um arquivo .md**. A skill nasce de verdade na sua pasta de skills. **Nome repetido é recusado** — nada é sobrescrito sem querer.
- **Skills do sistema:** abrem e copiam, mas **não editam** — a pasta é do Muse, somente leitura.

**Exemplo prático:** criou uma skill errada? Edite o texto e salve; na próxima conversa o assistente já a enxerga corrigida.

**Pode:** gerenciar suas skills sem sair do painel.
**Não pode:** editar nem apagar skills do sistema; nem criar skill com nome já existente.

---

## 12. Aba Skills — Liga/desliga de verdade

- Cada skill **sua** tem um interruptor. **Desligar move a pasta da skill** da pasta ativa para uma pasta de desligadas: o assistente **para de enxergá-la e de usá-la**. **Ligar traz a pasta de volta.** Nada é apagado.
- O cartão da skill desligada fica esmaecido, com o selo **"Desligada"**.
- **Skills do sistema não têm interruptor**: exibem "Sempre ativa", porque a pasta delas não pode ser movida.

**Exemplo prático:** desligou uma skill por engano? É só ligar de novo — o conteúdo volta intacto, como estava.

**Pode:** tirar uma skill de circulação e restaurar quando quiser, sem perda.
**Não pode:** desligar skill do sistema — para essas, o painel apenas informa.

---

## 13. Aba Skills — Especialistas (agentes)

Um **especialista** é um agente temático que reúne as skills da profissão dele: um **Contador** tem as skills de contador; um **Personal Trainer**, as de personal trainer.

- **Criar:** botão de novo especialista, com sugestões de nomes (Contador, Personal Trainer…) ou nome livre.
- **Renomear e excluir:** excluir o especialista **não apaga skill nenhuma** — elas só voltam a ficar soltas (e o estado liga/desliga de cada uma é mantido).
- **Adicionar skills ao especialista**, de dois jeitos:
  - **Compartilhada:** a skill serve a vários especialistas ao mesmo tempo.
  - **Exclusiva:** a skill é só daquele especialista.
- **Regras (valem de verdade, no servidor):**
  - Uma skill **exclusiva** não pode entrar num segundo especialista — o painel recusa e explica.
  - Para tornar exclusiva uma skill hoje compartilhada, antes é preciso tirá-la dos outros especialistas — o painel recusa enquanto ela estiver compartilhada.
- **Interruptor do especialista:** desliga o especialista inteiro de uma vez:
  - As skills **exclusivas** dele desligam junto.
  - Uma skill **compartilhada** só desliga se **nenhum outro especialista ativo** a estiver usando; se outro usa, ela fica ligada.
  - Ligar o especialista religa as skills dele que estavam desligadas por ele.

**Exemplo prático:** o especialista "Programador" reúne as skills de programação. Desligar o "Programador" desliga as exclusivas dele; uma skill de Git compartilhada com outro especialista ativo continua ligada.

**Pode:** organizar e ligar/desligar conjuntos inteiros por área da vida.
**Não pode:** fazer uma skill exclusiva pertencer a dois especialistas, nem desligar skill do sistema via especialista.

---

## 14. Exportar CSV (as três abas)

No **rodapé de cada aba** há o botão **Exportar CSV**, que baixa os dados **daquela aba**:

- **Cota:** as leituras gravadas e a série diária (data, % do dia, % usada, % restante, reset, média, projeção…).
- **Sistema:** as especificações atuais **e todo o histórico** de medições.
- **Skills:** a lista completa — nome, origem, tema, especialista, estado (ativa/desligada/sempre ativa) e resumo.

**Pode:** levar os dados para qualquer planilha ou programa que leia CSV.
**Não pode:** exportar o que não existe — dias sem medição não entram; e o download em si depende do navegador/celular aceitar a baixa do arquivo.

---

## 15. Banco de dados local + Regra dos 30 dias + relatório semanal

O painel guarda tudo no **banco local do próprio Space** (leituras de cota, histórico de especificações, resumos de skills, especialistas) — nasce vazio e só recebe leituras do ambiente de quem instalou. Nenhuma planilha externa é fonte de dados.

- **Regra dos 30 dias:** cartão na aba Skills listando skills próprias ligadas e paradas há mais de 30 dias, cada uma com interruptor, para desligar as esquecidas sem apagar nada.
- **Relatório semanal (opcional):** agendamento do assistente cobrindo **de um reset da cota até o seguinte**, com % da cota usada no ciclo. Dia, hora e canal são de quem instala.

**Pode:** manter histórico permanente dentro do próprio painel.
**Não pode:** importar dados de outra instalação — cada painel mede o seu ambiente.

---

## 16. Resumo final — pode × não pode

| Pode | Não pode |
|---|---|
| Ver a cota semanal em % real, com projeção | Mostrar contagem exata de tokens |
| Ver o consumo dia a dia (mapa e gráfico) | Separar o consumo por tipo de atividade |
| Comparar semana atual × anterior | Prever o futuro — projeção é média do passado |
| Medir disco, CPU, memória e especificações ao vivo | Apagar arquivos ou liberar espaço |
| Guardar histórico de especificações e comparar datas | Restaurar estados anteriores à primeira medição |
| Ver quais integrações estão ligadas (anel neon) | Ligar/desligar integrações pelo painel |
| Buscar, abrir, copiar e editar suas skills | Editar ou apagar skills do sistema |
| Ligar/desligar suas skills (sem apagar nada) | Desligar skills do sistema |
| Criar especialistas com skills compartilhadas/exclusivas | Skill exclusiva em dois especialistas |
| Exportar CSV das três abas | Exportar dias que não tiveram medição |
| Banco local próprio, histórico permanente | Importar dados de outra instalação |

---

*Documentação gerada a partir do comportamento real do aplicativo. Nenhum valor desta documentação é fixo: cota, máquina e skills são medidos ao vivo em cada ambiente.*
