# Exemplo — Resolução completa

**Pedido do aluno:** "Resolve essa viga: biapoiada, 6 m, carga distribuída de 10 kN/m em todo o vão
e uma carga concentrada de 20 kN a 2 m do apoio A. Quero as reações, o DEC, o DMF e o momento máximo."

---

## 1. Dados
- L = 6 m
- q = 10 kN/m (uniforme, todo o vão)
- P = 20 kN, aplicada em x = a = 2 m (a partir de A)

## 2. Pede-se
Reações R_A e R_B; DEC e DMF; M_max e sua posição.

## 3. Hipóteses e convenções
- A: apoio de 2º gênero; B: apoio de 1º gênero **(hipótese adotada — confirme a vinculação)**.
- Sem cargas horizontais → R_Ax = 0.
- Eixo x de A para B. Cortante positivo: força à esquerda da seção para cima. Momento positivo:
  traciona a fibra inferior. Momentos em torno de A: anti-horário positivo.

## 4. Esquema
```
          P = 20 kN
            ↓
 q = 10 kN/m ↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓
 ▲═══════════════════════════════○
 A   |← 2 m →|                    B
     |←────────── 6 m ──────────→|
```

## 5. Fundamentação
Viga isostática → equações de equilíbrio da estática bastam: ΣFy = 0 e ΣM = 0.

## 6. Desenvolvimento

**Resultante da distribuída:** Q = q·L = 10 kN/m × 6 m = 60 kN, aplicada em L/2 = 3 m.

**ΣM_A = 0:**
$$R_B \cdot L - Q \cdot \tfrac{L}{2} - P \cdot a = 0$$
$$R_B = \frac{Q \cdot L/2 + P \cdot a}{L} = \frac{60 \cdot 3 + 20 \cdot 2}{6} = \frac{180 + 40}{6} = \frac{220}{6} = 36{,}67\ \text{kN}$$

**ΣFy = 0:**
$$R_A = Q + P - R_B = 60 + 20 - 36{,}67 = 43{,}33\ \text{kN}$$

**Cortante V(x):**
- 0 ≤ x < 2 m: V(x) = 43,33 − 10x → V(0) = 43,33 kN; V(2⁻) = 23,33 kN
- 2 < x ≤ 6 m: V(x) = 43,33 − 10x − 20 = 23,33 − 10x → V(2⁺) = 3,33 kN; V(6) = −36,67 kN

**Ponto de V = 0** (no 2º trecho): 23,33 − 10x = 0 → x = 2,333 m.

**Momento M(x):**
- 0 ≤ x ≤ 2 m: M(x) = 43,33x − 5x² → M(2) = 86,67 − 20 = 66,67 kN·m
- 2 ≤ x ≤ 6 m: M(x) = 43,33x − 5x² − 20(x − 2)

**M_max** em x = 2,333 m:
$$M = 43{,}33(2{,}333) - 5(2{,}333)^2 - 20(0{,}333) = 101{,}11 - 27{,}22 - 6{,}67 = 67{,}22\ \text{kN·m}$$

## 7. Resultado
- **R_A = 43,33 kN (↑); R_B = 36,67 kN (↑)**
- **M_max = 67,2 kN·m, em x = 2,33 m de A**

## 8. Verificação
1. **ΣFy:** 43,33 + 36,67 = 80 kN = 60 + 20 ✓
2. **Fechamento:** M(6) = 43,33·6 − 5·36 − 20·4 = 260 − 180 − 80 = 0 ✓
3. **Salto no DEC:** em x = 2 m, V cai de 23,33 para 3,33 kN → salto de 20 kN = P ✓
4. **Caso-limite:** com P = 0, R_A = R_B = 30 kN e M_max = qL²/8 = 45 kN·m (fórmula conhecida) ✓

## 9. Interpretação
A carga concentrada próxima de A desloca o momento máximo para a esquerda do meio do vão e aumenta
seu valor em relação aos 45 kN·m da carga uniforme isolada. Como V muda de sinal logo após a carga P,
o máximo fica um pouco à direita dela, e não sob ela.

**Erros comuns:** aplicar a resultante da distribuída no ponto errado; esquecer o salto de P no DEC;
supor que M_max está sempre no meio do vão.

## Visual
Gerar DEC e DMF rotulando 43,33; 23,33; 3,33;
−36,67 kN (DEC) e 66,67 e 67,22 kN·m (DMF).
