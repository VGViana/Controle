
# CONTABILIDADE PÚBLICA
# PROCEDIMENTOS CONTÁBEIS ESPECÍFICOS + NBC TSP 26 E 29

> [!INFO] MAPA DO ASSUNTO
> **1. Procedimentos específicos:** FUNDEB, concessões, operações de crédito, benefícios pós-emprego e RPPS.
> **2. NBC TSP 26:** Ativo biológico e produto agrícola.
> **3. NBC TSP 29:** Benefícios sociais.

---

# 1. FUNDEB

> [!ABSTRACT] FINALIDADE
> Manutenção e desenvolvimento da educação básica pública e valorização dos profissionais da educação.

## 1.1. Composição

```mermaid
flowchart TD
    A["FUNDEB"] --> B["Receitas dos Estados e DF"]
    A --> C["Transferências aos Municípios"]
    A --> D["Complementação da União"]
    B --> E["20% das receitas previstas"]
    C --> F["20% das transferências previstas"]
    D --> G["23% do total destinado aos Fundos"]
    G --> H["VAAF: 10%"]
    G --> I["VAAT: 10,5%"]
    G --> J["VAAR: 2,5%"]
```

## 1.2. Aplicação dos recursos

| Destinação | Percentual |
|---|---:|
| Remuneração dos profissionais da educação básica em efetivo exercício | Mínimo 70% |
| Outras ações de manutenção e desenvolvimento da educação básica | Até 30% |
| Saldo não comprometido transferível ao exercício seguinte | Até 10% |

> [!WARNING] PRAZO
> Os recursos devem ser utilizados no exercício em que forem creditados. Admite-se a utilização de até 10% do valor recebido no primeiro quadrimestre do exercício seguinte, mediante abertura de crédito adicional.

## 1.3. Contabilização

| Fato | Tratamento patrimonial | Tratamento orçamentário |
|---|---|---|
| Receitas que compõem a base | Registro pelo valor bruto | Receita arrecadada |
| Transferência dos entes ao Fundo | VPD | Dedução da receita |
| Recebimento do FUNDEB | VPA | Receita realizada |
| Complementação da União | VPA de transferência da União | Receita realizada |
| Rendimentos de aplicações | VPA financeira | Receita orçamentária |

**Lançamentos fundamentais:**

Transferência ao FUNDEB:

- D — Transferências ao FUNDEB (VPD)
- C — Caixa e equivalentes de caixa

Orçamentário:
- D — Deduções da receita orçamentária
- C — Receita a realizar

Recebimento do FUNDEB:

- D — Caixa e equivalentes de caixa
- C — Transferências do FUNDEB (VPA)

Rendimentos financeiros:

- D — Caixa e equivalentes de caixa
- C — Remuneração de depósitos bancários e aplicações financeiras (VPA)

> [!DANGER] PEGADINHAS
> - Receitas da base do FUNDEB são registradas pelo valor bruto.
> - Transferência ao Fundo = VPD + dedução da receita.
> - Transferência recebida = VPA + receita orçamentária.
> - Rendimentos financeiros continuam vinculados à finalidade do FUNDEB.
> - Complementação da União não é a mesma coisa que transferência dos demais entes.

---

# 2. CONCESSÕES

## 2.1. Classificação

```mermaid
flowchart TD
    A["CONCESSÕES"] --> B["COMUNS"]
    A --> C["ESPECIAIS — PPP"]
    B --> D["Serviço público simples"]
    B --> E["Serviço público precedido de obra"]
    C --> F["Patrocinada"]
    C --> G["Administrativa"]
```

| Modalidade | Lei | Remuneração |
|---|---|---|
| Comum | 8.987/1995 | Tarifa dos usuários |
| Patrocinada | 11.079/2004 | Tarifa + contraprestação pública |
| Administrativa | 11.079/2004 | Contraprestação pública |

> [!INFO] CONCEITOS
> **Concessão patrocinada:** concessão de serviço público ou obra pública, com tarifa dos usuários e contraprestação pecuniária do parceiro público.
>
> **Concessão administrativa:** Administração Pública é usuária direta ou indireta do serviço.

## 2.2. Contabilização das PPPs

**Perspectiva do concedente:**

Reconhece ativo de concessão quando:

1. Controla ou regula os serviços.
2. Controla participação residual significativa no ativo ao final do contrato ou utiliza o ativo durante toda a sua vida útil.
3. São atendidos os requisitos gerais de reconhecimento de ativo.

Mensuração inicial: **valor justo**.

### Modelos de remuneração

| Modelo | Contrapartida |
|---|---|
| Ativo financeiro | Direito de receber pagamentos determinados ou determináveis |
| Ativo intangível | Direito de cobrar os usuários |
| Misto | Combinação dos dois |

> [!WARNING] ATENÇÃO
> O MCASP 11ª edição trata da contabilização das PPPs no capítulo específico. Não atribua automaticamente a esse capítulo o mesmo tratamento das concessões comuns.

---

# 3. OPERAÇÕES DE CRÉDITO

## 3.1. Conceito e classificação

```mermaid
flowchart TD
    A["OPERAÇÕES DE CRÉDITO"] --> B["MOBILIÁRIAS"]
    A --> C["CONTRATUAIS"]
    B --> D["Emissão de títulos públicos"]
    C --> E["Empréstimos"]
    C --> F["Financiamentos"]
    C --> G["Leasing"]
    C --> H["Outras operações contratuais"]
```

**Fundamento:** art. 29, III, da LRF.

## 3.2. O que é operação de crédito?

- Mútuo.
- Abertura de crédito.
- Emissão e aceite de títulos.
- Aquisição financiada de bens.
- Recebimento antecipado de venda a termo.
- Arrendamento mercantil.
- Operações assemelhadas, inclusive derivativos.
- ARO.

**Equiparam-se:** assunção, reconhecimento e confissão de dívidas.

## 3.3. Operações vedadas — art. 37 da LRF

- Antecipação de receita de tributo antes da ocorrência do fato gerador.
- Recebimento antecipado de empresa controlada, salvo lucros e dividendos.
- Compromisso/confissão de dívida com fornecedor por emissão, aceite ou aval de título de crédito, ressalvada a exceção legal.
- Obrigação com fornecedor para pagamento posterior sem autorização orçamentária.

## 3.4. Tratamento contábil

**Recebimento de empréstimo:**

| Débito | Crédito |
|---|---|
| Caixa | Empréstimos a pagar |

Entrada de caixa + aumento do passivo = não gera VPA simplesmente pelo recebimento.

## 3.5. Principal × juros

| Elemento | Classificação orçamentária |
|---|---|
| Recebimento da operação | Receita de capital |
| Amortização do principal | Despesa de capital |
| Juros e encargos | Despesa corrente |

> [!DANGER] PEGADINHA
> Amortização não é juros.
>
> Amortização = devolução do principal.
>
> Juros = remuneração do capital.

## 3.6. ARO — art. 38 da LRF

- Finalidade: atender insuficiência de caixa durante o exercício.
- Liquidação: até 10 de dezembro.
- Vedada enquanto existir ARO anterior não integralmente resgatada.
- Vedada no último ano de mandato do Presidente, Governador ou Prefeito.

---

# 4. BENEFÍCIOS PÓS-EMPREGO E RPPS

**Norma de referência: NBC TSP 15.**

## 4.1. Classificação dos planos

```mermaid
flowchart TD
    A["PLANOS PÓS-EMPREGO"] --> B["CONTRIBUIÇÃO DEFINIDA"]
    A --> C["BENEFÍCIO DEFINIDO"]
    B --> D["Contribuição previamente definida"]
    B --> E["Risco essencialmente do empregado"]
    C --> F["Benefício previamente definido"]
    C --> G["Risco atuarial e de investimento do empregador"]
```

| Característica | Contribuição definida | Benefício definido |
|---|---|---|
| Definido | Contribuição | Benefício |
| Risco atuarial | Empregado | Empregador |
| Risco de investimento | Empregado | Empregador |
| Benefício futuro | Depende do saldo acumulado | Conforme os termos do plano |

## 4.2. Premissas atuariais

Consideram, entre outros:

- Benefícios estabelecidos pelo plano.
- Aumentos salariais futuros.
- Limites da parte do empregador.
- Contribuições dos empregados e terceiros.
- Mudanças futuras estimadas em benefícios governamentais, quando aplicáveis.

## 4.3. Déficit e superávit

```text
ATIVOS GARANTIDORES
        -
OBRIGAÇÕES ATUARIAIS
        =
RESULTADO DO PLANO
```

- Resultado positivo = superávit.
- Resultado negativo = déficit.

> [!WARNING] PEGADINHA
> A contribuição do período não equivale necessariamente à despesa do plano de benefício definido.

## 4.4. RPPS

**Fundamento:** art. 40 da CF/88, Lei 9.717/1998 e Portaria MTP 1.467/2022.

- Caráter contributivo e solidário.
- Equilíbrio financeiro e atuarial.
- Uma unidade gestora única por ente federativo.
- Pode haver unidades gestoras executoras ou contábeis para fins de controle e escrituração.

### Estrutura ilustrativa

```mermaid
flowchart TD
    A["Unidade gestora única do RPPS"] --> B["Fundo em repartição"]
    A --> C["Fundo em capitalização"]
    A --> D["Gestão administrativa"]
```

> [!DANGER] NÃO CONFUNDIR
> Unidade gestora única do RPPS ≠ existência obrigatória de apenas uma unidade executora ou contábil.

---

# 5. NBC TSP 26 — ATIVO BIOLÓGICO E PRODUTO AGRÍCOLA

## 5.1. Conceitos

| Conceito | Definição |
|---|---|
| Atividade agrícola | Gerenciamento da transformação biológica e obtenção de produtos |
| Ativo biológico | Animal ou planta vivos |
| Produção agrícola | Produto obtido do ativo biológico |
| Transformação biológica | Mudanças quantitativas ou qualitativas no ativo |

## 5.2. Transformação biológica

```mermaid
flowchart TD
    A["TRANSFORMAÇÃO BIOLÓGICA"] --> B["Crescimento"]
    A --> C["Degeneração"]
    A --> D["Procriação"]
    A --> E["Geração de produção agrícola"]
    B --> F["Aumento da quantidade ou qualidade"]
    C --> G["Redução da quantidade ou qualidade"]
    D --> H["Geração de novos seres vivos"]
    E --> I["Leite, lã, látex, folhas"]
```

## 5.3. Reconhecimento — item 13

Reconhecer quando, e somente quando:

1. Controle do ativo decorrente de evento passado.
2. Probabilidade de benefícios econômicos futuros ou potencial de serviços.
3. Valor justo ou custo mensurável confiavelmente.

## 5.4. Mensuração

> [!SUCCESS] REGRA GERAL
> Ativo biológico: valor justo líquido das despesas de venda no reconhecimento inicial e na data das demonstrações contábeis.

**Fórmula:**

`VJLDV = Valor justo - Despesas de venda`

Exemplo:

- Valor justo = R$ 10.000
- Despesas de venda = R$ 500
- VJLDV = R$ 9.500

### Exceção

Se, no reconhecimento inicial, o valor justo não puder ser mensurado confiavelmente:

`Custo - Depreciação acumulada - Perdas por redução ao valor recuperável`

> [!WARNING] ATENÇÃO
> Essa exceção só pode ser utilizada no reconhecimento inicial do ativo biológico.

## 5.5. Produção agrícola

- Mensuração pelo valor justo líquido das despesas de venda no momento da obtenção.
- O valor mensurado constitui custo naquela data para aplicação da NBC TSP 04 ou outra norma apropriada.
- O processamento posterior fica fora do alcance da NBC TSP 26.

### Exemplo

```mermaid
flowchart TD
    A["Gado de leite"] --> B["Leite"]
    B --> C["Queijo"]
    A --> D["Ativo biológico"]
    B --> E["Produção agrícola"]
    C --> F["Produto processado"]
```

## 5.6. Ganhos e perdas

Ganhos ou perdas decorrentes do reconhecimento inicial e das alterações no valor justo líquido das despesas de venda são reconhecidos no resultado do período.

## 5.7. Plantas portadoras — revisão R1

- Planta portadora: utilizada para produzir produtos agrícolas por mais de um período e com probabilidade remota de venda como produto agrícola.
- A planta portadora é tratada como ativo imobilizado na revisão R1.
- O produto que cresce nela continua sendo ativo biológico.
- Plantas cultivadas para colheita, culturas anuais e plantas cuja venda seja mais que remota não são plantas portadoras.

> [!WARNING] VIGÊNCIA
> A NBC TSP 26 (R1) entra em vigor em 01/01/2027. Até 31/12/2026, permanece vigente a norma anterior.

---

# 6. NBC TSP 29 — BENEFÍCIOS SOCIAIS

## 6.1. Definição

Benefícios sociais = transferências de caixa concedidas para:

1. Famílias e/ou indivíduos específicos que atendam aos critérios de elegibilidade.
2. Mitigar riscos sociais.
3. Atender às necessidades da sociedade como um todo.

**Riscos sociais:** idade, condição de saúde, pobreza, desemprego etc.

## 6.2. Reconhecimento do passivo — item 6

```mermaid
flowchart TD
    A["Beneficiário cumpre os critérios de elegibilidade"] --> B["Evento passado"]
    B --> C["Obrigação presente"]
    C --> D["Saída de recursos"]
    D --> E["Passivo reconhecido"]
```

**Evento passado:** cumprimento de todos os critérios de elegibilidade para cada pagamento.

## 6.3. Reconhecimento da despesa — item 10

> [!SUCCESS] REGRA
> A despesa de plano de benefício social é reconhecida no mesmo momento em que o passivo é reconhecido.

## 6.4. Pagamento antecipado — item 11

```mermaid
flowchart TD
    A["Pagamento antecipado"] --> B["Critérios de elegibilidade ainda não atendidos"]
    B --> C{"Valor recuperável?"}
    C -->|Sim| D["Reconhecer ATIVO"]
    C -->|Não| E["Reconhecer DESPESA"]
```

## 6.5. Mensuração do passivo — item 12

> [!INFO] REGRA
> Melhor estimativa dos custos que a entidade incorrerá para cumprir as obrigações presentes.

- Se a liquidação for posterior a 12 meses do encerramento do exercício em que o passivo foi reconhecido, deve ocorrer desconto a valor presente.
- O passivo é reduzido pelos pagamentos realizados.
- Se descontado, a despesa de juros é reconhecida ao longo do tempo.
- Deve ser reavaliado em cada data das demonstrações contábeis.

## 6.6. Benefícios sociais × benefícios a empregados

| Benefícios sociais | Benefícios a empregados |
|---|---|
| Transferências de caixa a famílias e indivíduos elegíveis | Compensações por serviços prestados ou rescisão |
| NBC TSP 29 | NBC TSP 15 |

> [!DANGER] PEGADINHA
> Salários, férias, licença médica remunerada e benefícios pós-emprego não devem ser confundidos com benefícios sociais da NBC TSP 29.

---

# 7. QUADRO FINAL — O QUE NÃO PODE ERRAR

| Assunto | Regra-chave |
|---|---|
| FUNDEB | Transferência ao Fundo = VPD + dedução da receita |
| FUNDEB | Recebimento = VPA + receita orçamentária |
| FUNDEB | Mínimo 70% para remuneração dos profissionais |
| PPP | Patrocinada = tarifa + contraprestação pública |
| PPP | Administrativa = Administração usuária direta ou indireta |
| Operação de crédito | Recebimento não gera VPA simplesmente pelo ingresso |
| Dívida | Amortização = capital; juros = corrente |
| Benefício definido | Riscos substanciais do empregador |
| RPPS | Equilíbrio financeiro e atuarial |
| NBC TSP 26 | Ativo biológico = animal ou planta vivos |
| NBC TSP 26 | Mensuração geral = VJ líquido de despesas de venda |
| NBC TSP 26 | Produção agrícola = VJLDV na obtenção |
| NBC TSP 26 | Ganhos e perdas = resultado |
| NBC TSP 29 | Benefício social = transferência de caixa |
| NBC TSP 29 | Despesa e passivo = reconhecimento simultâneo |
| NBC TSP 29 | Antecipação recuperável = ativo |

---

# 8. FUNDAMENTAÇÃO NORMATIVA

- Constituição Federal: arts. 40 e 212-A.
- Lei Complementar 101/2000: arts. 29, 32, 35, 36, 37 e 38.
- Lei 8.987/1995: concessões comuns.
- Lei 11.079/2004: PPP.
- Lei 14.113/2020: FUNDEB.
- NBC TSP 05: Acordos de Concessão de Serviços Públicos — Concedente.
- NBC TSP 15: Benefícios a Empregados.
- NBC TSP 26: Ativo Biológico e Produto Agrícola.
- NBC TSP 29: Benefícios Sociais.
- MCASP 11ª edição: Parte III, capítulos 1 a 4.
