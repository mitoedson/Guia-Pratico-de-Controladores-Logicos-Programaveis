# Texto estruturado (ST)

## O que é e quando usar

O Texto Estruturado (ST) é uma das duas linguagens textuais da norma (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003). Muitas das funções da própria norma são programadas em ST, e Hanssen (2015) usa a linguagem para mostrar laços, seleção por `CASE` e código gerado a partir de diagramas de estado (HANSSEN, 2015).

Um programa em ST é uma sequência de **comandos**. A norma define os comandos de atribuição, chamada de bloco de função, `RETURN`, `IF`, `CASE`, `FOR`, `WHILE`, `REPEAT`, `EXIT` e o comando vazio (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003). A 3ª edição acrescentou o `CONTINUE` (PLCOPEN, [s. d.]).

## Estrutura e atribuição

Nos exemplos de Hanssen (2015), cada comando termina com ponto e vírgula, inclusive os fechamentos `END_IF`, `END_CASE`, `END_FOR` e `END_WHILE`. O código fica entre o cabeçalho e o `END` da POU, como mostrado em [POUs e modelo de software](pous-e-modelo-de-software.md). A atribuição usa `:=`, e o lado esquerdo recebe o valor da expressão à direita:

```pascal
saida     := entrada1 AND NOT entrada2;
total     := parcela_a + parcela_b * 2;
alarme    := temperatura > limite;
```

A atribuição de ST equivale, na norma, à função `MOVE` das linguagens gráficas (HANSSEN, 2015). Ver [transferência e conversão](../03-ladder/transferencia-e-conversao.md).

## Operadores e precedência

Quando uma expressão tem vários operadores, a norma define a ordem de avaliação, do maior para o menor (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003):

| Nº | Operação | Símbolo |
|----|----------|---------|
| 1 (maior) | Parênteses | `(expressão)` |
| 2 | Chamada de função | `identificador(lista de argumentos)` |
| 4 | Negação | `-` |
| 5 | Complemento | `NOT` |
| 3 | Potenciação | `**` |
| 6 | Multiplicação | `*` |
| 7 | Divisão | `/` |
| 8 | Módulo | `MOD` |
| 9 | Adição | `+` |
| 10 | Subtração | `-` |
| 11 | Comparação | `<`, `>`, `<=` e `>=` |
| 12 | Igualdade | `=` |
| 13 | Desigualdade | `<>` |
| 14 | E booleano | `&` |
| 15 | E booleano | `AND` |
| 16 | OU exclusivo | `XOR` |
| 17 (menor) | OU booleano | `OR` |

Fonte: tabela de operadores da linguagem ST (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003). A tabela está na ordem da norma, da maior para a menor precedência. A numeração mantém a da 1ª edição, e por isso a potenciação (nº 3) aparece depois da negação e do complemento. Na dúvida, use parênteses.

## Chamada de blocos de função

Um bloco de função é chamado pelo nome da instância, com os parâmetros de entrada entre parênteses, e as saídas são lidas depois pela notação de ponto (HANSSEN, 2015):

```pascal
atraso(IN := partida, PT := T#5S);
saida := atraso.Q;
```

Ver [temporizadores](../03-ladder/temporizadores.md) e [contadores](../03-ladder/contadores.md).

## Seleção: IF e CASE

O `IF` executa um trecho conforme uma condição, com `ELSIF` e `ELSE` opcionais (HANSSEN, 2015):

```pascal
IF temperatura < 18.0 THEN
    aquecedor := TRUE;
ELSIF temperatura > 22.0 THEN
    aquecedor := FALSE;
END_IF;
```

O `CASE` testa o valor de um inteiro ou de um tipo enumerado, e é preferível a vários `IF` aninhados quando há muitos resultados distintos. Valores que levam à mesma ação podem ser listados com vírgulas, e faixas contíguas com dois pontos, como `7..12`. Se nenhum valor coincide e não há `ELSE`, nada é executado (HANSSEN, 2015):

```pascal
CASE modo OF
    1:        velocidade := 100;
    2, 3:     velocidade := 200;
    4..6:     velocidade := 300;
ELSE
    velocidade := 0;
END_CASE;
```

## Laços

A norma tem três tipos de laço (HANSSEN, 2015):

- **`WHILE ... DO`:** repete enquanto a condição for verdadeira, e não executa nada se ela já começar falsa.
- **`FOR ... TO ... BY ... DO`:** repete um número conhecido de vezes, com um índice que sobe de 1 em 1, ou pelo passo dado em `BY`. Se o índice já começa maior que o valor final, nada é executado.
- **`REPEAT ... UNTIL`:** repete e só testa a condição no final.
- **`EXIT`:** sai do laço antes do fim.

```pascal
FOR k := 1 TO 20 BY 2 DO
    soma := soma + valor[k];
END_FOR;

k := 1;
WHILE (area[k] < 1000) AND (k < 200) DO
    area[k] := 3.14 * raio[k] * raio[k];
    k := k + 1;
END_WHILE;
```

!!! warning "Cuidado com laços em CLP"
    Hanssen (2015) recomenda que a condição do `WHILE` seja atualizada dentro do laço, para que ele não fique infinito, e dá o exemplo de colocar um limite máximo de iterações. Um laço que não termina estoura o *watchdog* do CLP e leva ao estado de erro (HANSSEN, 2015). Ver [ciclo de varredura](../01-fundamentos/ciclo-de-varredura.md).

## ST a partir de um diagrama de estados

Hanssen (2015) mostra como traduzir um diagrama de estados em ST com um tipo enumerado e um `CASE`: cada estado vira um valor do `CASE`, e as transições alteram a variável de estado. É o assunto do capítulo de sequenciamento.

## Em outras plataformas

O manual do S7-1200 lista o **SCL** como linguagem de programação textual (SIEMENS, 2024c, cap. 8). O Machine Expert tem um editor de ST, como parte das linguagens padrão (SCHNEIDER ELECTRIC, 2019b). A relação entre o SCL e o ST da norma não foi verificada.

## Atualizações e comparação com versões mais recentes

Consulta em 21 nov. 2026.

| Fonte citada | Versão mais recente encontrada | Observação |
|--------------|--------------------------------|------------|
| IEC 61131-3, 2ª edição (2003) | 3ª edição (2013) e 4ª edição (2025) (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2013; INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2025). | A PLCopen lista, no ST da 3ª edição, a instrução `CONTINUE` (PLCOPEN, [s. d.]). Não li o texto pago para conferir outras mudanças. |
| Hanssen (2015) | Não verifiquei edições posteriores. | |
| Siemens, manual do S7-1200 V4.7 (12/2024) | Não encontrei versão posterior além da ajuda V21 do TIA Portal. | |

## Erros comuns

- Esquecer o ponto e vírgula no fim de um comando (HANSSEN, 2015).
- Escrever um `WHILE` cuja condição nunca muda. O laço não termina e o *watchdog* é acionado (HANSSEN, 2015).
- Confundir `=` com `:=`. O primeiro compara e o segundo atribui (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003).
- Depender da ordem dos operadores sem usar parênteses (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003).

## Exercícios

1. Qual é o valor de `2 + 3 * 4` em ST?

    ??? note "Resposta"
        14, porque a multiplicação tem precedência sobre a adição (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003).

2. No `CASE` do exemplo, qual é o valor de `velocidade` quando `modo = 5`? E quando `modo = 9`?

    ??? note "Resposta"
        Com `modo = 5`, o valor está na faixa `4..6`, e `velocidade = 300`. Com `modo = 9`, nenhum valor coincide e o `ELSE` dá `velocidade = 0` (HANSSEN, 2015).

3. Um `FOR k := 10 TO 1 DO` executa quantas vezes?

    ??? note "Resposta"
        Nenhuma, porque o índice já começa maior que o valor final (HANSSEN, 2015).

4. Reescreva o `WHILE` do exemplo para terminar também por `EXIT`.

    ??? note "Resposta"
        Dentro do laço, inclua `IF k >= 200 THEN EXIT; END_IF;`. É uma das formas de terminar o laço sugeridas por Hanssen (2015).

!!! note "Status de validação"
    Os exemplos são originais e não foram testados em uma plataforma. A sintaxe segue a norma e Hanssen (2015).

Fontes: ver [Referências](../99-referencias/index.md).
