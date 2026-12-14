# Tipos de dados e variáveis

## O que é e quando usar

Um **tipo de dado** define o tamanho, a faixa de valores e as operações permitidas para um dado. Uma **variável** é um nome associado a um tipo e a um local de memória. Em CLPs mais antigos, só se usavam endereços globais de posição fixa na memória, e a sintaxe de endereçamento mudava de um fabricante para outro. A norma introduz variáveis com nome e tipo, declaradas dentro de cada unidade de programa (HANSSEN, 2015). Ver [endereçamento e imagem de processo](../01-fundamentos/enderecamento-e-imagem-de-processo.md).

## Tipos elementares

| Grupo | Tipos | Observação |
|-------|-------|------------|
| Booleano | `BOOL` | 1 bit, `FALSE` ou `TRUE` (HANSSEN, 2015). |
| Inteiros com sinal | `SINT`, `INT`, `DINT`, `LINT` | 8, 16, 32 e 64 bits (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003). |
| Inteiros sem sinal | `USINT`, `UINT`, `UDINT`, `ULINT` | 8, 16, 32 e 64 bits (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003). |
| Ponto flutuante | `REAL`, `LREAL` | 32 e 64 bits (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003). |
| Cadeias de bits | `BYTE`, `WORD`, `DWORD`, `LWORD` | 8, 16, 32 e 64 bits (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003). |
| Tempo | `TIME`, `LTIME` | Duração (HANSSEN, 2015). |
| Data e hora | `DATE`, `TIME_OF_DAY`, `DATE_AND_TIME`, `LTOD`, `LDT` | (HANSSEN, 2015). |
| Texto | `STRING`, `WSTRING`, `CHAR`, `WCHAR` | (HANSSEN, 2015). |

Na faixa dos inteiros, o `INT` vai de −32.768 a +32.767, e o `SINT` de −128 a +127 (ROCKWELL AUTOMATION, 1998; SIEMENS, 2024c, seção 6.4). Os tipos `LTIME`, `LTOD` e `LDT` aparecem na hierarquia de tipos do livro de Hanssen, que se baseia na edição de 2013 (HANSSEN, 2015).

### Literais

- **Números:** a base é indicada por um prefixo. `2#1010` é binário e `16#FF` é hexadecimal (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003). O literal octal, como `8#17`, foi marcado como obsoleto na 3ª edição (PLCOPEN, [s. d.]).
- **Tempo:** `T#` introduz uma duração, como `T#5s` ou `T#1h30m` (HANSSEN, 2015).
- **Texto:** o cifrão `$` inicia códigos de controle. `$L` é nova linha com retorno, `$N` é nova linha, `$P` é nova página, `$R` é *return*, `$T` é tabulação, e `$$` representa o próprio cifrão (HANSSEN, 2015).

## Tipos genéricos

Uma função como `DIV` aceita vários tipos numéricos. Em vez de listar todos, a norma define **tipos genéricos**, classes de tipos permitidos. A hierarquia, segundo Hanssen (2015), é:

- `ANY`
    - `ANY_DERIVED` (tipos definidos pelo usuário)
    - `ANY_ELEMENTARY`
        - `ANY_MAGNITUDE`: `ANY_NUM` (`ANY_REAL` e `ANY_INT`, esta com `ANY_UNSIGNED` e `ANY_SIGNED`) e `ANY_DURATION`
        - `ANY_BIT`: `BOOL`, `BYTE`, `WORD`, `DWORD` e `LWORD`
        - `ANY_CHARS`: `ANY_STRING` e `ANY_CHAR`
        - `ANY_DATE`

## Tipos derivados

Os tipos definidos pelo usuário são declarados entre `TYPE` e `END_TYPE` e passam a valer para todo o projeto. Podem ser usados para variáveis globais e locais (HANSSEN, 2015). Há três usos principais.

**Limitar a faixa de um tipo.** Na norma, a faixa é indicada entre parênteses (HANSSEN, 2015):

```pascal
TYPE
    NumeroFuro : INT (-800..200);
END_TYPE
```

**Enumerar valores.** O tipo tem valores nomeados, e uma variável desse tipo só assume um deles (HANSSEN, 2015):

```pascal
TYPE
    ResultadoCamera : (OK, ErroRotulo, Vazamento);
END_TYPE
```

**Agrupar dados em uma estrutura.** Por exemplo, os sinais de uma câmara fria podem ser reunidos em um tipo que depois é instanciado em cada sala (HANSSEN, 2015):

```pascal
TYPE SinalAnalogico :
STRUCT
    ValorBruto   : WORD;
    ValorEscala  : REAL;
    MinimoBruto  : INT (-32767..0);
    MaximoBruto  : UINT (0..32768);
END_STRUCT
END_TYPE
```

Os exemplos acima seguem a sintaxe do livro com nomes adaptados.

## Variáveis

### Declaração

Uma variável é declarada com um nome, um tipo e, se quiser, um valor inicial. Para os tipos numéricos, o valor inicial padrão é zero (HANSSEN, 2015):

```pascal
VAR
    contador : INT := 0;
    ativo    : BOOL;
END_VAR
```

A faixa de uma variável também pode ser limitada direto na declaração. Nesse caso, a limitação vale **apenas na POU** onde ela foi declarada, e um valor fora da faixa gera erro (HANSSEN, 2015).

### Classes de variáveis

| Palavra-chave | Uso |
|---------------|-----|
| `VAR` | Variável **local** à POU (HANSSEN, 2015). |
| `VAR_INPUT`, `VAR_OUTPUT`, `VAR_IN_OUT` | Parâmetros entre uma POU chamada e quem a chama. Nada têm a ver com as E/S físicas do CLP (HANSSEN, 2015). |
| `VAR_GLOBAL` | Variável global, declarada em um nível mais alto de configuração (HANSSEN, 2015). |
| `VAR_EXTERNAL` | Declaração, dentro da POU, de uma variável global que ela quer usar (HANSSEN, 2015). |

A mesma palavra `VAR_EXTERNAL` existe para evitar que o programador use por engano um nome local igual ao de uma global (HANSSEN, 2015). Em um `VAR_INPUT`, a chamada leva dados que a POU usa na execução, e em um `VAR_OUTPUT` a POU devolve valores a quem a chamou (HANSSEN, 2015).

### Qualificadores

- **`CONSTANT`:** o valor não pode ser alterado pelo programa. Vale para variáveis locais e globais (HANSSEN, 2015).
- **`RETAIN`:** a variável guarda o valor em uma falta de energia ou em uma reinicialização do CLP. Vale também para `VAR_GLOBAL` e `VAR_OUTPUT`. Muitos fabricantes implementam como o valor padrão que a variável assume após a queda de energia (HANSSEN, 2015).

```pascal
VAR CONSTANT
    Setpoint : INT := 75;
END_VAR

VAR RETAIN
    ValorGuardado : WORD;
END_VAR
```

### Variáveis e endereços de E/S

A palavra `AT` associa uma variável a um endereço, como `sensor AT %IX0.0 : BOOL;`. A 3ª edição **marca como obsoleto o uso de variáveis de representação direta no corpo de POUs e métodos** (PLCOPEN, [s. d.]). Isso incentiva declarar o endereço uma vez, no cabeçalho, e usar só o nome no código.

## Comparação com a Siemens

O manual do S7-1200 usa `Bool`, `Byte`, `Word` e `DWord` para bits e cadeias de bits, e `USInt`, `SInt`, `UInt` e `Int` entre os inteiros (SIEMENS, 2024c, seção 6.4). O BCD não é um tipo de dado, e sim um formato aceito pelas instruções de conversão (SIEMENS, 2024c, seção 6.4). As constantes aceitam prefixos como `2#`, `8#` e `16#`, além de `B#16#` para byte e `W#16#` para palavra (SIEMENS, 2024c, seção 6.4). Ver [transferência e conversão](../03-ladder/transferencia-e-conversao.md).

## Atualizações e comparação com versões mais recentes

Consulta em 21 nov. 2026.

| Fonte citada | Versão mais recente encontrada | Observação |
|--------------|--------------------------------|------------|
| IEC 61131-3, 2ª edição (2003) | 3ª edição (2013) e 4ª edição (2025) (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2013; INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2025). | A 3ª edição trouxe novos tipos elementares, tipos com valores nomeados, ARRAY de comprimento variável e regras de conversão implícita e explícita. Deixou como obsoleto o literal octal (PLCOPEN, [s. d.]). A 4ª edição inclui cadeias UTF-8 (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2025). Não li o texto pago para conferir cada regra. |
| Hanssen (2015) | Não verifiquei edições posteriores. | O livro se baseia na edição de 2013. |
| Siemens, manual do S7-1200 V4.7 (12/2024) | Não encontrei versão posterior além da ajuda V21 do TIA Portal. | Não comparei com a V21. |

## Erros comuns

- Usar `INT` quando o valor pode passar de 32.767. Use `DINT` ou `UINT`, conforme o caso (HANSSEN, 2015).
- Declarar duas variáveis com o mesmo nome em níveis diferentes sem usar `VAR_EXTERNAL` para a global (HANSSEN, 2015).
- Esperar que uma variável sem `RETAIN` guarde o valor após uma falta de energia (HANSSEN, 2015).
- Confundir `VAR_INPUT` e `VAR_OUTPUT` com entradas e saídas físicas do CLP (HANSSEN, 2015).
- Usar `%IX0.0` direto no corpo do programa, em vez de uma variável com nome declarada com `AT` (PLCOPEN, [s. d.]).

## Exercícios

1. Qual é o tipo genérico que reúne `REAL` e `LREAL`?

    ??? note "Resposta"
        `ANY_REAL`, que faz parte de `ANY_NUM` (HANSSEN, 2015).

2. Escreva a declaração de um tipo `Nivel` que só aceite inteiros de 0 a 100.

    ??? note "Resposta"
        `TYPE Nivel : INT (0..100); END_TYPE` (HANSSEN, 2015).

3. Para que serve a palavra `VAR_EXTERNAL`?

    ??? note "Resposta"
        Para declarar, dentro de uma POU, uma variável global que ela vai usar, evitando que um nome local igual seja usado por engano (HANSSEN, 2015).

4. Que prefixo o S7-1200 usa para uma constante hexadecimal de palavra?

    ??? note "Resposta"
        `W#16#`, como em `W#16#F1C0` (SIEMENS, 2024c, seção 6.4).

!!! note "Status de validação"
    Os trechos de código seguem a sintaxe da norma e do livro de Hanssen, com nomes adaptados, e não foram testados em uma plataforma.

Fontes: ver [Referências](../99-referencias/index.md).
