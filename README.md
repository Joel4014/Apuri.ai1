# Apuri AI – tekoälyavustaja SaaS (valmis myyntiin)

Apuri AI on valmis, selaimessa toimiva tekoälyavustaja kuukausitilauksella (oletus 30 €/kk).
Käyttäjä voi kysyä mitä tahansa, ja Apuri vastaa suomeksi. Se hakee tarvittaessa tietoa netistä,
laskee ja ajaa Python-koodia sekä kirjoittaa valmiita tekstejä.

Kaikki toimii pilvessä. Ostajan ei tarvitse asentaa mitään omalle koneelleen, ja koko asennuksen
voi tehdä selaimella, myös puhelimella.

---

## Sisältö

| Osa | Kuvaus |
| --- | --- |
| **Myyntisivu** (`/`) | Hero-osio, ominaisuudet, käyttöesimerkit, hinnoittelu, UKK ja CTA |
| **Tekoälytyökalu** (`/chat`) | Keskustelu, jonka vastaukset näkyvät reaaliajassa, keskusteluhistoria, markdown-muotoilu, kopiointi ja pysäytys |
| **Ylläpito** (`/admin`) | System Promptin muokkaus, mallin valinta, päättelyn syvyys, luovuus, työkalut päälle/pois, käyttörajat sekä tilastot (käyttäjät, tilaajat, MRR, viestimäärä) |
| **Kirjautuminen** | Supabase Auth: rekisteröityminen, kirjautuminen, sähköpostivahvistus ja salasanan palautus |
| **Maksut** | Stripe Checkout (kuukausitilaus), Stripen asiakasportaali (peruminen, kortin vaihto) ja webhook-synkronointi |
| **Käyttörajat** | Ilmaisviestit kokeiluun, kuukausiraja tilaajille (kohtuullinen käyttö) ja maksumuuri |
| **Lakisivut** | Käyttöehdot- ja tietosuojasivupohjat (`/ehdot`, `/tietosuoja`) |

### Teknologia

- **Next.js 16** (App Router, TypeScript) ja **Tailwind CSS 4**
- **Groq API**: tekoälymallin ajaminen pilvessä, erittäin nopea
- **Supabase**: PostgreSQL-tietokanta ja kirjautuminen, ilmainen taso riittää alkuun
- **Stripe**: maksut ja tilaukset
- **Vercel**: hosting, ilmainen taso riittää alkuun

---

## Tekoälymalli ja lisenssi

Sovellus käyttää oletuksena mallia **`openai/gpt-oss-120b`** Groqin pilvirajapinnan kautta.
Ylläpidosta voi vaihtaa kevyempään ja halvempaan **`openai/gpt-oss-20b`**-malliin.

- **Lisenssi: Apache 2.0.** OpenAI julkaisi gpt-oss-mallit Apache 2.0 -lisenssillä, joka sallii
  vapaan kaupallisen käytön, muokkaamisen ja jakelun. Lisenssiin liittyy lyhyt käyttöpolitiikka
  (gpt-oss usage policy), joka käytännössä edellyttää sovellettavan lain noudattamista.
  - Malli Hugging Facessa: https://huggingface.co/openai/gpt-oss-120b (license: apache-2.0)
  - OpenAI:n mallikortti: https://openai.com/index/gpt-oss-model-card/
- **Malli ajetaan Groqin palvelimilla.** Käytössä ei ole OpenAI:n API:a eikä ChatGPT:tä.
  Groqin käyttöön sovelletaan Groqin omia palveluehtoja (https://groq.com/terms-of-use).
- **Verkkohaku ja koodin ajo** ovat Groqin sisäänrakennettuja työkaluja (`browser_search`,
  `code_interpreter`), jotka toimivat gpt-oss-malleilla.
- **Jos vaihdat mallia**, tarkista uuden mallin lisenssi itse. Kaikki Groqin mallit eivät ole
  Apache 2.0- tai MIT-lisensoituja. Esimerkiksi Llama-malleilla on Metan oma lisenssi.

> Sovelluksen lähdekoodi (tämä repositorio) ei sisällä mallin painoja. Se kutsuu mallia API:n
> kautta, joten ostajan ei tarvitse ladata tai ajaa mallia itse.

### Kustannusarvio (tarkista ajantasaiset hinnat palveluntarjoajilta)

Groqin listahinta gpt-oss-120b-mallille on noin 0,15 $ / miljoona syötetokenia ja 0,60 $ / miljoona
vastaustokenia. Tavallinen viesti historioineen maksaa tyypillisesti alle 0,1 senttiä.
Verkkohaut voivat maksaa erikseen. Kuukausiraja (oletus 1500 viestiä) suojaa katetta, ja sen voi
säätää ylläpidosta.

---

## Asennus (n. 30–45 min, onnistuu pelkällä puhelimella)

Tarvitset ilmaiset tilit palveluihin: **GitHub**, **Vercel**, **Supabase**, **Groq** ja **Stripe**.

### 1. Koodi GitHubiin

1. Luo GitHubissa uusi **private**-repositorio.
2. Vie tämän projektin tiedostot repositorioon, esimerkiksi GitHubin **Add file → Upload files**
   -toiminnolla tai `git push`-komennolla.
   Älä vie `node_modules`- tai `.next`-kansioita äläkä `.env`-tiedostoja.

### 2. Supabase (tietokanta ja kirjautuminen)

1. Mene osoitteeseen https://supabase.com, luo uusi projekti ja valitse alueeksi esim. *Frankfurt* (EU).
2. Avaa **SQL Editor → New query**, liitä tiedoston `supabase/schema.sql` koko sisältö ja paina **Run**.
3. Avaa **Project Settings → API Keys** ja kopioi talteen:
   - Project URL → `NEXT_PUBLIC_SUPABASE_URL`
   - Publishable key (tai vanha *anon*) → `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`
   - Secret key (tai vanha *service_role*) → `SUPABASE_SECRET_KEY` ⚠️ **pidä salassa**
4. Tee tämä kohta vasta, kun Vercel-osoite on tiedossa (vaihe 4): avaa **Authentication → URL Configuration**
   - **Site URL:** `https://sinun-domain.fi`
   - **Redirect URLs:** `https://sinun-domain.fi/auth/callback`
5. Valinnainen: kohdassa **Authentication → Sign In / Providers → Email** voit ottaa
   sähköpostivahvistuksen pois päältä, jolloin käyttäjä pääsee sisään heti rekisteröidyttyään.
   Tuotannossa kannattaa ottaa käyttöön oma SMTP (esim. Resend), koska Supabasen oma
   sähköpostikiintiö on pieni.

### 3. Groq (tekoäly)

1. Mene osoitteeseen https://console.groq.com/keys ja luo API-avain → `GROQ_API_KEY`.
2. Lisää laskutustiedot (Developer-taso), jotta käyttörajat riittävät maksaville asiakkaille.

### 4. Vercel (julkaisu)

1. Mene osoitteeseen https://vercel.com, valitse **Add New → Project** ja tuo GitHub-repositoriosi.
2. Lisää **Environment Variables** -kohtaan kaikki muuttujat tiedostosta `.env.example`
   (Stripe-muuttujat voi lisätä myöhemmin):

   | Muuttuja | Arvo |
   | --- | --- |
   | `NEXT_PUBLIC_SUPABASE_URL` | Supabasesta |
   | `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Supabasesta |
   | `SUPABASE_SECRET_KEY` | Supabasesta |
   | `GROQ_API_KEY` | Groqista |
   | `ADMIN_EMAILS` | oma sähköpostisi (ylläpito-oikeus), useampi pilkulla eroteltuna |
   | `NEXT_PUBLIC_APP_URL` | esim. `https://apuri.vercel.app` |

3. Paina **Deploy**. Saat osoitteen muotoa `https://projektisi.vercel.app`.
4. Palaa Supabaseen ja tee vaihe 2.4 tällä osoitteella.
5. Rekisteröidy sovellukseen samalla sähköpostilla, jonka laitoit `ADMIN_EMAILS`-muuttujaan.
   Ylläpitäjällä ei ole viestirajoja, ja **⚙️ Ylläpito** löytyy tilivalikosta.

Jos jokin muuttuja puuttuu, `/chat`-sivu näyttää listan puuttuvista muuttujista.
Muuttujien lisäämisen tai muuttamisen jälkeen tee Vercelissä aina **Deployments → Redeploy**.

### 5. Stripe (maksut)

1. Mene osoitteeseen https://dashboard.stripe.com ja aloita **testitilassa** (Test mode).
2. **Product catalog → Add product**: anna nimi (esim. *Apuri AI Pro*), hinnaksi **30,00 EUR** ja
   valitse **Recurring / Monthly**. Kopioi hinnan tunnus (`price_...`) → `STRIPE_PRICE_ID`.
3. **Developers → API keys**: kopioi Secret key → `STRIPE_SECRET_KEY`.
4. **Developers → Webhooks → Add endpoint**:
   - URL: `https://sinun-domain.fi/api/stripe/webhook`
   - Tapahtumat: `checkout.session.completed`, `customer.subscription.created`,
     `customer.subscription.updated`, `customer.subscription.deleted`
   - Kopioi **Signing secret** (`whsec_...`) → `STRIPE_WEBHOOK_SECRET`
5. **Settings → Billing → Customer portal**: ota portaali käyttöön, jotta asiakas voi perua
   tilauksen ja vaihtaa korttia.
6. Lisää kolme Stripe-muuttujaa Verceliin ja tee **Redeploy**.
7. Testaa tilaus testikortilla `4242 4242 4242 4242` (mikä tahansa tuleva päiväys ja CVC).
8. Kun kaikki toimii, vaihda Stripe **Live**-tilaan ja tee vaiheet 2–6 uudelleen live-avaimilla.

> **ALV:** Jos myyt kuluttajille EU:ssa, ota käyttöön **Stripe Tax** tai hinnoittele ALV
> hintaan mukaan. Kysy tarvittaessa neuvoa kirjanpitäjältä.

### 6. Oma verkkotunnus (valinnainen)

Valitse Vercelissä **Settings → Domains → Add**. Päivitä uusi osoite Supabaseen (vaihe 2.4),
Stripen webhookiin ja `NEXT_PUBLIC_APP_URL`-muuttujaan.

---

## Muokkaaminen

| Mitä | Missä |
| --- | --- |
| Tuotteen nimi, hinta-teksti, yritystiedot, myyntitekstit, UKK | `src/config/site.ts` |
| Tekoälyn ohjeistus, malli, rajat | Sovelluksen ylläpito `/admin` (tallentuu tietokantaan) |
| Oletus-System Prompt koodissa | `src/lib/settings.ts` |
| Värit ja tyylit | `src/app/globals.css` |
| Myyntisivun rakenne | `src/app/page.tsx` |
| Käyttöehdot ja tietosuoja | `src/app/ehdot/page.tsx`, `src/app/tietosuoja/page.tsx` |

Stripen todellinen veloitus määräytyy Stripessä luodusta hinnasta (`STRIPE_PRICE_ID`).
Jos muutat hintaa, päivitä myös `site.ts`:n `priceLabel`.

### Toisen tekoälypalvelun käyttö

Koodi käyttää OpenAI-yhteensopivaa rajapintaa. Muuttujalla `GROQ_BASE_URL` voit ohjata
kutsut esim. Together AI:hin (`https://api.together.xyz/v1`), jolloin `GROQ_API_KEY`-muuttujaan
laitetaan sen palvelun avain. Mallitunniste vaihdetaan ylläpidosta. Verkkohaku ja koodin ajo
ovat Groq-kohtaisia ominaisuuksia.

---

## Paikallinen kehitys (valinnainen, vaatii tietokoneen)

```bash
npm install
cp .env.example .env.local   # täytä arvot
npm run dev                  # http://localhost:3000
```

Stripen webhookia voi testata paikallisesti komennolla
`stripe listen --forward-to localhost:3000/api/stripe/webhook`.

---

## Projektin rakenne

```
src/
  app/
    page.tsx                 Myyntisivu
    login/                   Kirjautuminen / rekisteröityminen
    chat/                    Tekoälytyökalu
    admin/                   Ylläpitonäkymä
    api/chat/                Tekoälykutsu (striimaus, käyttörajat, tallennus)
    api/conversations/       Keskusteluhistoria
    api/admin/settings/      Asetusten luku ja tallennus (vain ylläpitäjät)
    api/stripe/              checkout, portal, webhook
    auth/                    Sähköpostilinkin paluu ja uloskirjautuminen
  components/                Käyttöliittymäkomponentit
  config/site.ts             Brändi ja tekstit
  lib/                       Groq-, Supabase-, Stripe- ja käyttörajalogiikka
  proxy.ts                   Istunnon päivitys ja suojatut reitit
supabase/schema.sql          Tietokannan rakenne ja tietoturvasäännöt
```

## Tietoturva

- Supabasen secret-avainta käytetään vain palvelimella, eikä sitä koskaan lähetetä selaimeen.
- Kaikki taulut on suojattu rivitason tietoturvalla (RLS). Käyttäjä näkee vain omat tietonsa,
  ja asetuksia voi muuttaa vain palvelin.
- Ylläpito-oikeus määräytyy `ADMIN_EMAILS`-muuttujasta, ja se tarkistetaan palvelimella.
- Stripen webhook tarkistaa jokaisen pyynnön allekirjoituksen.

## Ostajan muistilista luovutuksessa

- [ ] GitHub-repositorio siirretty ostajalle (**Settings → Transfer ownership**)
- [ ] Vercel-projekti siirretty, tai ostaja julkaisee sen omalle tililleen
- [ ] Ostaja luo omat Supabase-, Groq- ja Stripe-tilit ja -avaimet (älä luovuta omia avaimiasi)
- [ ] `ADMIN_EMAILS` vaihdettu ostajan sähköpostiin
- [ ] Yritystiedot päivitetty tiedostoon `src/config/site.ts` ja lakisivuille
- [ ] Verkkotunnus siirretty, jos sellainen kuuluu kauppaan
