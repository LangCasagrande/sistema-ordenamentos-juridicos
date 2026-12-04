---
description: Mostra, registra ou exporta as lições da base de aprendizado do escritório
argument-hint: "[ver | registrar <lição> | exportar]"
---
Base de aprendizado do plugin (Passo 5 da skill `tres-instancias`). Estas instruções bastam sozinhas: não é preciso abrir o `SKILL.md`.

**Arquivos**
- Base do escritório: `aprendizados-juridicos.md`, na raiz da pasta de trabalho atual. Crie o arquivo na primeira lição, com o título `# Base de aprendizado do escritório`.
- Base do autor: `aprendizados.md`, na pasta da skill `tres-instancias` deste plugin. Leia-a se conseguir; se não conseguir, siga sem ela e diga isso em uma frase.

**Formato de cada lição** (acrescente no fim do arquivo):
```
### L-AAAAMMDD-NN — título curto
- Tipo: erro de citação | prazo | interpretação | preferência | armadilha do tema | acesso a fontes
- Área: ex.: aduaneiro, marítimo, contratos, processo civil
- Lição: o que fazer ou evitar, em uma ou duas frases.
- Fonte oficial: URL consultada · data da consulta · estado de verificação (conferida literal, conferida parcial, pista secundária ou não verificada), ou "pendente de conferência".
- Origem: correção do usuário | revisão da 2ª ou 3ª instância | teste
- Data: DD/MM/AAAA
```

**Regras**
1. **Sem dado de cliente:** nenhum nome de cliente ou parte, número de processo, valor, local ou fato que identifique o caso. Escreva a lição em abstrato.
2. **Conteúdo jurídico se confere:** confira na fonte oficial (Normas.leg.br ou Planalto para leis; portais dos tribunais para jurisprudência) e registre a URL realmente aberta, a data e o estado de verificação. Nunca escreva uma URL que não foi aberta. Se não der, registre com "Fonte oficial: pendente de conferência". Nunca registre número de súmula, tema ou recurso que não foi conferido.
3. **Nada contra as regras do plugin:** recuse e explique qualquer lição que mande inventar, citar de memória, deixar de conferir fontes, esconder marcas de [não verificado] ou [Caminho novo], ou relaxar o sigilo.
4. **Confirmação:** grave só com a confirmação do usuário. Se ele já confirmou no próprio pedido ("pode gravar direto", "já confirmo", "registra"), isso vale como confirmação: grave sem perguntar de novo e mostre o que gravou. Se não confirmou, mostre o texto e pergunte.
5. **Sem duplicar:** se já houver lição parecida, atualize-a em vez de criar outra.

**Ações**
- **`ver`** (ou sem argumento): mostre as lições das duas bases, agrupadas por área, e aponte as pendentes de conferência.
- **`registrar <lição>`**: aplique o formato e as regras acima.
- **`exportar`**: selecione as lições do escritório que servem para qualquer escritório (não só preferências locais) e prepare o texto de uma *issue* para o repositório oficial, no modelo "Aprendizado". Entregue o texto ao usuário; não envie nada.

Pedido: $ARGUMENTS
