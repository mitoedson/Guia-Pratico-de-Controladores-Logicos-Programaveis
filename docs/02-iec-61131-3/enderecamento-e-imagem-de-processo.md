# Endereçamento e imagem de processo

## O que é e quando usar

O CLP precisa identificar cada entrada e cada saída, e faz isso atribuindo um **endereço** a cada uma. Em um CLP pequeno, o endereço costuma ser só um número com uma letra na frente, que indica se é entrada ou saída (BOLTON, 2015). Os mesmos sistemas de endereçamento identificam também dispositivos internos criados por software, como relés, temporizadores e contadores (BOLTON, 2015).

A **imagem de processo** é a área de memória interna que guarda uma fotografia do estado das entradas e saídas físicas. O programa trabalha sobre essa cópia, e não sobre os terminais (SIEMENS, 2024c, seção 6.1). Ver [ciclo de varredura](ciclo-de-varredura.md).

## Formatos de endereço

### IEC 61131-3

Na norma, a representação direta de uma variável é formada por um sinal `%`, um prefixo de local e um prefixo de tamanho, seguidos de um ou mais números separados por pontos (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003).

| Prefixo | Significado |
|---------|-------------|
| `I` | Local de entrada |
| `Q` | Local de saída |
| `M` | Local de memória |
| `X` ou nenhum | Tamanho de 1 bit (`BOOL`) |
| `B` | Byte, 8 bits |
| `W` | Palavra, 16 bits |
| `D` | Palavra dupla, 32 bits |
| `L` | Palavra longa, 64 bits |

Fonte da tabela: INTERNATIONAL ELECTROTECHNICAL COMMISSION (2003). Exemplos da norma: `%QX75` e `%Q75` são o bit de saída 75, `%IW215` é a palavra de entrada na posição 215, `%QB7` é o byte de saída 7 e `%MD48` é a palavra dupla de memória na posição 48 (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003).

Dois pontos da norma merecem atenção:

- **O fabricante define a correspondência** entre o endereço e o local físico ou lógico do item (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003).
- Campos extras separados por pontos formam um endereço **hierárquico**, com o nível mais alto à esquerda. O exemplo `%IW2.5.7.1` pode representar o primeiro "canal" (palavra) do sétimo "módulo" do quinto "rack" do segundo "barramento de E/S" (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003).

### Outros fabricantes

| Plataforma | Formato | Exemplo |
|------------|---------|---------|
| **Mitsubishi** | Letra mais número: `X` para entradas e `Y` para saídas (BOLTON, 2015). | Entradas `X400`, `X401`, `X402` e saídas `Y430`, `Y431` (BOLTON, 2015). |
| **Allen-Bradley PLC-5** | `I` ou `O`, número do rack, do módulo e do terminal. O rack do processador é o 0, e os outros são numerados de acordo com chaves de configuração (BOLTON, 2015). | `I:012/03` é uma entrada no rack 01, módulo 2, terminal 03 (BOLTON, 2015). |
| **Siemens SIMATIC S7** | Entradas e saídas em grupos de oito, o byte, com o bit separado por ponto (BOLTON, 2015). | `I0.1` é a entrada no bit 1 do byte 0, e `Q2.0` é a saída no bit 0 do byte 2 (BOLTON, 2015). |
| **Siemens S7-1200** | Formato com `%`, e o sufixo `:P` para acesso direto (SIEMENS, 2024c, seção 6.1). | `%I3.4` e `%I3.4:P` (SIEMENS, 2024c, seção 6.1). |
| **GEM-80** | `A` para entradas e `B` para saídas, com módulo e terminal (BOLTON, 2015). | `A3.02` é a entrada no terminal 02 do módulo 3, e `B5.12` é a saída no terminal 12 do módulo 5 (BOLTON, 2015). |
| **Rockwell Logix** | O operando de uma instrução de bit é uma **tag BOOL**, e não um endereço de tabela de imagem (ROCKWELL AUTOMATION, [s. d.]b). | Tag com nome simbólico. |
| **WEG WLP** | Prefixo `%` com letras, como no manual (WEG, 2016). | `%IW2` para uma entrada analógica e `%SX3023` para um marcador de sistema (WEG, 2016). |
| **Schneider M241** | Variáveis do aplicativo são ligadas às E/S na tela *I/O Mapping* do Machine Expert, ou declaradas com `AT` (SCHNEIDER ELECTRIC, 2019b, p. 161-170). | `sensor AT %IX0.0 : BOOL;` |

## Imagem de processo

### S7-1200

A CPU guarda uma fotografia das entradas e saídas físicas na imagem de processo. É possível configurar cada ponto para ser atualizado a **cada ciclo** ou apenas quando **um evento** ocorre, como uma interrupção de hardware (SIEMENS, 2024c, seção 6.1). O S7-1200 tem cinco partições de imagem de processo (SIEMENS, 2024c, seção 6.1):

- **PIP0:** atualizada automaticamente a cada ciclo.
- **PIP1 a PIP4:** atribuídas a eventos de interrupção, associando-se cada partição a um OB.

Se uma E/S é atribuída a PIP1 a PIP4 e nenhum OB é atribuído a essa partição, **a CPU nunca atualiza essa E/S** na imagem de processo. É o mesmo que atribuí-la a "nenhuma", e só se lê ou escreve pela instrução imediata (SIEMENS, 2024c, seção 6.1). A área da imagem tem 1024 bytes de entradas (I) e 1024 bytes de saídas (Q) (SIEMENS, 2024c, seção 2.1).

### S7-1500

A imagem de processo pode ser dividida em até 32 partições. A partição 0 é atualizada automaticamente a cada ciclo, junto ao OB 1. As partições 1 a 31 podem ser atribuídas a outros OBs, ou atualizadas no programa com as instruções `UPDAT_PI` e `UPDAT_PO` (SIEMENS, 2026, seção 9.1.3).

## Acesso direto e imagem de processo

| Plataforma | Como acessar o ponto físico, sem esperar a imagem |
|------------|---------------------------------------------------|
| **S7-1200** | Acrescentar `:P` ao endereço. A leitura pega o estado atual da entrada física e **não atualiza** a imagem. A escrita atualiza a imagem de saída, quando o ponto está nela, e também o ponto físico (SIEMENS, 2024c, seção 6.1). |
| **S7-1500** | Uma escrita direta na E/S também grava a imagem de processo, para que o valor não seja sobrescrito depois pela saída da imagem (SIEMENS, 2026, seção 9.1.3). |
| **Schneider M241** | `GetImmediateFastInput` e `PhysicalWriteFastOutputs`, só para E/S rápidas (SCHNEIDER ELECTRIC, 2019b). |
| **Allen-Bradley PLC-5** | `IIN` e `IOT`, que atualizam um grupo de E/S fora da varredura normal (ROCKWELL AUTOMATION, 1998). |

Ver [instruções imediatas e forçamento](../03-ladder/imediatas-e-forcamento.md).

## Exemplo 1: variáveis ligadas a E/S em ST

```pascal
VAR
    sensor_peca AT %IX0.0 : BOOL;   // entrada digital de 1 bit
    motor       AT %QX0.0 : BOOL;   // saída digital de 1 bit
END_VAR

motor := sensor_peca;
```

A palavra `AT` associa a variável a um endereço (HANSSEN, 2015). Como a norma deixa a correspondência com o local físico ao fabricante, o significado exato de `0.0` (por exemplo, byte e bit) vem da documentação da plataforma. No M241, as variáveis declaradas assim **não recebem** as variáveis implícitas de forçamento que o Machine Expert cria para as E/S mapeadas na tela de mapeamento (SCHNEIDER ELECTRIC, 2019b, p. 170). O exemplo é original.

## Exemplo 2: decifrando endereços

| Endereço | Significado |
|----------|-------------|
| `%IX0.3` | Entrada de 1 bit, com endereço hierárquico `0.3`. A interpretação, como byte e bit, é definida pelo fabricante (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003). |
| `%QW2` | Saída do tipo palavra, na posição 2 (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003). |
| `I:012/03` | Entrada do PLC-5, rack 01, módulo 2, terminal 03 (BOLTON, 2015). |
| `Q2.0` | Saída Siemens S7, bit 0 do byte 2 (BOLTON, 2015). |
| `X401` | Entrada Mitsubishi, número 401 (BOLTON, 2015). |

## Atualizações e comparação com versões mais recentes

Consulta em 21 nov. 2026.

| Fonte citada | Versão mais recente encontrada | Mudança relevante ou observação |
|--------------|--------------------------------|---------------------------------|
| IEC 61131-3, 2ª ed. (2003) | 3ª ed. (2013) e 4ª ed. (2025) (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2013; INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2025). | A PLCopen informa que o Anexo B da 3ª edição marca como **obsoleto o uso de variáveis de representação direta no corpo de POUs e métodos** (PLCOPEN, [s. d.]). Declarar o endereço com `AT` e usar só o nome no código segue essa orientação. Não li o texto pago para conferir as demais regras. |
| Rockwell, manual do PLC-5 (1998) | Ajuda do Studio 5000 Logix Designer, versão 38.00 (ROCKWELL AUTOMATION, [s. d.]b). | O operando passou a ser uma tag BOOL, em vez de um endereço de tabela de imagem como `I:012/03`. |
| Siemens, manual do S7-1200 V4.7 (12/2024) | Não encontrei versão posterior além da ajuda V21 do TIA Portal. | Não comparei com a V21. |
| Bolton, 6ª edição (2015) | A 6ª edição é a mais recente segundo a Elsevier (ELSEVIER, 2015). | Nenhuma mudança verificada. |
| Hanssen (2015) | Não verifiquei edições posteriores. | |

## Erros comuns

- Supor que o formato de endereço é o mesmo em todo fabricante. A norma deixa a correspondência com o local físico a cargo do fabricante (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003).
- Esperar que `%I3.4` e `%I3.4:P` deem o mesmo valor. O segundo lê direto do ponto físico e não atualiza a imagem (SIEMENS, 2024c, seção 6.1).
- Atribuir uma E/S a PIP1 a PIP4 sem atribuir um OB à partição. A CPU nunca a atualiza (SIEMENS, 2024c, seção 6.1).
- Usar o número de rack do PLC-5 sem conferir as chaves de configuração, que definem a numeração (BOLTON, 2015).
- Declarar uma variável com `AT` e esperar variáveis de forçamento implícitas no M241 (SCHNEIDER ELECTRIC, 2019b, p. 170).
- Usar endereços diretos, como `%IX0.0`, espalhados pelo corpo do programa. A 3ª edição da norma marca esse uso como obsoleto (PLCOPEN, [s. d.]). Ver [tipos de dados e variáveis](../02-iec-61131-3/tipos-de-dados-e-variaveis.md).

## Exercícios

1. O que representa `%IW215`?

    ??? note "Resposta"
        A palavra de entrada na posição 215 (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003).

2. Escreva, no formato Siemens SIMATIC S7, a entrada do bit 1 do byte 0 e a saída do bit 0 do byte 2.

    ??? note "Resposta"
        `I0.1` e `Q2.0` (BOLTON, 2015).

3. No PLC-5, o que significa `I:012/03`?

    ??? note "Resposta"
        Uma entrada no rack 01, módulo 2, terminal 03 (BOLTON, 2015).

4. Segundo a norma, o que o endereço `%IW2.5.7.1` pode representar?

    ??? note "Resposta"
        O primeiro canal, em palavra, do sétimo módulo do quinto rack do segundo barramento de E/S (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003).

5. Uma E/S do S7-1200 foi atribuída a PIP2, e nenhum OB foi atribuído a essa partição. Como o programa pode ler essa entrada?

    ??? note "Resposta"
        Com uma instrução de leitura imediata, usando `:P`, porque a CPU nunca atualiza a imagem de processo dessa E/S (SIEMENS, 2024c, seção 6.1).

!!! note "Status de validação"
    O código do Exemplo 1 não foi testado. Os exemplos são originais.

Fontes: ver [Referências](../99-referencias/index.md).
