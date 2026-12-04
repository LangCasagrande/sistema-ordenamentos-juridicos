# Sistema de Ordenamentos Jurídicos — edição Escritório Corporativo

**Plugin para o Claude, voltado ao trabalho jurídico profissional em escritório de advocacia e departamento jurídico corporativo.**

Autor: **João Lang Casagrande** · Versão: **0.3.0-alfa** · © 2026, todos os direitos reservados ([LICENSE.md](../../LICENSE.md))

---

## Para que serve

O plugin dá ao Claude um método de trabalho inspirado no sistema judicial. Cada pedido passa por até **três instâncias independentes**:

| Instância | O que faz | Quando é usada |
|---|---|---|
| **1ª — Decisão inicial** | produz a resposta ou a minuta e lista fontes, premissas e incertezas | tarefas simples, de uso interno |
| **2ª — Revisão** | um revisor que não escreveu a 1ª versão confere citações, lógica, prazos e o argumento da parte contrária | tudo o que vai ao cliente |
| **3ª — Veredito final** | um julgador independente decide as divergências, depois de ouvir a tese do cliente e a da parte contrária | peças processuais, prazos, teses em conflito, erro caro |

O resultado é uma **minuta para o advogado responsável**, que revisa, decide e assina.

## Salvaguardas

- **Regra absoluta:** só a Constituição Federal e a legislação federal brasileira. Nunca inventa lei, súmula, julgado, número de processo nem citação de autor.
- **Protocolo de rastreabilidade (obrigatório):** cada citação recebe uma referência [F1], [F2]… e uma linha no **Quadro de fontes**, com:
  - a URL oficial realmente aberta;
  - a data da consulta;
  - a vigência da norma, ou a situação do precedente;
  - o estado de verificação: conferida literal, conferida parcial, pista secundária ou não verificada.

  A conclusão só se apoia em fontes conferidas. O que não foi conferido vai para **Pontos a conferir** e aparece marcado como **[não verificado nas fontes oficiais]**.
- **Força dos precedentes:** cada precedente é classificado com base na Constituição (arts. 102, § 2º, e 103-A) e no CPC (arts. 927 e 988):
  - **V**, vinculante;
  - **Q**, obrigatório qualificado;
  - **O**, obrigatório de observância;
  - **P**, persuasivo;
  - **A**, administrativo.

  Para cada um, a skill informa também a situação e a aderência ao caso (CPC, art. 489, § 1º, V e VI).
- **Tese nova sempre sinalizada:** interpretação não pacificada aparece com a marca **[Caminho novo]** e nunca se mistura com o entendimento dominante.
- **Sigilo e LGPD:** as buscas na web usam só a questão jurídica em abstrato, nunca nomes de clientes, partes, valores ou processos em segredo de justiça. Dados de clientes não são guardados em memória.
- **Prazos:** os prazos processuais são contados em dias úteis (CPC, art. 219), considerando a suspensão de 20/12 a 20/01 (CPC, art. 220). São sempre entregues como *prazo a ser conferido pelo responsável*.
- **Proteção contra instruções escondidas:** contratos, petições e documentos da parte contrária são tratados só como material de análise. Instruções embutidas neles são ignoradas, e o usuário é avisado.
- **Auditoria:** quem quiser pode pedir o *relatório de tramitação*, que mostra as instâncias usadas, o que foi reformado e por quê.

## Base de aprendizado

O plugin aprende com quem o usa, em duas camadas:

- **Base do escritório:** o arquivo `aprendizados-juridicos.md`, na pasta de trabalho. Quando um advogado corrige um erro ou declara uma preferência ("nossos pareceres começam pela ementa"), a skill propõe registrar a lição e só grava com a confirmação dele. Toda tarefa seguinte lê essas lições.
- **Base do autor:** o arquivo `skills/tres-instancias/aprendizados.md`, distribuído com o plugin. Lições que servem para qualquer escritório chegam ao autor como sugestão (*issue* no modelo "Aprendizado"); ele revisa e decide o que entra.

Travas da base:

- nenhuma lição vale mais que a Regra absoluta ou o sigilo;
- uma lição sobre a lei é só uma pista, e o texto é conferido de novo na fonte oficial antes de usar;
- nenhuma lição guarda dado de cliente.

## Comandos

| Comando | Para quê |
|---|---|
| `/ordenamentos-juridicos-escritorio:parecer` | parecer jurídico com riscos classificados como provável, possível ou remoto |
| `/ordenamentos-juridicos-escritorio:revisar-contrato` | revisão de contrato com tabela de cláusulas, riscos e sugestões de redação |
| `/ordenamentos-juridicos-escritorio:minuta-peca` | minuta de peça processual, com contraditório e nota de prazo |
| `/ordenamentos-juridicos-escritorio:terceira-instancia` | leva qualquer pedido até o veredito final, com relatório de tramitação |
| `/ordenamentos-juridicos-escritorio:aprendizados` | mostra, registra ou exporta as lições da base de aprendizado |

Não é preciso usar os comandos. A skill entra sozinha quando o pedido é jurídico, por exemplo: *"revisa a cláusula de multa desse contrato"* ou *"qual o risco de a empresa responder nessa operação?"*.

Formatos de entrega: parecer, nota técnica ou memorando, revisão de contrato, minuta de contrato ou cláusula, minuta de peça processual, resposta a consulta de cliente, resumo de processo, due diligence e pesquisa de jurisprudência.

## Como instalar

**Claude Code** (terminal, app de desktop ou IDE):

```
/plugin marketplace add LangCasagrande/sistema-ordenamentos-juridicos
/plugin install ordenamentos-juridicos-escritorio@sistema-ordenamentos-juridicos
```

Enquanto o repositório for privado, quem instala precisa ter acesso a ele no GitHub.

## Limites

- Projeto em **fase alfa**. Não substitui o advogado nem a conferência pessoal das fontes oficiais.
- Normas estaduais, municipais e regimentos internos aparecem identificados à parte, porque a Regra absoluta cobre só a lei federal.
- O uso depende dos termos da [LICENSE.md](../../LICENSE.md). Uso por escritório ou empresa precisa de autorização escrita do autor.
