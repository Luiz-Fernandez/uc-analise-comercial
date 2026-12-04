# Páginas da Análise Comercial (Luiz Closer)

Site estático: só HTML, vídeo e imagem. Não precisa de build nem de servidor especial; sobe a pasta
inteira como está (os caminhos são relativos: `vid/`, `web/`).

## As páginas

| Arquivo | O que é |
|---|---|
| `pagina-a.html` | Página de vendas da Análise Comercial, versão A |
| `pagina-b.html` | Página de vendas, versão B (teste A/B com a A) |
| `quiz.html` | Quiz "Nota do Seu Comercial", aberto pelos botões da A e da B (`quiz.html#comecar`) |
| `quiz-analise.html` | Mesmo quiz, link direto para anúncio |
| `quiz-analise-7.html` | Quiz com 7 perguntas, link direto para anúncio |

A A e a B chamam `quiz.html`; se mudar o nome dele, troque os links nas duas.

## O que falta ligar (está comentado no código do quiz, procure por "GANCHO")

1. **GANCHO META**: mandar o evento `Lead` com o valor da faixa (A, B ou C) para a Meta otimizar
   pelo lead que compra. Os valores ainda serão definidos com você.
2. **GANCHO LEAD PARCIAL**: depois da pergunta do WhatsApp, mandar o que já tem para o CRM
   (`URL_DO_CRM`), para a SDR chamar quem parou no meio.
3. **Pixel e mapa de calor**: não há pixel nas páginas; coloque o do site no `<head>` de cada uma.

O fim do quiz abre o WhatsApp do Hub (`const WA=` no `quiz*.html`) com as respostas na mensagem.

## Vídeos

`vid/*.mp4` em 720x1280, leves para celular, com `+faststart` (começam a tocar antes de baixar inteiros).
Se o servidor tiver limite de tamanho por arquivo, o maior tem ~8 MB.
