# Guia de contribuição

Obrigado por contribuir com o port comunitário do Yomih AI para Android.

> **English:** [Read this guide in English](CONTRIBUTING.en.md).

## Antes de começar

- Consulte as [Issues abertas](https://github.com/hostl9988-del/Yomih-AI-unofficial-port-to-Android-Yomih/issues) para evitar duplicar uma discussão ou trabalho existente.
- Explique com clareza o problema que deseja resolver ou a melhoria que propõe.
- Nunca envie tokens, senhas, credenciais, dados pessoais ou arquivos privados.
- Respeite a licença MIT e os direitos dos projetos de origem.

## Relatar um problema ou sugerir uma melhoria

1. Abra uma Issue usando o modelo apropriado.
2. Descreva o comportamento atual e o resultado esperado; inclua passos para reproduzir o problema quando aplicável.
3. Se for relevante, informe o modelo do dispositivo, a versão do Android e a versão do aplicativo.
4. Para mudanças grandes, converse sobre a abordagem na Issue antes de começar a implementação.

## Enviar uma alteração

1. Crie uma branch a partir de `main`.
2. Mantenha cada alteração pequena e focada em um único objetivo.
3. Use nomes claros e documente decisões que não sejam óbvias.
4. Teste as alterações antes de abrir um Pull Request e informe o que foi testado.
5. No Pull Request, explique o contexto, a solução e qualquer impacto para quem usa o projeto.

Exemplo de fluxo de trabalho:

```bash
git switch -c minha-melhoria
git add .
git commit -m "Melhora a compatibilidade com Android"
git push origin minha-melhoria
```

Capturas de tela ou vídeos podem ajudar na revisão de alterações visuais, mas não inclua informações pessoais ou sensíveis.
