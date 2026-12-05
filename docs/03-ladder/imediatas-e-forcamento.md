# Instruções imediatas e forçamento de E/S

## O que é e quando usar

Dois recursos fogem do funcionamento normal do ciclo de varredura:

- **Instruções imediatas:** interrompem a varredura do programa para atualizar a tabela de imagem de entrada com dados atuais, ou para atualizar um grupo de saídas com os dados da imagem de saída. São planejadas **apenas para dados de E/S de tempo crítico** (PETRUZELLA, 2014).
- **Forçamento:** uma função de controle manual de substituição. Permite ao usuário ligar ou desligar uma entrada ou saída externa pelo teclado do dispositivo de programação, **independentemente do estado do dispositivo de campo** (PETRUZELLA, 2014).

Para entender os dois, é útil rever o [ciclo de varredura](../01-fundamentos/ciclo-de-varredura.md): as entradas são lidas uma vez e as saídas só mudam no fim do ciclo.

## Instruções imediatas

### Por que existem

Uma demora excessiva na varredura do programa principal pode fazer as saídas atuarem mais devagar que o necessário. A atualização crítica de E/S, com instruções de entrada e de saída imediatas, evita essa situação (PETRUZELLA, 2014).

### IIN e IOT no PLC-5

- **IIN (entrada imediata):** instrução de saída que, quando habilitada, atualiza uma palavra de bits da imagem de entrada antes da próxima atualização regular. Para entradas no chassi local, a varredura do programa é interrompida enquanto as entradas do grupo de E/S endereçado são examinadas. O endereço traz só o número do rack e do grupo, sem número de arquivo. O manual manda colocar o degrau da IIN **imediatamente antes** dos degraus que examinam os bits críticos (ROCKWELL AUTOMATION, 1998).
- **IOT (saída imediata):** instrução de saída que, quando habilitada, atualiza um grupo de E/S de saídas antes da próxima atualização normal da imagem de saída. Seu degrau vai **imediatamente depois** dos degraus que controlam os bits críticos de saída (ROCKWELL AUTOMATION, 1998).

Petruzella (2014) descreve o mesmo funcionamento. A IOT é uma versão especial da instrução de energização de saída. A palavra da imagem de saída é atualizada primeiro e depois transferida para a saída do circuito real. A IIN funciona melhor se a instrução do dispositivo crítico estiver no meio ou perto do fim do programa, porque a varredura da E/S já ocorreu naquele ponto. Embora a IIN acelere a atualização dos bits, o tempo da interrupção **aumenta o tempo de varredura total** (PETRUZELLA, 2014).

### IIM e IOM no SLC 500

No SLC 500, as instruções imediatas com máscara, IIM e IOM, permitem escolher quais dos 16 bits são copiados do módulo de entrada ou para o módulo de saída. Por exemplo, uma IIM com máscara `000Fh` deixa passar apenas os quatro bits menos significativos para o registro de entrada (PETRUZELLA, 2014).

### IOT no Logix

Na ajuda do Studio 5000 (versão 38.00), a IOT atualiza imediatamente os dados de saída especificados, que podem ser a tag de saída de um módulo de E/S ou uma *produced tag*. A conexão com o módulo precisa estar aberta para a instrução executar (ROCKWELL AUTOMATION, [s. d.]t). A instrução:

- **substitui o RPI** da conexão de saída e envia dados novos pela conexão, reiniciando o temporizador do RPI (ROCKWELL AUTOMATION, [s. d.]t);
- existe em Ladder e em ST (`IOT (output_tag)`), mas **não em FBD** (ROCKWELL AUTOMATION, [s. d.]t);
- em uma *produced tag*, também envia o gatilho de evento ao controlador consumidor (ROCKWELL AUTOMATION, [s. d.]t);
- não funciona corretamente em sistemas ControlLogix com redundância e não deve ser usada neles (ROCKWELL AUTOMATION, [s. d.]t).

### Bobina imediata no WEG WLP

A bobina imediata do WLP grava a saída digital no momento da execução da instrução, ao contrário da bobina normal, que grava só no fim do ciclo (WEG, 2016). Ela aparece na página de [contatos e bobinas](contatos-e-bobinas.md).

### Exemplo 1: ler e escrever na hora certa (PLC-5)

Um sensor crítico é lido imediatamente antes da lógica que o examina, e a saída resultante é atualizada logo depois. Os endereços são fictícios, e o diagrama é original.

```text
 |   (sempre verdadeiro)                          IIN       |
 +--------------------------------------------( 01 )-------+   rack 0, grupo 1
 |   I:001/03                                     O:002/05  |
 +----] [---------------------------------------( )--------+
 |   (sempre verdadeiro)                          IOT       |
 +--------------------------------------------( 02 )-------+   rack 0, grupo 2
```

A IIN vem imediatamente antes do degrau que examina `I:001/03`, e a IOT vem imediatamente depois do degrau que energiza `O:002/05`, como o manual recomenda (ROCKWELL AUTOMATION, 1998).

## Forçamento de E/S

### Para que serve

O forçamento permite que a máquina ou o processo continue funcionando até que a falha no dispositivo externo seja reparada. Também serve na preparação de partida e na verificação de defeitos, para estimular partes do programa que ainda não foram implementadas (PETRUZELLA, 2014).

Segundo Bolton (2015), o forçamento sobrescreve a condição de uma entrada ou saída, o que permite testar a operação das E/S e se elas estão corretamente ligadas ao CLP. Hanssen (2015) observa que a execução controlada do programa, combinada com o forçamento de variáveis a valores e estados desejados, facilita encontrar erros de lógica.

### Forçar entrada e forçar saída são coisas diferentes

| | Forçar uma entrada | Forçar uma saída |
|---|--------------------|------------------|
| **O que muda** | O bit da tabela de imagem de entrada (PETRUZELLA, 2014). | Apenas o terminal de saída (PETRUZELLA, 2014). |
| **Efeito no programa** | Afeta todas as partes do programa que usam esse bit. O processador ignora o estado real da chave e executa como se ela estivesse no estado forçado (PETRUZELLA, 2014). | Os bits da imagem de saída não são afetados, então o programa **não** é afetado. A saída física ignora a lógica (PETRUZELLA, 2014). |
| **Quando ocorre** | Logo após a varredura da entrada (PETRUZELLA, 2014). | Pouco antes da atualização da imagem de saída (PETRUZELLA, 2014). |

No Logix, forçar uma entrada **substitui o valor recebido pelo controlador**, sem afetar o valor visto por outros controladores que monitoram o mesmo módulo. Forçar uma saída substitui a lógica do módulo de saída físico, e outros controladores em modo apenas de escuta enxergam o valor forçado. Os forçamentos só podem ser habilitados ou desabilitados **em nível de controlador**, e não por módulo, tag ou elemento (ROCKWELL AUTOMATION, [s. d.]s).

### Forçamento em outras plataformas

- **Schneider M241:** o controlador permite forçar o estado de **saídas** selecionadas, para testes, comissionamento e manutenção. Só é possível com o controlador conectado ao software, com o comando *Force values* no menu *Debug*. O forçamento substitui todos os outros comandos da saída, independentemente da tarefa em execução. A saída forçada precisa estar em uma tarefa que esteja sendo executada, e um ciclo de energia **apaga** os forçamentos de saída (SCHNEIDER ELECTRIC, 2018).
- **Siemens S7-1200:** o forçamento é feito pela tabela de forçamento no menu *Watch and Force* (BOLTON, 2015). No programa de segurança, o guideline informa que **não é possível forçar F-I/O** (SIEMENS, 2018).
- **Mitsubishi FX:** há uma função de E/S forçada acionada pelas teclas do equipamento (BOLTON, 2015).
- **WEG WLP:** a janela de forçamento de entradas e saídas está disponível apenas para SoftPLC CFW-11, PLC11-01 e PLC11-02 (WEG, 2016).

### Exemplo 2: diagnóstico de uma saída que não liga

O programa indica que a saída está ligada, mas o dispositivo de saída não liga. O guia de verificação de defeitos de Petruzella (2014) manda **forçar a saída a ligar**. Se ela não for forçada a ligar, o circuito de saída está danificado. Se for forçada a ligar, o defeito está na lógica ou na programação, e convém conferir a duplicidade de endereços de saída e o comportamento de sub-rotinas, em que as saídas ficam no último estado quando a sub-rotina não executa (PETRUZELLA, 2014).

!!! danger "Forçar exige cuidado"
    O forçamento, se usado incorretamente, pode ferir operadores e danificar equipamentos. Deve ser usado apenas por profissionais que conheçam completamente o circuito e o processo. Em equipamento rotativo, o comando pode ser extremamente perigoso: um motor desenergizado para manutenção pode ser ligado de repente por alguém que o force. Por isso é exigido um relé mestre de controle do rack de E/S, que permite retirar fisicamente a alimentação (PETRUZELLA, 2014). A maioria dos terminais de programação e CPUs indica visualmente que há forçamento ativo (PETRUZELLA, 2014). Os circuitos de emergência devem ficar fora do controlador (PETRUZELLA, 2014).

## Equivalências entre plataformas

| Função | IEC 61131-3 | Rockwell PLC-5 | Rockwell Logix | WEG WLP |
|--------|-------------|----------------|----------------|---------|
| Atualizar entradas na hora | Não consultado | `IIN` | Não consultado | Não encontrado |
| Atualizar saídas na hora | Não consultado | `IOT` | `IOT` | Bobina imediata |
| Imediata com máscara | Não consultado | Não consultado (no SLC 500: `IIM`, `IOM`) | Não consultado | Não encontrado |
| Forçar entradas e saídas | Não consultado | Não consultado (no SLC 500, pelo dispositivo de programação) | Pelo comando *Force* | Janela *Force Inputs/Outputs*, em alguns hardwares |

Fontes: PLC-5 e SLC 500 (ROCKWELL AUTOMATION, 1998; PETRUZELLA, 2014); Logix (ROCKWELL AUTOMATION, [s. d.]s; ROCKWELL AUTOMATION, [s. d.]t); WLP (WEG, 2016). **Siemens e Schneider:** ver [equivalências](siemens-e-schneider.md). As fontes encontradas sobre acesso direto à periferia nos CLPs da Siemens eram páginas de terceiros, sem fonte oficial verificável, e foram descartadas.

## Atualizações e comparação com versões mais recentes

Consulta em 21 nov. 2026.

| Fonte citada | Versão mais recente encontrada | Mudança relevante ou observação |
|--------------|--------------------------------|---------------------------------|
| Rockwell, manual do PLC-5 (1998) | Ajuda do Studio 5000 Logix Designer, versão 38.00 (ROCKWELL AUTOMATION, [s. d.]s; ROCKWELL AUTOMATION, [s. d.]t). | A IOT deixou de atualizar um grupo de E/S por rack e grupo e passou a agir sobre a **conexão** do módulo, substituindo o RPI. Ela não existe em FBD e não deve ser usada em ControlLogix redundante. No Logix, o forçamento é aplicado a membros de tags de E/S, com habilitação em nível de controlador (ROCKWELL AUTOMATION, [s. d.]s; ROCKWELL AUTOMATION, [s. d.]t). |
| Schneider, Programming Guide EIO0000001432.07 (03/2018) | EIO0000003059, versão 10, de 1 abr. 2026 (SCHNEIDER ELECTRIC, 2026). | Não abri o PDF da versão 10. Confira se o comportamento do forçamento de saídas continua o mesmo. |
| WEG, WLP V10.00 (06/2016) | Não encontrei manual do WLP posterior. | Nenhuma mudança verificada (WEG, 2016). |
| Siemens, Programming Guideline V1.6 (12/2018) | Não encontrei versão posterior do guideline. | Confira na ajuda do TIA Portal em uso. |
| Bolton (2015), Hanssen (2015) e Petruzella (2014) | Bolton: 6ª edição é a mais recente segundo a Elsevier (ELSEVIER, 2015). | Não verifiquei edições posteriores de Hanssen e Petruzella. |

## Erros comuns

- Usar IIN e IOT em excesso. Cada uma interrompe a varredura e aumenta o tempo total (PETRUZELLA, 2014).
- Colocar a IIN longe dos degraus que examinam o bit crítico, ou a IOT longe dos degraus que o controlam (ROCKWELL AUTOMATION, 1998).
- Usar IOT em ControlLogix redundante, ou com a conexão do módulo fechada (ROCKWELL AUTOMATION, [s. d.]t).
- Confundir forçar uma entrada com forçar uma saída. A primeira afeta todo o programa, e a segunda só o terminal físico (PETRUZELLA, 2014).
- Forçar uma saída em uma tarefa que não está executando. No M241, o forçamento não tem efeito até a tarefa executar (SCHNEIDER ELECTRIC, 2018).
- Esquecer um forçamento ativo. No M241, ao sair do software é possível manter os forçamentos, que continuam até um novo download ou um comando de reset (SCHNEIDER ELECTRIC, 2018). No Logix, a barra *Online* indica que existem forçamentos (ROCKWELL AUTOMATION, [s. d.]s).
- Forçar em máquina com equipamento rotativo sem o relé mestre de controle do rack de E/S (PETRUZELLA, 2014).
- Tentar forçar F-I/O em um programa de segurança Siemens (SIEMENS, 2018).
- Tratar o forçamento como solução definitiva. Ele serve para continuar operando até a falha ser reparada, e para testes (PETRUZELLA, 2014).

## Exercícios

1. A entrada `I:1/3` está forçada a ligar, mas a chave física está desligada. O que o programa enxerga?

    ??? note "Resposta"
        O programa executa como se a chave estivesse fechada, porque o processador ignora o estado real e usa o estado forçado (PETRUZELLA, 2014).

2. A saída `O:2/5` é forçada a ligar, mas a lógica do programa a mantém desligada. O que acontece com o bit da imagem de saída e com o programa?

    ??? note "Resposta"
        O terminal físico liga, mas o bit da imagem de saída não é afetado, então o programa não é afetado (PETRUZELLA, 2014).

3. Uma IIM tem máscara `000Fh`. Quais bits da palavra de entrada chegam ao registro?

    ??? note "Resposta"
        Os quatro bits menos significativos (PETRUZELLA, 2014).

4. No M241, uma saída forçada fica em uma tarefa por evento que ainda não executou. Qual é o efeito?

    ??? note "Resposta"
        Nenhum, até que a tarefa atrasada execute, quando o forçamento passa a valer (SCHNEIDER ELECTRIC, 2018).

5. A saída não liga embora o programa indique que ela está ligada. Descreva o uso do forçamento no diagnóstico.

    ??? note "Resposta"
        Force a saída a ligar. Se ela não ligar, o circuito de saída está danificado. Se ligar, o defeito está na lógica ou na programação (PETRUZELLA, 2014).

!!! note "Status de validação"
    Esta página não traz código executável. O diagrama do Exemplo 1 é original e ilustrativo, com endereços fictícios.

Fontes: ver [Referências](../99-referencias/index.md).
