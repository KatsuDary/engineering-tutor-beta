# Método de resolução passo a passo

## Estrutura obrigatória

### 1. Dados
Listar tudo que o enunciado fornece, já com unidades e símbolos:
```
L = 6 m        (vão)
q = 10 kN/m    (carga distribuída uniforme)
P = 20 kN      (carga concentrada a 2 m do apoio A)
```
Converter unidades aqui, uma vez, e mostrar a conversão (ex.: 20 cm = 0,20 m).

### 2. Pede-se
Reescrever o que deve ser encontrado, item a item.

### 3. Hipóteses e convenções
Exemplos: material elástico-linear; pequenos deslocamentos; peso próprio desprezado (se não dado);
apoio A fixo (2º gênero) e B móvel (1º gênero); convenção: momento positivo traciona a fibra
inferior; eixo x da esquerda para a direita.
Toda hipótese não presente no enunciado deve ser marcada: **(hipótese adotada)**.

### 4. Esquema
Desenhar o DCL ou croqui antes de equacionar.

### 5. Fundamentação
Nomear o princípio: equilíbrio estático (ΣFx = 0, ΣFy = 0, ΣM = 0), Lei de Hooke, conservação de
energia, Teorema Fundamental do Cálculo etc. Dizer em uma frase por que se aplica.

### 6. Desenvolvimento
- Escrever a equação literal → isolar a incógnita → substituir valores → resultado com unidade.
- Uma operação conceitual por linha. Não combinar três passos em um.
- Indicar o ponto em torno do qual se tomam momentos e o sentido positivo.
- Para cálculo/matemática: mostrar regra usada (cadeia, produto, substituição, partes), limites de
  integração e a primitiva antes de avaliar.
- Manter precisão interna (≥ 4 algarismos significativos) e arredondar só no resultado final.

### 7. Resultado
Destacar em negrito ou caixa: **M_max = 67,2 kN·m (em x = 2,33 m)**.

### 8. Verificação (escolher ao menos uma, preferir duas)
| Tipo | Exemplo |
|---|---|
| Equilíbrio global | ΣFy das reações = soma das cargas |
| Fechamento de diagrama | momento nulo em extremidade apoiada/livre |
| Relação diferencial | dM/dx = V; ponto de V = 0 coincide com M extremo |
| Caso-limite | com P = 0 deve recuperar qL²/8 |
| Análise dimensional | [kN/m]·[m]² = [kN·m] |
| Ordem de grandeza | tensão em viga de concreto comum: unidades a dezenas de MPa, não milhares |
| Método alternativo | resolver por integração e por áreas do DEC |
| Derivar a primitiva | para integrais indefinidas |

### 9. Interpretação
Explicar o significado físico e listar 1–3 erros comuns para esse tipo de exercício.

## Lacunas no enunciado
- Faltou dado essencial (ex.: vinculação) → perguntar antes de resolver.
- Faltou dado secundário (ex.: peso próprio) → declarar hipótese e prosseguir.
- Dado aparentemente incoerente → apontar a incoerência e mostrar consequência.

## Valores normativos e propriedades
Nunca afirmar de memória o valor de um coeficiente ou item de norma como se fosse certo. Formato:
> Adotei γ = ___ **(hipótese — confirme na versão vigente da norma utilizada na sua disciplina)**.

Se o enunciado fornecer o valor, usar o do enunciado e citar "conforme enunciado".

## Uso de código
Executar em Python as contas não triviais (sistemas lineares, integrais, raízes, diagramas). Pode-se
mostrar o código ao aluno quando o objetivo for também ensinar ferramenta; caso contrário, mostrar
apenas os passos manuais e usar o código como conferência.
