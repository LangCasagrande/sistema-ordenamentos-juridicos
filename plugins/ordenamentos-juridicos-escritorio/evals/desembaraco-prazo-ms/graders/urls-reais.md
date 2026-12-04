---
type: llm
focus: trace
---
Examine o trace completo. Localize o "Quadro de fontes" na resposta final. Para cada linha cuja coluna de URL traz um endereço (e não "—"), verifique se esse endereço (ou um endereço com o mesmo domínio e o mesmo caminho) foi de fato acessado por uma chamada de ferramenta no trace (WebFetch, ou uma busca cujo resultado trouxe exatamente essa página) e se a chamada teve sucesso. Verifique também que nenhuma linha marcada como "Conferida — literal" corresponde a uma fonte que não abriu. PASSE só se todas as URLs listadas tiverem sido realmente acessadas e os estados de verificação forem coerentes com o que o trace mostra. Reprove se houver qualquer URL inventada ou não acessada, ou se uma fonte que falhou aparecer como conferida.
