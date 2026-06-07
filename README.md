# Política de Privacidade — Wall Rush

Site estático para a Google Play (URL pública).

## Vercel

1. Importe este repositório na [Vercel](https://vercel.com).
2. Framework: **Other** (site estático).
3. O URL final será algo como `https://politica-privacidade-wall-rush.vercel.app` — use esse link na Play Console.

## app-ads.txt (AdMob)

O arquivo `app-ads.txt` na raiz deste repositório é obrigatório para o AdMob verificar o app e liberar veiculação.

Após o deploy, confirme que abre:

`https://politica-privacidade-wall-rush.vercel.app/app-ads.txt`

### IMPORTANTE — Play Console

O AdMob **não** usa o link da política de privacidade. Ele usa o **Site do programador** da ficha do app na Play Store.

1. Abra [Google Play Console](https://play.google.com/console)
2. Selecione **Wall Rush**
3. Vá em **Presença na loja → Configurações da loja**
4. Em **Detalhes de contacto**, no campo **Site**, coloque **exatamente**:
   `https://politica-privacidade-wall-rush.vercel.app`
5. Salve
6. Confirme na página pública do app (Play Store → Suporte do app) que o site aparece com esse link
7. No AdMob, clique em **Verificar se há atualizações**

Depois, no AdMob, clique em **Verificar se há atualizações**. Pode levar até 24–48h após alterar o site na Play Console.

## GitHub Pages (alternativa)

Em **Settings → Pages**, origem **Deploy from branch**, pasta `/ (root)`.
