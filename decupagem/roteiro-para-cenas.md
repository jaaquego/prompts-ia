# Decupar roteiro em cenas

Variáveis: `<roteiro>` · `<número de cenas>` · `<formato final>`

---

Quebre o roteiro abaixo em <número de cenas> cenas. Para cada cena, devolva:

1. **Trecho do texto** que a cena cobre (literal, sem reescrever)
2. **O que aparece na tela** em uma frase
3. **Prompt de imagem** pronto para colar
4. **Prompt de animação** pronto para colar
5. **Duração estimada** em segundos

Regras: a soma das durações tem que bater com o tempo de leitura do roteiro.
Nenhuma cena passa de 6 segundos. Formato final: <formato final>.

Roteiro:
<roteiro>

---

## Notas de uso

- Pedir o trecho literal na saída evita o erro mais caro: o modelo reescreve o
  roteiro achando que está ajudando e a locução não bate mais com a imagem.
- Teto de 6 segundos por cena existe porque o gerador perde consistência depois
  disso.
