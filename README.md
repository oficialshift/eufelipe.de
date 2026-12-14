# Quiz @eufelipe.de (prévia local)

Funil estático de quiz para o perfil Instagram [@eufelipe.de](https://instagram.com/eufelipe.de).  
**Não publicar ainda.** A prévia precisa do OK do Felipe antes de ir ao ar.

## Como abrir

Arquivo na raiz: `index.html`. Qualquer servidor estático serve (GitHub Pages / Netlify no futuro).

```bash
# na pasta deste projeto
python3 -m http.server 4173
# abrir http://127.0.0.1:4173/
```

## Checkouts (Kiwify)

No topo de `assets/js/quiz.js`. Os botões do resultado abrem o link na mesma aba.

- `LP_URL_VAGAS`: https://pay.kiwify.com.br/fMEkQhA?src=quiz-vagas (Prompt de Vagas, R$ 27)
- `LP_URL_VETOR`: https://pay.kiwify.com.br/XnMLLsG?src=quiz-vetor (Vetor de Retorno, R$ 47)

CTAs: “Quero o Prompt de Vagas” e “Quero o Vetor de Retorno”.

## Leads

Nome + WhatsApp/e-mail são opcionais. Vão pro Web3Forms (o mesmo da página da bio), que manda por e-mail, e também ficam no `localStorage` deste aparelho. O resultado aparece mesmo se o envio falhar.

## Prévia visual

Capturas em `previews/` (390px e desktop).
