# A norma IEC 61131-3 e as linguagens

## O que é e por que importa

A parte 3 da IEC 61131 especifica a sintaxe e a semântica de um conjunto unificado de linguagens de programação para controladores programáveis (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003). Antes dela, cada fabricante tinha as suas linguagens e os seus modelos de programa, e um programa escrito para um CLP não servia para outro (HANSSEN, 2015).

A norma define **duas linguagens textuais**, a Lista de Instruções (IL) e o Texto Estruturado (ST), e **duas gráficas**, o Diagrama Ladder (LD) e o Diagrama de Blocos de Funções (FBD). Os elementos do Gráfico Funcional Sequencial (SFC) servem para estruturar a organização interna de programas e blocos de função (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003). Ela também traz elementos de configuração e recursos que facilitam a instalação de sistemas de controladores programáveis (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003).

## As linguagens

| Linguagem | Tipo | Neste guia |
|-----------|------|------------|
| **LD** (Ladder) | Gráfica | [Capítulo 3](../03-ladder/index.md) |
| **FBD** (blocos de funções) | Gráfica | Capítulo 4 |
| **ST** (texto estruturado) | Textual | [Texto estruturado](texto-estruturado.md) |
| **SFC** (gráfico funcional sequencial) | Estrutura o programa em etapas e transições | Capítulo 5 |
| **IL** (lista de instruções) | Textual | Ver a seção de edições abaixo |

Fonte da classificação: INTERNATIONAL ELECTROTECHNICAL COMMISSION (2003). As cinco linguagens compartilham os mesmos **elementos comuns**: tipos de dados, variáveis e unidades de organização de programa (HANSSEN, 2015). Ver [tipos de dados e variáveis](tipos-de-dados-e-variaveis.md) e [POUs e modelo de software](pous-e-modelo-de-software.md).

## A norma não é absoluta

Hanssen (2015) observa que a IEC 61131-3 não é um padrão absoluto. Os fabricantes implementam partes da norma, e a conformidade é declarada em um documento próprio de cada produto. Por isso o mesmo programa não roda sem ajustes em qualquer plataforma, e é preciso conferir a documentação do fabricante.

### Exemplos de plataformas

- **Siemens S7-1200:** o manual lista **LAD, FBD e SCL** como linguagens de programação (SIEMENS, 2024c, cap. 8). A relação do SCL com o ST da norma não foi verificada.
- **Schneider (EcoStruxure Machine Expert):** o guia diz que o sistema está em conformidade com a IEC 61131-3 e suporta todas as linguagens padrão. Ele tem ainda um editor CFC (*Continuous Function Chart*) e uma abordagem orientada a objetos (SCHNEIDER ELECTRIC, 2019b, capítulo de conceitos básicos e cap. 12).

## Edições da norma

| Edição | Data | O que traz |
|--------|------|------------|
| 2ª | 2003 | Base das fontes deste guia sobre sintaxe e semântica (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003). |
| 3ª | 20 fev. 2013 | Cancela e substitui a 2ª edição e é uma extensão compatível dela (AMERICAN NATIONAL STANDARDS INSTITUTE - ANSI, [s. d.]; INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2013). |
| 4ª | 22 maio 2025 | Inclui cadeias UTF-8 e lista, no Anexo B, os recursos adicionados, removidos ou obsoletos em relação a 2013. O resumo cita ST, LD, FBD e SFC (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2025). |

### O que a 3ª edição mudou

Segundo a PLCopen, o Anexo B da 3ª edição traz uma longa lista de mudanças, e a maior é a **extensão orientada a objetos**, com classes, métodos, interfaces e espaços de nomes (*namespaces*) (PLCOPEN, [s. d.]). Entre as novidades listadas:

- tipos de dados com *layout* explícito, tipo com valores nomeados, referências e ARRAY de comprimento variável;
- acesso parcial a `ANY_BIT`, atribuição de valor inicial e regras de conversão de tipo implícita e explícita;
- no ST, a instrução `CONTINUE`;
- no Ladder, **contatos de comparação**, tipados e sobrecarregados (PLCOPEN, [s. d.]).

O mesmo anexo lista as **obsolescências**: o literal octal, o uso de variáveis de representação direta no corpo de POUs e métodos, a função `TRUNC` sobrecarregada, a **Lista de Instruções (IL)** e a variável "indicadora" de bloco de ação (PLCOPEN, [s. d.]). O resumo da 4ª edição, de 2025, não cita a IL entre as linguagens (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2025). Em projetos novos, confira o Anexo B da edição em uso antes de adotar a IL.

Hanssen (2015) baseia o livro na edição de 2013. Ele cita a classe como um quarto tipo de POU, que o CODESYS não implementava na época (HANSSEN, 2015).

## Atualizações e comparação com versões mais recentes

Consulta em 21 nov. 2026.

| Fonte citada | Versão mais recente encontrada | Observação |
|--------------|--------------------------------|------------|
| IEC 61131-3, 2ª edição (2003) | 3ª edição (2013) e 4ª edição (2025) (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2013; INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2025). | As mudanças da 3ª edição estão descritas acima. Não consegui ler o texto pago das edições novas, então não conferi cada regra. |
| Siemens, manual do S7-1200 V4.7 (12/2024) | Não encontrei versão posterior além da ajuda V21 do TIA Portal. | Não comparei com a V21. |
| Hanssen (2015) | Não verifiquei edições posteriores. | |

## Erros comuns

- Supor que um programa em ST ou LD roda em qualquer plataforma sem ajustes. A conformidade com a norma é parcial e declarada pelo fabricante (HANSSEN, 2015).
- Escolher a IL para um projeto novo sem conferir que ela consta do Anexo B da 3ª edição e que o resumo da 4ª edição não a cita (PLCOPEN, [s. d.]; INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2025).
- Usar literais octais em código novo, que foram marcados como obsoletos na 3ª edição (PLCOPEN, [s. d.]).

## Exercícios

1. Quais são as linguagens textuais e gráficas definidas pela IEC 61131-3 de 2003?

    ??? note "Resposta"
        Textuais: IL e ST. Gráficas: LD e FBD. O SFC estrutura a organização interna de programas e blocos de função (INTERNATIONAL ELECTROTECHNICAL COMMISSION, 2003).

2. Qual foi a maior mudança da 3ª edição, segundo a PLCopen?

    ??? note "Resposta"
        As extensões orientadas a objetos, com classes, métodos, interfaces e espaços de nomes (PLCOPEN, [s. d.]).

3. Cite duas obsolescências do Anexo B da 3ª edição.

    ??? note "Resposta"
        Por exemplo, o literal octal e a Lista de Instruções (IL) (PLCOPEN, [s. d.]).

!!! note "Status de validação"
    Esta página não traz código. As afirmações estão ligadas a uma fonte.

Fontes: ver [Referências](../99-referencias/index.md).
