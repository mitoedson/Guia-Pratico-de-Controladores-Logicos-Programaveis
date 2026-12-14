# POUs e modelo de software

## O que é e quando usar

A norma organiza um projeto em **unidades de organização de programa**, as POUs, que são partes estruturais e bem definidas da aplicação (HANSSEN, 2015). Há quatro tipos: **função**, **bloco de função** (FB), **programa** e **classe** (HANSSEN, 2015). Uma aplicação tem, no mínimo, uma POU do tipo programa. Esse programa costuma chamar funções, para cálculo, conversão e comparação, e blocos de função, como contadores e temporizadores (HANSSEN, 2015).

Todos os ambientes de desenvolvimento trazem funções e blocos de função prontos. A norma define vários, os fabricantes costumam oferecer muitos outros, e também é possível criar os seus (HANSSEN, 2015).

## Modelo de software

A norma descreve um modelo com elementos programados nas linguagens da própria norma, que são os **programas** e os **blocos de função**, e elementos de **configuração**, que servem para instalar os programas em um sistema: configurações, recursos, tarefas, variáveis globais, caminhos de acesso e inicializações específicas de instância (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003).

```mermaid
flowchart TB
    C["CONFIGURAÇÃO<br/>(o sistema CLP)"] --> R1["RECURSO"]
    C --> R2["RECURSO"]
    R1 --> T1["TAREFA"]
    R1 --> T2["TAREFA"]
    T1 --> P1["PROGRAMA"]
    T2 --> P2["PROGRAMA"]
    P1 --> F1["Blocos de função"]
```

- **Configuração:** corresponde a um sistema de controlador programável. Contém um ou mais recursos (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003).
- **Recurso:** corresponde a uma função de processamento de sinais, com suas interfaces com o operador, os sensores e os atuadores, se houver. Contém um ou mais programas, executados sob o controle de zero ou mais tarefas (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003).
- **Tarefa:** define quando um programa roda. Os modos cíclico, livre e por evento estão no [ciclo de varredura](../01-fundamentos/ciclo-de-varredura.md) (HANSSEN, 2015).
- **Programa:** pode conter zero ou mais blocos de função e outros elementos da norma (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003).

Iniciar uma configuração inicializa as suas variáveis globais e depois inicia todos os recursos. Iniciar um recurso inicializa as suas variáveis e depois habilita as suas tarefas (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003). Em uma configuração com um só recurso, o recurso não precisa ser representado explicitamente (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003).

## Os três tipos de POU

| | Função | Bloco de função | Programa |
|---|--------|-----------------|----------|
| **Memória interna** | Não tem (HANSSEN, 2015). | Pode ter. O resultado depende dos argumentos e das variáveis internas do bloco (HANSSEN, 2015). | Pode ter, como as variáveis do bloco (HANSSEN, 2015). |
| **Resultado** | Devolve um valor de retorno, ou um vetor de valores (HANSSEN, 2015). | Guarda o resultado em variáveis de saída próprias, então pode ter mais de uma saída (HANSSEN, 2015). | Mesma declaração do bloco de função (HANSSEN, 2015). |
| **Chamadas repetidas com os mesmos argumentos** | Dão o mesmo resultado, pois a função não tem memória (HANSSEN, 2015). | Não necessariamente (HANSSEN, 2015). | Não consultado. |
| **Palavras-chave** | `FUNCTION` e `END_FUNCTION` | `FUNCTION_BLOCK` e `END_FUNCTION_BLOCK` | `PROGRAM` e `END_PROGRAM` (HANSSEN, 2015) |
| **Nível estrutural** | Chamada a partir de uma POU (HANSSEN, 2015). | Abaixo do programa, que o chama (HANSSEN, 2015). | Nível mais alto que os blocos de função (HANSSEN, 2015). |

A declaração e o uso do programa são idênticos aos do bloco de função, e a diferença principal é o nível estrutural mais alto do programa (HANSSEN, 2015). Hanssen (2015) cita a definição da norma: um programa é o conjunto lógico de todos os elementos de linguagem e construções necessários ao processamento de sinais para controlar uma máquina ou processo.

### Blocos de função padrão

A norma define blocos de função que cobrem as operações básicas de um CLP (HANSSEN, 2015):

- detecção de borda: `R_TRIG` e `F_TRIG`;
- biestável: `SR` e `RS`;
- temporizador: `TON`, `TOF` e `TP`;
- contador: `CTU`, `CTD` e `CTUD`.

Ver [contatos e bobinas](../03-ladder/contatos-e-bobinas.md), [temporizadores](../03-ladder/temporizadores.md) e [contadores](../03-ladder/contadores.md).

### Instância de bloco de função

Cada uso de um bloco de função exige uma **instância**, declarada como uma variável cujo tipo é o do bloco. A instância guarda a memória interna daquela chamada (HANSSEN, 2015). Ver [fluxo do programa](../03-ladder/fluxo-do-programa.md) e [temporizadores](../03-ladder/temporizadores.md).

## Exemplo: função, bloco e programa

**Função.** Calcula a média de dois valores e devolve o resultado no próprio nome da função. O exemplo é original, em ST.

```pascal
FUNCTION Media2 : REAL
VAR_INPUT
    a : REAL;
    b : REAL;
END_VAR

Media2 := (a + b) / 2.0;
END_FUNCTION
```

**Bloco de função.** Reaproveita a lógica de uma bomba. Cada bomba tem a sua instância.

```pascal
FUNCTION_BLOCK ControleBomba
VAR_INPUT
    comando : BOOL;
    falha   : BOOL;
END_VAR
VAR_OUTPUT
    ligada  : BOOL;
END_VAR

ligada := comando AND NOT falha;
END_FUNCTION_BLOCK
```

**Programa.** Declara as instâncias e chama a função e os blocos.

```pascal
PROGRAM Principal
VAR
    bomba1 : ControleBomba;
    bomba2 : ControleBomba;
    media  : REAL;
END_VAR

bomba1(comando := cmd_b1, falha := falha_b1);
bomba2(comando := cmd_b2, falha := falha_b2);
media := Media2(a := leitura1, b := leitura2);
END_PROGRAM
```

Os nomes `cmd_b1`, `falha_b1`, `cmd_b2`, `falha_b2`, `leitura1` e `leitura2` são variáveis declaradas em outro ponto.

## Em outras plataformas

- **Siemens S7-1200:** o programa é organizado em blocos de organização (OB), funções (FC), blocos de função (FB) e blocos de dados (DB). O OB de ciclo de programa é chamado pelo sistema operacional a cada ciclo, e vários OBs de ciclo executam na ordem de seus números. Uma FC não tem bloco de dados de instância, e um FB usa um bloco de dados de instância (SIEMENS, 2024c, seção 8.3). Ver [fluxo do programa](../03-ladder/fluxo-do-programa.md).
- **Schneider (Machine Expert):** o guia define a POU e acrescenta orientação a objetos, com métodos e as palavras `EXTENDS` e `IMPLEMENTS` (SCHNEIDER ELECTRIC, 2019b). No M241, as POUs de uma tarefa são executadas na ordem em que aparecem na lista (SCHNEIDER ELECTRIC, 2018).
- **CODESYS:** o programa principal costuma se chamar `PLC_PRG` (HANSSEN, 2015).

## Atualizações e comparação com versões mais recentes

Consulta em 21 nov. 2026.

| Fonte citada | Versão mais recente encontrada | Observação |
|--------------|--------------------------------|------------|
| IEC 61131-3, 2ª edição (2003) | 3ª edição (2013) e 4ª edição (2025) (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2013; INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2025). | A 3ª edição trouxe classes, blocos de função orientados a objetos, métodos, interfaces e espaços de nomes (PLCOPEN, [s. d.]). Hanssen cita a classe como um quarto tipo de POU, que o CODESYS não implementava (HANSSEN, 2015). Não li o texto pago para conferir cada regra. |
| Schneider, guia do Machine Expert (12/2019) | Ajuda das versões 2.1 e 2.2 (SCHNEIDER ELECTRIC, 2022). | O guia de 2019 é da versão 1.2, e não comparei com as versões 2.x. |
| Siemens, manual do S7-1200 V4.7 (12/2024) | Não encontrei versão posterior além da ajuda V21 do TIA Portal. | Não comparei com a V21. |
| Hanssen (2015) | Não verifiquei edições posteriores. | |

## Erros comuns

- Usar uma função para guardar um estado entre chamadas. A função não tem memória interna, então o estado precisa estar em um bloco de função (HANSSEN, 2015).
- Esquecer a instância e chamar um bloco de função como se fosse uma função. O resultado fica na variável de saída da instância, e não é devolvido pela chamada (HANSSEN, 2015).
- Compartilhar a mesma instância de temporizador em mais de um ponto. Cada uso exige a sua instância (HANSSEN, 2015).
- Supor que `PROGRAM` e `FUNCTION_BLOCK` têm sintaxes diferentes. A declaração é a mesma, e muda o nível estrutural (HANSSEN, 2015).

## Exercícios

1. Quais são os quatro tipos de POU da norma?

    ??? note "Resposta"
        Função, bloco de função, programa e classe (HANSSEN, 2015).

2. Por que um temporizador `TON` precisa ser um bloco de função e não uma função?

    ??? note "Resposta"
        Porque o resultado depende do tempo já contado, que é uma memória interna. Funções não têm memória, e os blocos de função têm (HANSSEN, 2015).

3. Em uma configuração, o que um recurso contém?

    ??? note "Resposta"
        Um ou mais programas, executados sob o controle de zero ou mais tarefas (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003).

4. No S7-1200, qual é a diferença entre uma FC e um FB?

    ??? note "Resposta"
        A FC não tem bloco de dados de instância, e o FB usa um (SIEMENS, 2024c, seção 8.3).

!!! note "Status de validação"
    Os trechos de código seguem a sintaxe da norma e não foram testados em uma plataforma. Os exemplos são originais.

Fontes: ver [Referências](../99-referencias/index.md).
