# Arquitetura de um CLP

## O que é e quando usar

Um controlador lógico programável (CLP) é um controlador especial, baseado em microprocessador, que usa uma memória programável para guardar instruções e executar funções como lógica, sequenciamento, temporização, contagem e aritmética, para controlar máquinas e processos. Foi projetado para ser operado por engenheiros com conhecimento limitado de computação (BOLTON, 2015). Os dispositivos de entrada, como chaves e sensores, e os de saída, como motores e válvulas, são ligados ao CLP. O programa é guardado na memória, e o controlador monitora as entradas e atua nas saídas segundo esse programa (BOLTON, 2015).

A grande vantagem é que o mesmo controlador básico serve a sistemas de controle muito diferentes. Para mudar a regra de controle, basta trocar o conjunto de instruções, sem refazer a fiação (BOLTON, 2015).

Entender a arquitetura é o primeiro passo para ler uma folha de dados, dimensionar um sistema e depurar uma falha.

## Componentes

Um sistema CLP tem, tipicamente, unidade de processamento, memória, fonte de alimentação, seção de interface de entrada e saída, interface de comunicação e dispositivo de programação (BOLTON, 2015). Petruzella (2014) agrupa as partes em CPU, seção de E/S, fonte de alimentação e dispositivo de programação.

| Componente | Função |
|------------|--------|
| **CPU** | Interpreta os sinais de entrada e executa as ações de controle segundo o programa guardado na memória, enviando as decisões como sinais às saídas (BOLTON, 2015). É o "cérebro" do CLP e, em geral, faz parte do bloco físico que contém a memória, as portas de comunicação, as luzes de estado e, às vezes, a fonte (PETRUZELLA, 2014; HANSSEN, 2015). |
| **Memória** | A ROM guarda de forma permanente o sistema operacional e os dados de sistema. Para poder atualizá-lo, usa-se uma EPROM. A RAM guarda os programas, por ser rápida, e também os valores de E/S e os estados de temporizadores e contadores durante a execução. Como a RAM perde o conteúdo sem energia, os CLPs têm bateria, e alguns guardam o programa em EPROM (HANSSEN, 2015). Muitos aceitam um cartão de memória extra, como um cartão SD (HANSSEN, 2015). |
| **Fonte de alimentação** | Converte a tensão alternada da rede na tensão contínua baixa que a CPU e os circuitos dos módulos de E/S exigem (BOLTON, 2015). A eletrônica interna opera em 5 V, e os fabricantes oferecem fontes de 220 V CA, 120 V CA e 24 V CC. A fonte costuma ser um módulo substituível e muitas vezes tem uma saída de 24 V para alimentar sensores (HANSSEN, 2015). |
| **Seção de E/S** | É o contato do CLP com o mundo externo. Cada entrada e saída tem um endereço único, usável no programa, e os módulos fazem o isolamento elétrico (HANSSEN, 2015). Ver [entradas e saídas](entradas-e-saidas.md). |
| **Comunicação** | Reúne um ou mais protocolos. Todo CLP tem conexão para um cabo de programação, e muitos têm conexão para painel de operador, impressora ou rede. Exemplos de barramentos citados: AS-i, PROFIBUS, Modbus e CANbus, com tendência crescente ao uso de Ethernet (HANSSEN, 2015). |
| **Dispositivo de programação** | Usado para inserir o programa na memória. Hoje, em geral, é um PC comum com uma ferramenta própria para o tipo de CLP (HANSSEN, 2015). |

### Barramentos internos

As unidades se ligam por barramentos, que são conjuntos de fios nos quais a informação trafega em binário. Um CLP típico tem quatro: o de **dados**, entre CPU, memória e E/S; o de **endereços**, que leva os endereços de memória lidos ou escritos; o de **controle**, que sincroniza e controla o tráfego; e o de **sistema**, usado na comunicação de E/S. Com 16 linhas de endereço, é possível formar 65.536 endereços diferentes (HANSSEN, 2015).

## Formas construtivas

Há dois modos de incorporar as E/S em um CLP: **fixas** e **moduladas**. A E/S fixa é típica de CLPs de menor porte e vem no equipamento, sem unidades removíveis. O processador e a E/S são montados juntos, com um número fixo de conexões. A vantagem principal é o baixo custo, e a desvantagem é a falta de flexibilidade, porque a quantidade e os tipos de entrada são ditados pela unidade. O número de pontos costuma poder ser ampliado com unidades de E/S fixas adicionais (PETRUZELLA, 2014).

Em um CLP **modular**, todas as entradas e saídas ficam em blocos ou módulos, projetados para receber e transmitir vários tipos de sinal: digitais, analógicos, termopares, codificadores e outros, além de módulos para fins especiais (HANSSEN, 2015). Um rack pode reunir, da esquerda para a direita, o controlador, a fonte, os módulos de E/S e módulos finais que terminam o barramento interno de comunicação (HANSSEN, 2015).

### Exemplos de plataformas

- **Siemens S7-1200:** a CPU reúne, em um invólucro compacto, microprocessador, fonte integrada, circuitos de entrada e saída, PROFINET, contadores de alta velocidade e controle de movimento básico. Módulos adicionais permitem outras redes e protocolos, como PROFIBUS, RS485 e Modbus (SIEMENS, 2024c, seção 2.1).
- **Siemens S7-1500 e ET 200MP:** descritos em manual de sistema próprio, com modos de operação e imagem de processo (SIEMENS, 2026).
- **Schneider Modicon M241:** controlador programado no EcoStruxure Machine Expert, com estados de operação descritos adiante (SCHNEIDER ELECTRIC, 2018).

## Modos de operação

Todo CLP alterna entre estados em que executa ou não o programa. Os nomes mudam, mas a ideia é a mesma: parado, em partida e em execução.

| Plataforma | Estados e comportamento |
|------------|-------------------------|
| **Siemens S7-1200** | A CPU tem os modos **STOP**, **STARTUP** e **RUN**, indicados por LEDs. Em STOP, ela atende pedidos de comunicação e faz autodiagnóstico, **não executa o programa** e não atualiza a imagem de processo, e um projeto pode ser carregado. Na partida, copia as entradas físicas para a memória I, inicializa a imagem de saída Q (com zero, o último valor ou um valor substituto configurado), inicializa a memória M e os blocos de dados não retentivos e executa os OBs de partida. Em RUN, escreve a memória Q nas saídas, lê as entradas, executa os OBs cíclicos, faz autodiagnóstico e trata interrupções e comunicação (SIEMENS, 2024c, seção 6.1). |
| **Siemens S7-1500** | Há transições entre POWER ON, STARTUP, RUN e STOP. Na partida, a CPU limpa a memória não retentiva e restaura os blocos de dados não retentivos aos valores iniciais, e preserva a memória retentiva e os 500 registros mais recentes do buffer de diagnóstico (SIEMENS, 2026, seção 14.5). |
| **Schneider M241** | Os estados incluem **BOOTING**, **INVALID_OS**, **EMPTY**, **RUNNING**, **STOPPED** e **HALT**, além de variantes com erro externo. Em HALT, o controlador interrompeu a execução da aplicação, e para sair é preciso um comando de reset, um novo download ou um ciclo de energia. Depois de um download, o padrão é entrar em STOPPED. O modo de partida é definido nas configurações do controlador (SCHNEIDER ELECTRIC, 2018, cap. 7). |

Em uma queda de energia, o M241 continua em RUNNING por pelo menos 4 ms antes de desligar. O ciclo de energia apaga os forçamentos de saída (SCHNEIDER ELECTRIC, 2018, cap. 7).

## Como o ciclo se encaixa

Os componentes acima trabalham de acordo com o [ciclo de varredura](ciclo-de-varredura.md): leitura das entradas, execução do programa e atualização das saídas. Segundo Petruzella (2014), a CPU lê o estado das entradas, executa o programa, faz o diagnóstico interno e as tarefas de comunicação e, em seguida, atualiza as saídas.

## Atualizações e comparação com versões mais recentes

Consulta em 21 nov. 2026.

| Fonte citada | Versão mais recente encontrada | Observação |
|--------------|--------------------------------|------------|
| Bolton, 6ª edição (2015) | A 6ª edição é a mais recente segundo a Elsevier (ELSEVIER, 2015). | Nenhuma mudança verificada. |
| Siemens, manual do S7-1200 V4.7 (12/2024) | Não encontrei versão posterior além da ajuda V21 do TIA Portal. | Não comparei com a V21. |
| Siemens, manual do S7-1500 (11/2026) | É a versão enviada. | |
| Schneider, guia do M241 (03/2018) | EIO0000003059, versão 10, de 1 abr. 2026 (SCHNEIDER ELECTRIC, 2026). | Não abri o PDF da versão 10, então não sei se os estados mudaram. |
| Hanssen (2015) e Petruzella (2014) | Não verifiquei edições posteriores. | |

## Erros comuns

- Achar que a memória RAM guarda o programa sem proteção. Sem energia, ela perde o conteúdo, e por isso os CLPs têm bateria ou memória não volátil (HANSSEN, 2015).
- Comprar um CLP de E/S fixa sem prever a expansão. A quantidade e os tipos de entrada são ditados pela unidade (PETRUZELLA, 2014).
- Supor que o controlador volta sozinho de HALT. No M241 é preciso um reset, um download ou um ciclo de energia (SCHNEIDER ELECTRIC, 2018).
- Esquecer que, em STOP, o S7-1200 não atualiza a imagem de processo (SIEMENS, 2024c, seção 6.1).

## Exercícios

1. Quantos endereços diferentes um barramento de endereços de 16 linhas pode formar?

    ??? note "Resposta"
        2^16 = 65.536 (HANSSEN, 2015).

2. Por que a ROM de um CLP costuma ser implementada com EPROM?

    ??? note "Resposta"
        Porque a informação de uma ROM não pode ser apagada, e a EPROM permite atualizar o sistema operacional (HANSSEN, 2015).

3. Um M241 está em HALT. Cite as três formas de sair desse estado.

    ??? note "Resposta"
        Um comando de reset (*Reset Warm*, *Reset Cold* ou *Reset Origin*), um novo download da aplicação ou um ciclo de energia (SCHNEIDER ELECTRIC, 2018).

4. Qual é a diferença de flexibilidade entre E/S fixa e modular?

    ??? note "Resposta"
        Na E/S fixa, a quantidade e os tipos de entrada são ditados pela unidade, e na modular há módulos para vários tipos de sinal (PETRUZELLA, 2014; HANSSEN, 2015).

!!! note "Status de validação"
    Esta página não traz código. As afirmações de comportamento estão ligadas a uma fonte.

Fontes: ver [Referências](../99-referencias/index.md).
