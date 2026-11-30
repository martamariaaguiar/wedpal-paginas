# WedPal · páginas de vendas

Páginas de vendas do WedPal, publicadas em **https://lp.wedpal.martaaguiarcosta.com**
pelo GitHub Pages. Cada `push` para o ramo `main` fica no ar em 1 a 2 minutos.

A app (onde as clientes entram e pagam) vive noutro sítio:
**https://wedpal.martaaguiarcosta.com**. Este projecto não tem nada da app nem dados
de clientes, e assim deve continuar.

| Página | Endereço |
|---|---|
| Vendas em português | https://lp.wedpal.martaaguiarcosta.com/pt/ |
| Vendas em inglês (por fazer) | https://lp.wedpal.martaaguiarcosta.com/en/ |
| Páginas novas | uma pasta por página, ex.: `pt/video/index.html` → `/pt/video/` |

`index.html` e `404.html` na raiz só reencaminham para `/pt/`, com os parâmetros.

O vídeo da Marta (secção logo debaixo do topo de `/pt/`) está em `video/marta.mp4`
(1080p, 97 MB) e a versão ao alto para telemóveis em `video/marta-4x5.mp4`, com a capa `video/marta-capa.jpg`. O GitHub não aceita ficheiros com mais de
100 MB e avisa acima de 50 MB: um vídeo novo tem de ser comprimido antes.

## 1. Links para a app: sempre completos, sempre com a origem

A página não está no mesmo endereço da app, por isso **nenhum link para a app pode
ser curto** (`/#acesso` não funciona aqui).

| Para quê | Link a escrever no HTML |
|---|---|
| Comprar o Completo | `https://wedpal.martaaguiarcosta.com/#pagamento/completo` |
| Comprar o Essencial | `https://wedpal.martaaguiarcosta.com/#pagamento/essencial` |
| Entrar (clientes) | `https://wedpal.martaaguiarcosta.com/#acesso` |
| Termos · Privacidade | `https://wedpal.martaaguiarcosta.com/#terms` · `/#privacy` |

Escreve-se só isto. O script **«Origem e língua até ao checkout»**, no fim de
`pt/index.html`, acrescenta sozinho, no clique, `lang=pt` e a origem guardada
(`utm_*`, `src`, `bonus`, `promo`, `fbclid`) **antes do `#`**, que é onde a app os lê:

    https://wedpal.martaaguiarcosta.com/?lang=pt&utm_source=...&fbclid=...#pagamento/completo

- **Toda a página nova tem de ter os dois scripts**: o do topo, que guarda a origem
  da visita em `wedpal_utm`, e o do fim, que a passa à app. Copiar de `pt/index.html`.
- Na página em inglês, trocar `lang=pt` por `lang=en`.
- O `lang=pt` não é opcional: é ele que dá o preço de Portugal e as promoções em euros.
- `promo` só funciona com cupões que a app aceita (lista fechada no servidor). Um
  `promo` inventado é ignorado.

## 2. Formulários de nome e email

Enviar por `POST`, em JSON, para:

    https://europe-west1-wedding-app-e91df.cloudfunctions.net/subscreverFormulario

```json
{
  "formulario": "video-dezembro",
  "nome": "Ana",
  "email": "ana@exemplo.pt",
  "consentimento": true,
  "lang": "pt",
  "pagina": "/pt/video/",
  "utm": { "utm_source": "...", "utm_campaign": "...", "utm_content": "...", "fbclid": "..." },
  "website": ""
}
```

- `formulario`: um nome curto, sem espaços, que diga de que formulário veio (fica
  gravado, é por ele que a Marta sabe a origem). Letras, números e `-`.
- `consentimento` tem de ser `true`: o formulário **tem de ter** uma caixa por marcar
  com um texto do género «Aceito receber emails do WedPal. Posso cancelar quando
  quiser.» e um link para a Política de Privacidade. Sem isso o pedido é recusado.
- `utm`: o que está em `localStorage.wedpal_utm` (o script do topo guarda-o).
- `website` é uma armadilha para robôs: um campo escondido que fica sempre vazio
  (`<input name="website" tabindex="-1" autocomplete="off" style="position:absolute;left:-9999px">`).
- Só aceita pedidos vindos de `https://lp.wedpal.martaaguiarcosta.com`.
- Respostas: `200 {"ok":true}`; `400 {"error":"email_invalido" | "sem_consentimento" | "formulario_invalido"}`;
  `429` se houver pedidos a mais seguidos.
- A pessoa entra na lista de emails do WedPal com a origem `lp:<formulario>` e a Marta
  recebe um aviso. **Não envia nenhum email à pessoa**: se o formulário prometer um
  recurso (PDF, vídeo), mostrem-no na própria página depois de enviar, ou combinem
  com a Marta o email antes.

## 3. Medição

Já estão na página e devem ir para todas as páginas novas, iguais:
Google Analytics `G-MKDTC86RTV`, Pixel da Meta `1951778668806317`, Clarity `ywi5qphnar`.
O evento de compra (Purchase) é enviado pela app e pelo servidor no pagamento: **não
pôr Purchase nas páginas**. O domínio verificado na Meta é `martaaguiarcosta.com`,
que cobre este subdomínio.

## 4. Regras de texto do WedPal

- **Nunca usar travessões (—)**. Usar vírgula, ponto, dois pontos ou `·`.
- Nunca «sem mensalidades». Dizer «pagamento único, 12 meses de acesso».
- Nunca «vitalício», «para sempre» ou «lifetime».
- Nunca comparar o preço com o de uma wedding planner.
- Testemunhos só reais; nunca inventados nem com caras geradas.
- O público são os noivos, não só a noiva: tratar por tu/vocês, neutro.
- *WedPal* escreve-se em itálico no meio do texto (`<em>WedPal</em>`).
- Português de Portugal, grafia antiga (contacto, actual, exacto).

## 5. Antes de cada push

1. Abrir a página no computador e no telemóvel.
2. Carregar num botão de compra e confirmar que o endereço da app leva `?lang=pt`
   e a origem antes do `#`.
3. Nada de ficheiros com dados de clientes, exportações, notas internas ou chaves
   neste projecto: **é público**.
