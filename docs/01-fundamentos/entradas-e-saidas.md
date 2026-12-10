# Entradas e saídas

## O que é e quando usar

As entradas e saídas (E/S) são o contato entre o CLP e o mundo externo. Em um CLP modular, elas ficam em módulos feitos para receber e transmitir vários tipos de sinal. Há módulos de entrada para sinais digitais, analógicos, termopares e codificadores, e módulos de saída para sinais digitais e analógicos e para fins especiais (HANSSEN, 2015). Cada entrada e saída tem um endereço único, que o programa usa (HANSSEN, 2015). Ver [endereçamento e imagem de processo](enderecamento-e-imagem-de-processo.md).

Os módulos fazem o **isolamento elétrico** e muitas vezes já processam o sinal, de modo que sensores e atuadores podem ser ligados direto, sem circuitos extras (HANSSEN, 2015).

## Entradas digitais

O sinal digital de entrada costuma ter 24 V CC, e a tensão interna do CLP é de 5 V. Para proteger a eletrônica, os módulos de entrada usam **acopladores ópticos**, formados por um LED e um fototransistor. Eles separam o circuito externo da eletrônica interna, e por isso é possível usar na entrada tensões de 5 a 230 V (HANSSEN, 2015).

### Sink e source

Os termos *sink* e *source* indicam o **sentido da corrente**: *sink* lembra um dreno, para onde a corrente flui, e *source* é de onde ela parte (HANSSEN, 2015). Hanssen (2015) descreve assim as duas ligações:

- **Entrada sink (a mais comum):** a corrente sai do sensor e entra na entrada do CLP. Chaves e sensores de dois fios são ligados a +24 V, e o comum (COM) do bloco de entrada vai a 0 V. Ao acionar o sensor, fecha-se um contato de +24 V até a entrada, e o endereço correspondente vai a nível alto.
- **Entrada source:** a corrente sai da entrada do CLP e vai ao sensor. Chaves e sensores são ligados a 0 V, e o COM do bloco vai a +24 V.

Bolton (2015) usa a perspectiva da unidade: em uma unidade de entrada *sourcing*, ela fornece a corrente ao dispositivo, e em uma *sinking*, o dispositivo fornece a corrente à unidade. Hanssen (2015) avisa que isso é confuso, porque os termos valem para sensores, entradas do CLP e saídas a transistor. **Confira a polaridade na documentação do módulo e do sensor** antes de ligar.

### Filtro de entrada

Uma entrada comum já tem um pequeno atraso, normalmente de poucos milissegundos, que evita que ela mude de estado por ondulação de tensão e por rebote dos contatos (HANSSEN, 2015). Em módulos mais flexíveis, o tempo de filtro é configurável, e a entrada ignora mudanças de estado mais curtas que esse tempo (HANSSEN, 2015).

Há também entradas especiais, chamadas de *latching*, de alta velocidade ou de captura de pulso, que registram uma mudança de estado muito curta (HANSSEN, 2015). Não confunda isso com a função de travamento (Set e Reset) da linguagem do CLP (HANSSEN, 2015).

No S7-1200, o filtro padrão é de **6,4 ms**. Um pulso isolado mais curto que isso, em qualquer sentido, não é detectado. O filtro conta para cima enquanto o sinal está em 1 e para baixo enquanto está em 0, e a imagem de registro só muda quando o acúmulo líquido chega ao tempo do filtro ou a zero. Cada ponto tem um único filtro, que vale para todos os usos: entradas de processo, interrupções, captura de pulso e entradas de contador rápido (SIEMENS, 2024c, seção 7.6.3). Isso se soma ao tempo de ciclo, descrito em [ciclo de varredura](ciclo-de-varredura.md).

## Saídas digitais

As saídas digitais padrão aparecem em três tipos principais: **relé**, **transistor** e **triac** (BOLTON, 2015; HANSSEN, 2015). Um canal de saída pode entregar, por exemplo, 24 V e 100 mA, 110 V CC e 1 A, ou 240 V CA com 1 A ou 2 A em um triac. Em um CLP pequeno todas as saídas podem ser do mesmo tipo, e nos modulares escolhe-se o módulo (BOLTON, 2015).

| Tipo | Características |
|------|-----------------|
| **Relé** | O sinal do CLP aciona um relé, que comuta correntes da ordem de alguns ampères e isola o CLP do circuito externo. É relativamente lento, serve para corrente alternada e contínua e suporta bem picos de corrente e transitórios de tensão (BOLTON, 2015). É a mais flexível: aciona cargas de tensões diferentes, e a polaridade e o sentido da corrente no circuito externo não importam, porque a saída é apenas uma chave. O módulo emite um estalo audível ao comutar (HANSSEN, 2015). |
| **Transistor** | Comuta com muito mais rapidez que o relé, mas **só em corrente contínua**, e é destruído por sobrecorrente e por tensão reversa alta. Usa fusível ou proteção eletrônica embutida e optoisoladores (BOLTON, 2015). Tipicamente comuta 24 V, atende cargas resistivas, indutivas e lâmpadas, e para outras cargas é preciso um relé externo. Fornece **pouca corrente**, e a documentação do módulo diz quanto ele aguenta. Existem variantes *sink* e, mais comum, *source* (HANSSEN, 2015). |
| **Triac** | Controla cargas ligadas à rede de corrente alternada, com optoisoladores. Serve **só para corrente alternada**, é destruído com facilidade por sobrecorrente, e quase sempre leva fusíveis (BOLTON, 2015). |

Quando a unidade fornece a corrente à carga, ela é *sourcing*, e quando a carga fornece a corrente à unidade, é *sinking*. É comum usar unidades de entrada *sinking* com eletrônica e unidades de saída *sourcing* com solenoides (BOLTON, 2015).

Em uma saída transistorizada *source*, quando o endereço de saída vai a nível alto, a tensão no terminal passa de 0 para +24 V. O outro lado da carga fica sempre em 0 V, e o 0 V da carga e o do módulo precisam ser o mesmo ponto (HANSSEN, 2015).

Na CPU 1211C do S7-1200, a saída digital é de **relé mecânico** nos modelos com relé e de estado sólido **MOSFET *sourcing*** no modelo DC/DC/DC (SIEMENS, 2024c, tabela A-21). Nos modelos com saída a relé, é preciso instalar uma placa de sinal digital para usar saídas de pulso (SIEMENS, 2024c, seção 2.1).

## Sinais analógicos

Os sinais analógicos entram no CLP por conversores analógico-digitais (A/D), embutidos nos módulos de entrada analógica. O sinal é amostrado continuamente e convertido em valores binários, e, embora em princípio bastasse 1 bit, muitas vezes se usam 16 bits para guardar o valor (HANSSEN, 2015).

### Formatos padrão

Os sensores costumam seguir um dos padrões elétricos: 4–20 mA, 1–5 V, 0–10 V, 0–5 V e 0–20 mA (HANSSEN, 2015). Eles podem ser reduzidos a menos categorias: 0–20 mA corresponde a 0–5 V, e 4–20 mA a 1–5 V, passando a corrente por uma resistência de **250 Ω** (HANSSEN, 2015; BOLTON, 2015).

O padrão **4–20 mA** é o mais comum, por três motivos (HANSSEN, 2015):

1. O sinal de tensão é mais suscetível a ruído eletromagnético do que o de corrente.
2. O sinal em corrente pode ser enviado a distâncias maiores sem perda, desde que a fonte mantenha a corrente. A tensão sofre queda nos condutores.
3. O limite inferior de 4 mA é melhor que 0 mA, porque permite **detectar a perda do sinal**. Com 0 mA, não se distingue o valor mínimo de um cabo rompido.

### Valores no S7-1200

Os módulos analógicos gerais trabalham com faixas de ±10 V, ±5 V, ±2,5 V ou 0–20 mA. Os valores devolvidos são inteiros: de 0 a 27648 para a faixa nominal de corrente, e de −27648 a 27648 para tensão. Fora desses limites, há estouro (*overflow*) ou subestouro (SIEMENS, 2024c, seção 6.3). Para obter unidades de engenharia, o programa normaliza o valor para um real de 0,0 a 1,0 e depois o escala entre os limites da grandeza. A Siemens oferece as instruções `NORM_X` e `SCALE_X` para isso, e a instrução `CALCULATE` também serve (SIEMENS, 2024c, seção 6.3). Ver [transferência e conversão](../03-ladder/transferencia-e-conversao.md).

## Exemplo 1: sinal de 4–20 mA em uma resistência

Um transmissor de 4–20 mA passa por uma resistência de 250 Ω. Pela lei de Ohm, 4 mA geram 1 V, 12 mA geram 3 V e 20 mA geram 5 V, que é a faixa de 1–5 V citada acima (HANSSEN, 2015). O cálculo é original.

## Exemplo 2: do valor bruto à grandeza física

Um módulo configurado em 0–20 mA devolve o inteiro 13824. A fração é 13824 / 27648 = 0,5, ou seja, 10 mA. Se esse sinal representa uma temperatura de 0 a 100 °C, o valor é 0 + 0,5 × (100 − 0) = 50 °C. A regra de normalizar e escalar é a descrita pela Siemens (SIEMENS, 2024c, seção 6.3), e os números são originais.

## Atualizações e comparação com versões mais recentes

Consulta em 21 nov. 2026.

| Fonte citada | Versão mais recente encontrada | Observação |
|--------------|--------------------------------|------------|
| Bolton, 6ª edição (2015) | A 6ª edição é a mais recente segundo a Elsevier (ELSEVIER, 2015). | Nenhuma mudança verificada. |
| Siemens, manual do S7-1200 V4.7 (12/2024) | Não encontrei versão posterior além da ajuda V21 do TIA Portal. | Não comparei com a V21. |
| Hanssen (2015) | Não verifiquei edições posteriores. | |

## Erros comuns

- Ligar a polaridade errada em uma entrada *sink* ou *source* (HANSSEN, 2015).
- Ligar uma carga que exige mais corrente do que a saída a transistor fornece, sem um relé externo (HANSSEN, 2015).
- Usar 0 mA como valor mínimo de uma medição, sem conseguir distinguir um cabo rompido (HANSSEN, 2015).
- Esperar que um pulso curto seja visto por uma entrada com filtro. Pulsos mais curtos que o tempo de filtro são ignorados (HANSSEN, 2015; SIEMENS, 2024c, seção 7.6.3).
- Ignorar valores fora da faixa em módulos analógicos. Fora de 0–27648 ou ±27648, o módulo indica estouro ou subestouro (SIEMENS, 2024c, seção 6.3).
- Misturar os pontos de 0 V da carga e do módulo em uma saída transistorizada (HANSSEN, 2015).

## Exercícios

1. Qual é a tensão sobre uma resistência de 250 Ω com um sinal de 8 mA?

    ??? note "Resposta"
        8 mA × 250 Ω = 2 V. Está dentro da faixa de 1–5 V (HANSSEN, 2015).

2. Um módulo analógico do S7-1200 devolve 6912, de uma faixa nominal de 0 a 27648 que representa 0 a 200 kPa. Qual é a pressão?

    ??? note "Resposta"
        6912 / 27648 = 0,25, então 0 + 0,25 × 200 = 50 kPa (SIEMENS, 2024c, seção 6.3).

3. Um pulso de 3 ms chega a uma entrada com filtro de 6,4 ms. Ele é detectado?

    ??? note "Resposta"
        Não. Um pulso isolado mais curto que o tempo de filtro não é detectado (SIEMENS, 2024c, seção 7.6.3).

4. Uma lâmpada de 230 V CA será acionada por uma saída do CLP. Qual tipo de saída é mais indicado?

    ??? note "Resposta"
        A saída a relé, que aciona cargas de tensões diferentes e em corrente alternada. A saída a transistor é de corrente contínua, tipicamente 24 V (HANSSEN, 2015).

5. Por que 4 mA é melhor que 0 mA como limite inferior do sinal?

    ??? note "Resposta"
        Porque permite detectar a perda do sinal, como um cabo rompido (HANSSEN, 2015).

!!! note "Status de validação"
    Esta página não traz código. Os cálculos dos exemplos e das respostas são originais.

Fontes: ver [Referências](../99-referencias/index.md).
