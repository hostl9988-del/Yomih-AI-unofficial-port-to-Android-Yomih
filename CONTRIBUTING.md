# Guia de contribuição

Obrigado por ajudar a melhorar o Yomih AI para Android.

## Antes de começar

- procure issues abertas para evitar trabalho duplicado;
- descreva claramente o problema ou a funcionalidade;
- não envie chaves, credenciais, dados pessoais ou arquivos privados;
- respeite a licença MIT e os direitos dos projetos de origem.

## Sugerir uma alteração

1. abra uma issue com um título objetivo;
2. informe o comportamento atual e o comportamento esperado;
3. quando aplicável, inclua modelo do celular, versão do Android e logs;
4. aguarde uma confirmação antes de iniciar mudanças grandes.

## Enviar código

1. crie uma branch a partir da `main`;
2. faça alterações pequenas e relacionadas;
3. mantenha nomes e comentários claros;
4. teste a alteração antes de abrir o Pull Request;
5. descreva o que mudou e como ela foi validada.

Exemplo de fluxo:

```bash
git switch -c minha-melhoria
git add .
git commit -m "Melhora compatibilidade com Android"
git push origin minha-melhoria
```

Pull Requests devem incluir contexto suficiente para revisão e, quando possível, capturas de tela ou vídeos de mudanças visuais.
