# Siemens e Schneider: equivalências

Esta página fecha as linhas "a completar" das tabelas do capítulo. Ela reúne o que foi **comprovado em fontes oficiais** sobre os dois fabricantes e diz o que ficou sem verificação.

## Escopo e fontes

- **Siemens S7-1200:** coleção de manuais do S7-1200, versão V20, publicada em 11/2024 (SIEMENS, 2024b). O índice do manual lista as instruções disponíveis e foi usado para confirmar **nomes e existência** das instruções. Comportamentos só entram na página quando constam em texto oficial.
- **Siemens, programas de segurança:** a ajuda de instruções do STEP 7 Safety V20, de 10/2024 (SIEMENS, 2024a), e o Programming Guideline V1.6, de 12/2018 (SIEMENS, 2018).
- **Schneider Modicon M241:** a ajuda do EcoStruxure Machine Expert (versões 2.1 e 2.2) e o guia de programação de 2018 (SCHNEIDER ELECTRIC, 2018).
- **S7-1500:** não foi verificado em manual próprio. Onde a Siemens diz que uma instrução vale para S7-1200 e S7-1500, a página registra isso.

As fontes encontradas sobre acesso direto à periferia (`:P`) e sobre o forçamento nos CLPs da Siemens, além dessas, eram páginas de terceiros ou cópias não oficiais de manuais, sem autoria verificável, e foram descartadas.

## Instruções equivalentes

| Função | Siemens S7-1200 (TIA Portal V20) | Schneider Modicon M241 (Machine Expert) |
|--------|----------------------------------|------------------------------------------|
| Contatos, bobinas, Set e Reset | Seção *Bit logic operations*, com *Set and reset instructions* (SIEMENS, 2024b). | Operadores da linguagem LD. Não consultado em fonte da Schneider. |
| Detecção de borda | *Positive and negative edge instructions* (SIEMENS, 2024b). | Blocos `R_TRIG` e `F_TRIG` da biblioteca Standard (SCHNEIDER ELECTRIC, 2019; SCHNEIDER ELECTRIC, 2022). |
| Biestáveis | `RS` (SIEMENS, 2024a). | `RS` e `SR` da biblioteca Standard (SCHNEIDER ELECTRIC, 2019). |
| Temporizadores | `TP`, `TON`, `TOF` e `TONR` (SIEMENS, 2024b). | `TON`, `TOF` e `TP` da biblioteca Standard (SCHNEIDER ELECTRIC, 2019; SCHNEIDER ELECTRIC, 2022). |
| Contadores | *Counter instructions (IEC counters)* (SIEMENS, 2024b). | `CTU`, `CTD` e `CTUD` da biblioteca Standard (SCHNEIDER ELECTRIC, 2019). Contagem em entradas rápidas: biblioteca M241 HSC (SCHNEIDER ELECTRIC, [s. d.]c). |
| Comparação | *Compare values*, `IN_Range`, `OUT_Range`, `OK` e `NOT_OK` (SIEMENS, 2024b). | Não consultado. |
| Matemática | `CALCULATE`, adição, subtração, multiplicação e divisão, `MOD`, `NEG`, `INC`, `DEC`, `ABS`, `MIN`, `MAX`, `LIMIT` e funções exponenciais, logarítmicas e trigonométricas (SIEMENS, 2024b). | Não consultado. |
| Transferência | `MOVE`, `MOVE_BLK`, `UMOVE_BLK`, `FILL_BLK`, `UFILL_BLK` e `SWAP` (SIEMENS, 2024b). | Não consultado. |
| Conversão | `CONV`, `ROUND`, `TRUNC`, `CEIL`, `FLOOR`, `SCALE_X` e `NORM_X` (SIEMENS, 2024b). | Não consultado. |
| Saltos e retorno | `JMP`, `JMPN`, rótulo, `JMP_LIST`, `SWITCH`, `RET`, `RE_TRIGR` e `STP` (SIEMENS, 2024b). | Não consultado. |
| Reutilização de código | Blocos `FC`, `FB` e `DB`, chamados dentro do programa (SIEMENS, 2024b). | Não consultado. |
| Lógica de palavra | `AND`, `OR`, `XOR`, `INV`, `DECO`, `ENCO`, `SEL`, `MUX` e `DEMUX` (SIEMENS, 2024b). | Não consultado. |
| Deslocamento e rotação | `SHR`, `SHL`, `ROR` e `ROL` (SIEMENS, 2024b). | Não consultado. |
| `EN` e `ENO` | Seção *EN and ENO for LAD, FBD and SCL* (SIEMENS, 2024b). | Não consultado. |
| Forçamento | *Watch tables and force tables* (SIEMENS, 2024b). Em F-I/O, não é possível forçar (SIEMENS, 2018). | Forçamento de saídas pelo comando *Force values* (SCHNEIDER ELECTRIC, 2018). |

## O que está comprovado além dos nomes

### Temporizadores da Siemens

O manual do S7-1200 define os temporizadores IEC como `TP` (pulso), `TON` (retardo na energização), `TOF` (retardo na desenergização) e `TONR` (acumulador de tempo) (SIEMENS, 2024b). Quando o temporizador parte por uma mudança de borda na entrada, o valor do temporizador interno da CPU, que roda continuamente, é copiado para o membro `START` da estrutura do bloco de dados do temporizador. O tempo decorrido é obtido subtraindo esse valor inicial do valor atual do temporizador interno (SIEMENS, 2024b).

Cada chamada precisa de uma **instância de dados**. O guideline da Siemens recomenda usar temporizadores e contadores IEC como multi-instâncias (SIEMENS, 2018). Ver [temporizadores](temporizadores.md).

### O nome do biestável engana: RS na Siemens e na norma

Na ajuda da Siemens, o `RS` (*reset/set flip-flop*) tem as entradas `R` e `S1`, e a entrada **`S1` domina `R`**: com as duas em 1, o operando é ligado (SIEMENS, 2024a). Na norma e em Hanssen, o bloco `RS` tem **dominância de reset**, e o `SR` tem dominância de set (HANSSEN, 2015). Portanto, o mesmo nome tem prioridade oposta nas duas fontes. Confira a dominância na documentação da plataforma antes de usar um biestável.

### Bibliotecas do M241

Ao selecionar um Modicon M241, o Machine Expert carrega automaticamente a biblioteca `Standard`, que traz as funções e blocos de função da IEC 61131-3 (SCHNEIDER ELECTRIC, [s. d.]c). Na ajuda da versão 2.1, a biblioteca (versão 3.5.15.0, gerada em 24 jul. 2019) lista os biestáveis `RS` e `SR`, os contadores `CTD`, `CTU` e `CTUD`, os temporizadores `TOF`, `TON` e `TP`, os gatilhos `F_TRIG` e `R_TRIG`, o relógio `RTC` e funções de texto (SCHNEIDER ELECTRIC, 2019). A ajuda da versão 2.2, gerada em 1 abr. 2022, lista `CTU`, `CTUD`, `TOF`, `TON`, `TP`, `F_TRIG`, `R_TRIG` e `RTC` (SCHNEIDER ELECTRIC, 2022).

Para contagem em entradas rápidas existe a biblioteca **M241 HSC**. O bloco `HSCMain_M241` faz contagem crescente e decrescente, frequencímetro, limiares, eventos, medição de período e fase dupla (SCHNEIDER ELECTRIC, [s. d.]d). Forçar as saídas lógicas desse bloco é permitido, mas **não tem efeito nas saídas de hardware enquanto a função está ativa** (SCHNEIDER ELECTRIC, [s. d.]d).

### Execução, tarefas e forçamento no M241

As tarefas, o *watchdog* e o forçamento de saídas do M241 estão nas páginas [ciclo de varredura](../01-fundamentos/ciclo-de-varredura.md) e [instruções imediatas e forçamento](imediatas-e-forcamento.md) (SCHNEIDER ELECTRIC, 2018).

## O que ficou sem verificação

- **Comportamento das instruções da Siemens**, exceto temporizadores e `RS`: confirmei apenas os nomes, pelo índice do manual. Falta ler as páginas de cada instrução.
- **Acesso direto à periferia da Siemens:** o índice do manual lista as seções *Processing the scan cycle in RUN mode* e *Addressing the local and expansion I/O*, que devem trazer o assunto (SIEMENS, 2024b). Não consegui abrir o texto delas.
- **Operadores do M241:** comparação, matemática, transferência, saltos e deslocamento são operadores do CODESYS. Não encontrei um texto da Schneider que os documente no mesmo nível da biblioteca Standard.
- **S7-1500:** sem manual próprio consultado.

## Atualizações e comparação com versões mais recentes

Consulta em 21 nov. 2026.

| Fonte | Versão mais recente encontrada | Observação |
|-------|--------------------------------|------------|
| Siemens, manual do S7-1200 V20 (11/2024) | A Siemens já publica ajuda do TIA Portal V21. | Não comparei com a V21. |
| Siemens, Programming Guideline V1.6 (12/2018) | Não encontrei versão posterior. | |
| Schneider, biblioteca Standard (ajuda 2.1, 2019) | A ajuda 2.2 traz a biblioteca gerada em 1 abr. 2022 (SCHNEIDER ELECTRIC, 2022). | Os blocos que o trecho da versão 2.2 mostra (`CTU`, `CTUD`, `TOF`, `TON`, `TP`, `F_TRIG`, `R_TRIG` e `RTC`) coincidem com a versão 2.1. O trecho que consultei não mostra o início da lista, então os biestáveis e o `CTD` não foram conferidos na 2.2. |
| Schneider, Programming Guide EIO0000001432.07 (03/2018) | EIO0000003059, versão 10, de 1 abr. 2026 (SCHNEIDER ELECTRIC, 2026). | Não abri o PDF da versão 10. |

!!! note "Status de validação"
    Esta página não traz código. As afirmações de comportamento estão ligadas a uma fonte, e o que não pôde ser confirmado está marcado como "não consultado".

Fontes: ver [Referências](../99-referencias/index.md).
