# Siemens e Schneider: equivalências

Esta página reúne o que foi **comprovado nos manuais** sobre os dois fabricantes, para completar as tabelas do capítulo. Cada afirmação traz a fonte e a seção.

## Escopo e fontes

- **Siemens S7-1200:** manual do sistema, V4.7, 12/2024, A5E02486680-AQ (SIEMENS, 2024c). É o manual que traz o conjunto de instruções, o forçamento e o acesso à periferia.
- **Siemens S7-1500:** manual do sistema do S7-1500 e do ET 200MP, 11/2026, A5E03461182-AP (SIEMENS, 2026). É um manual de sistema, sem a lista de instruções. Serve para imagem de processo, acesso direto à E/S e monitoração do ciclo.
- **Siemens, programas de segurança:** ajuda do STEP 7 Safety V20, 10/2024 (SIEMENS, 2024a; SIEMENS, 2024b), e o Programming Guideline V1.6, 12/2018 (SIEMENS, 2018).
- **Schneider Modicon M241:** guia de programação do EcoStruxure Machine Expert, EIO0000002854, 12/2019 (SCHNEIDER ELECTRIC, 2019b), a ajuda das bibliotecas (SCHNEIDER ELECTRIC, 2019a; SCHNEIDER ELECTRIC, 2022) e o guia do M241 de 2018 (SCHNEIDER ELECTRIC, 2018).

O guia de 2019 é da versão 1.2 do Machine Expert, e a ajuda mais recente que encontrei é a da versão 2.2. As diferenças entre as duas não foram comparadas.

## Instruções equivalentes

| Função | Siemens S7-1200 | Schneider M241 (Machine Expert) |
|--------|-----------------|---------------------------------|
| Contatos e bobinas | Contatos NA e NF, bobina e bobina invertida (SIEMENS, 2024c, seção 9.1.1). | Contato e contato negado, bobina e bobina negada. As bobinas só podem ficar em paralelo (SCHNEIDER ELECTRIC, 2019b, p. 360-361). |
| Set e Reset | Bobinas `S` e `R`, `SET_BF`, `RESET_BF`, `RS` e `SR` (SIEMENS, 2024c, seção 9.1.2). | Bobinas Set e Reset. O valor não pode ser sobrescrito nessa posição enquanto a aplicação roda (SCHNEIDER ELECTRIC, 2019b, p. 355-356). |
| Bordas | Contatos `P` e `N`, bobinas `P` e `N` e blocos de borda (SIEMENS, 2024c, seção 9.1.3). | Contatos de borda de subida e de descida no menu LD (SCHNEIDER ELECTRIC, 2019b, p. 360) e blocos `R_TRIG` e `F_TRIG` (SCHNEIDER ELECTRIC, 2019a). |
| Temporizadores | `TP`, `TON`, `TOF` e `TONR`, com bobinas `PT` e `RT` (SIEMENS, 2024c, seção 9.2). | `TON`, `TOF` e `TP` (SCHNEIDER ELECTRIC, 2019a). |
| Contadores | `CTU`, `CTD` e `CTUD` (SIEMENS, 2024c, seção 9.3). | `CTU`, `CTD` e `CTUD` (SCHNEIDER ELECTRIC, 2019a). Entradas rápidas: biblioteca HSC (SCHNEIDER ELECTRIC, [s. d.]d). |
| Comparação | Relações `=`, `<>`, `>=`, `<=`, `>` e `<`, mais `IN_Range`, `OUT_Range`, `OK` e `NOT_OK` (SIEMENS, 2024c, seção 9.4). | Operadores `GT`, `LT`, `LE`, `GE`, `EQ` e `NE` (SCHNEIDER ELECTRIC, 2019b, cap. de operadores). |
| Matemática | `CALCULATE`, `ADD`, `SUB`, `MUL`, `DIV` e `MOD` (SIEMENS, 2024c, seção 9.5). | `ADD`, `SUB`, `MUL`, `DIV` e `MOD` (SCHNEIDER ELECTRIC, 2019b, cap. de operadores). |
| Transferência | `MOVE`, `MOVE_BLK`, `UMOVE_BLK`, `FILL_BLK` e `UFILL_BLK` (SIEMENS, 2024c, seção 9.6). | `MOVE`, que equivale a uma atribuição (SCHNEIDER ELECTRIC, 2019b, p. 806). |
| Conversão | `CONV`, `ROUND` e `TRUNC`, com tipos `BCD16` e `BCD32` (SIEMENS, 2024c, seção 9.7). | `REAL_TO`, `LREAL_TO`, `TRUNC` e `TRUNC_INT` (SCHNEIDER ELECTRIC, 2019b, p. 846 e 854). |
| Saltos e retorno | `JMP`, `JMPN`, rótulo, `JMP_LIST`, `SWITCH`, `RET` e `RE_TRIGR` (SIEMENS, 2024c, seção 9.8). | Salto, rótulo e `RETURN` nas redes FBD, LD e IL (SCHNEIDER ELECTRIC, 2019b, p. 344-347). |
| `EN` e `ENO` | Seção 8.5.4 (SIEMENS, 2024c). | Elemento `Execute`, um bloco com `EN` e `ENO` que recebe código ST (SCHNEIDER ELECTRIC, 2019b, p. 357). |
| Deslocamento e rotação | `SHR`, `SHL`, `ROR` e `ROL` (SIEMENS, 2024c, seção 9.10). | `SHL`, `SHR`, `ROL` e `ROR` (SCHNEIDER ELECTRIC, 2019b, p. 814). |
| Sequenciador, FIFO e registrador de bits | Não encontrei no manual do S7-1200. | Biblioteca `TwidoEmulationSupport`: `FB_FiFo`, `FB_LiFo`, `FB_Drum` e `FB_ShiftBitRegister` (SCHNEIDER ELECTRIC, 2019b, capítulo de conversão de projetos). |
| Leitura e escrita imediata | Sufixo `:P` (SIEMENS, 2024c, seção 9.1.1). | `GetImmediateFastInput` e `PhysicalWriteFastOutputs`, só para E/S rápidas (SCHNEIDER ELECTRIC, 2019b, capítulo de conversão de projetos). |
| Forçamento | Tabela de forçamento, sobre endereços `I_:P` e `Q_:P` (SIEMENS, 2024c, seção 15.17). | Forçamento de saídas pelo comando *Force values* (SCHNEIDER ELECTRIC, 2018) e variáveis implícitas de forçamento para E/S mapeadas (SCHNEIDER ELECTRIC, 2019b, p. 170). |

## Diferenças comprovadas

### Biestáveis: o nome engana

No manual do S7-1200, o `RS` tem **dominância de set**: com `S1` e `R` ativos ao mesmo tempo, a saída fica em 1. O `SR` tem dominância de reset (SIEMENS, 2024c, seção 9.1.2; SIEMENS, 2024b). Na norma e em Hanssen, é o contrário: o `RS` domina por reset e o `SR` por set (HANSSEN, 2015). O mesmo nome tem prioridade oposta, então confira a dominância antes de usar o bloco.

### Temporizadores

Cada temporizador usa uma estrutura de 16 bytes, o tipo `IEC_Timer`, em um bloco de dados criado automaticamente. PT e ET ficam em milissegundos, como inteiros de 32 bits com sinal (SIEMENS, 2024c, seção 9.2). Pontos que a norma deixa em aberto e a Siemens define:

- **Mudar PT com o temporizador rodando** não tem efeito. No TONR, só vale quando o temporizador retoma (SIEMENS, 2024c, seção 9.2). A norma diz que isso depende da implementação (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003).
- **PT negativo** é tratado como zero (SIEMENS, 2024c, seção 9.2).
- **TONR:** acumula o tempo em vários períodos, e só o reset `R` zera (SIEMENS, 2024c, seção 9.2).
- **Bobinas de temporizador** precisam ser a última instrução da rede LAD. As bobinas `PT` e `RT` podem ficar no meio da rede (SIEMENS, 2024c, seção 9.2).
- **Em um FB**, os temporizadores podem usar bloco de dados multi-instância, e o manual diz que isso reduz o tempo de processamento e o armazenamento (SIEMENS, 2024c, seção 9.2).

### Contadores

Os parâmetros do `CTU` são `CU`, `R`, `PV`, `Q` e `CV`, e o `CTD` tem `CD`, **`LD`**, `PV`, `Q` e `CV`. O `CTUD` junta os dois (SIEMENS, 2024c, seção 9.3). Atenção: o texto do manual às vezes chama o parâmetro de `LOAD`, mas a tabela de parâmetros e a sintaxe SCL usam `LD`. O tipo do valor de contagem pode ser inteiro com ou sem sinal de 8, 16 ou 32 bits (SIEMENS, 2024c, seção 9.3).

Segundo o manual, o valor de `PV` é carregado em `CV` quando o parâmetro de carga **muda de 0 para 1** (SIEMENS, 2024c, seção 9.3). No corpo do CTD da norma, a carga ocorre enquanto `LD` está verdadeira (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003). Ver [contadores](contadores.md).

### Comparação

O manual lista as seis relações e exige que `MIN`, `VAL` e `MAX` do `IN_Range` e do `OUT_Range` tenham o mesmo tipo. `IN_Range` é verdadeira se `MIN <= VAL <= MAX`, e `OUT_Range` se `VAL < MIN` ou `VAL > MAX` (SIEMENS, 2024c, seção 9.4). No pacote Safety, a instrução `CMP ==` aceita `INT`, `DINT`, `TIME` e `WORD` e combina com o resultado do trecho por E em série e por OU em paralelo (SIEMENS, 2024a).

### Matemática

Nas instruções `ADD`, `SUB`, `MUL` e `DIV`, os operandos e o resultado têm o mesmo tipo. A divisão de inteiros **trunca** a parte fracionária (SIEMENS, 2024c, seção 9.5). A Siemens define o que a norma deixa para a implementação:

- **Resultado fora da faixa:** `ENO = 0`, e a parte menos significativa do resultado que cabe no destino é devolvida.
- **Divisão por zero:** `ENO = 0`, o resultado é indefinido e zero é devolvido.
- **`MOD` com divisor zero:** `ENO = 0` e o resultado é zero (SIEMENS, 2024c, seção 9.5).

A norma só diz que esses casos são erros, com `ENO` zerado e saídas dependentes da implementação (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003). Ver [matemática](matematica.md).

### Transferência e conversão

O manual manda copiar um dado elementar com `MOVE`, um vetor de tipo elementar com `MOVE_BLK` ou `UMOVE_BLK`, uma estrutura com `MOVE` e uma cadeia de texto com `S_MOVE`. O tipo `Bool` se copia com `SET_BF`, `RESET_BF`, `R`, `S` ou bobina de saída. O `MOVE_BLK` não copia vetores nem estruturas (SIEMENS, 2024c, seção 9.6).

- **`ROUND`** arredonda para o inteiro mais próximo e, no meio, para o **par**: `ROUND(10.5) = 10` e `ROUND(11.5) = 12`. O **`TRUNC`** corta em direção a zero (SIEMENS, 2024c, seção 9.7). É a mesma regra da norma (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003).
- **`CONV` e BCD:** as conversões de e para `BCD16` só valem com `Int`, e de e para `BCD32` só com `DInt` (SIEMENS, 2024c, seção 9.7).
- **Machine Expert:** `REAL_TO_INT(1.5)` dá 2 e `REAL_TO_INT(-1.5)` dá −2. Se o valor passa da faixa do inteiro, o resultado é indefinido e pode causar uma exceção do controlador. O guia manda validar a faixa na aplicação. O `TRUNC` converte para `DINT` e o `TRUNC_INT` para `INT`, e o resultado fora da faixa depende da plataforma (SCHNEIDER ELECTRIC, 2019b, p. 846 e 854).

Ver [transferência e conversão](transferencia-e-conversao.md).

### Saltos, retorno e tempo de ciclo

No S7-1200, o rótulo é único dentro do bloco, o salto pode ser para a frente ou para trás, vários saltos podem ir ao mesmo rótulo, e **não se salta de um bloco para outro** (SIEMENS, 2024c, seção 9.8). A instrução `RET` encerra o bloco. Em um FC ou FB, o valor de `Return_Value` volta ao bloco chamador como o `ENO` da caixa de chamada (SIEMENS, 2024c, seção 9.8).

O `RE_TRIGR` reinicia a monitoração do tempo de ciclo e pode estender a varredura em no máximo 10 vezes o tempo máximo configurado. O tempo máximo de ciclo vai de 1 ms a 6000 ms, com padrão de 150 ms (SIEMENS, 2024c, seção 9.8). No S7-1500, se o ciclo excede o máximo, o sistema operacional chama o OB 80. Se o OB não existe, a CPU vai para STOP, e na segunda ultrapassagem vai para STOP de qualquer forma (SIEMENS, 2026, seção 14.5.3). Ver [fluxo do programa](fluxo-do-programa.md).

### Deslocamento

No S7-1200, o deslocamento insere zeros nas posições vagas. Com `N = 0`, o valor passa sem mudança. Com `N` maior que a largura do dado, tudo é deslocado para fora e o resultado é zero. O `ENO` é sempre verdadeiro (SIEMENS, 2024c, seção 9.10). No Machine Expert, se `n` excede a largura do tipo, o resultado **depende do sistema-alvo**: alguns preenchem com zeros, outros usam `n MOD <largura do registrador>` (SCHNEIDER ELECTRIC, 2019b, p. 814). Ver [deslocamento e sequenciadores](deslocamento-e-sequenciadores.md).

### Acesso imediato à E/S

- **S7-1200:** a leitura imediata de uma entrada física usa `:P` depois do endereço, como em `%I3.4:P`. Os bits são lidos direto da entrada física, e a imagem de processo **não** é atualizada. A escrita imediata, como em `%Q3.4:P`, grava na imagem de saída e também direto na saída física (SIEMENS, 2024c, seção 9.1.1).
- **S7-1500:** a imagem de processo é dividida em até 32 partições. A partição 0 é atualizada automaticamente a cada ciclo, junto ao OB 1. As partições 1 a 31 podem ser atribuídas a outros OBs, ou atualizadas no programa com `UPDAT_PI` e `UPDAT_PO`. Uma escrita direta na E/S também grava a imagem de processo, o que evita que a saída da imagem sobrescreva o valor depois (SIEMENS, 2026, seção 9.1.3).
- **M241:** a leitura imediata é feita com `GetImmediateFastInput`, que só devolve o valor e não atualiza o canal de entrada. A escrita imediata de saídas rápidas é feita com `PhysicalWriteFastOutputs`, que escreve as saídas ao mesmo tempo (SCHNEIDER ELECTRIC, 2019b, capítulo de conversão de projetos).

### Forçamento

- **S7-1200:** não é possível forçar um endereço `I` ou `Q`. Força-se a periferia, com `I_:P` e `Q_:P`. A CPU aplica o valor forçado à imagem de entrada antes de executar o programa e à imagem de saída antes de gravar nos módulos. Os valores forçados ficam na CPU, e a ação **permanece ativa mesmo depois de fechar o STEP 7**, até o forçamento ser parado online. Pontos de E/S digitais atribuídos a HSC, PWM e PTO não podem ser forçados. Com algum ponto forçado, a CPU não permite habilitar as saídas em STOP (SIEMENS, 2024c, seção 15.17).
- **Programas de segurança:** não é possível forçar F-I/O (SIEMENS, 2018).
- **M241:** as saídas forçadas precisam estar em uma tarefa em execução, e um ciclo de energia apaga os forçamentos de saída (SCHNEIDER ELECTRIC, 2018). As variáveis implícitas de forçamento não existem para variáveis declaradas com `AT` (SCHNEIDER ELECTRIC, 2019b, p. 162 e 170). Forçar as saídas lógicas da biblioteca HSC é permitido, mas sem efeito no hardware enquanto a função está ativa (SCHNEIDER ELECTRIC, [s. d.]d).

Ver [instruções imediatas e forçamento](imediatas-e-forcamento.md).

## O que ficou sem verificação

- **Páginas do S7-1200 além dos trechos citados:** li as seções que sustentam as afirmações acima. Falta ler, por exemplo, as instruções de lógica de palavra e as de seleção.
- **S7-1500:** não há manual de instruções entre os arquivos. As instruções do S7-1500 foram tratadas só pelo que o manual de sistema diz, e o manual do S7-1200 não vale automaticamente para ele.
- **Comportamento dos blocos da biblioteca Standard da Schneider:** os manuais enviados confirmam os nomes e a existência, e não o comportamento detalhado de `TON`, `TOF`, `TP`, `CTU`, `CTD` e `CTUD`.
- **Edições novas:** o manual do S7-1200 é da V4.7, de 12/2024, e não verifiquei versões posteriores.

## Atualizações e comparação com versões mais recentes

Consulta em 21 nov. 2026.

| Fonte | Versão mais recente encontrada | Observação |
|-------|--------------------------------|------------|
| Siemens, manual do S7-1200 V4.7 (12/2024) | Não encontrei versão posterior além da ajuda V21 do TIA Portal. | Não comparei com a V21. |
| Siemens, manual do S7-1500 (11/2026) | É a versão enviada, a mais recente que conheço. | Sem comparação necessária. |
| Siemens, Programming Guideline V1.6 (12/2018) | Não encontrei versão posterior. | |
| Schneider, guia do Machine Expert (12/2019) | Ajuda das versões 2.1 e 2.2 (SCHNEIDER ELECTRIC, 2019a; SCHNEIDER ELECTRIC, 2022). | O guia de 2019 é da versão 1.2. Não comparei os operadores com as versões 2.x. |
| Schneider, Programming Guide do M241 (03/2018) | EIO0000003059, versão 10, de 1 abr. 2026 (SCHNEIDER ELECTRIC, 2026). | Não abri o PDF da versão 10. |

!!! note "Status de validação"
    Esta página não traz código. As afirmações de comportamento estão ligadas a um manual e a uma seção. O que não pôde ser confirmado está marcado.

Fontes: ver [Referências](../99-referencias/index.md).
